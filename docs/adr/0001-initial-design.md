# ADR 0001. Initial design

- Status: Accepted
- Date: 2026-12-21

## Context

rtc-rooms is voice rooms: rooms, membership, invites, kick. No guilds, chat, or video.

Audio on one SFU grows as `n(n−1)`. A dead Media host drops the call. Room control must survive that host. A client can also disappear without `voice/leave`. Target: 1M concurrent voice users, seasonal peak 3M, join p95 &lt; 1.5 s, client retry of up to 30 s after a connection problem, one datacenter.

## Decision

Own room services plus one independent LiveKit per Media host. LiveKit runs without a shared Redis. Placement and failover stay ours.

One room sits on one LiveKit. Membership has no size cap. A room admits at most 25 users in voice. Room Service checks this cap and takes the slot in one atomic Redis operation. Voice leave does not leave the room. Kick deletes membership.

### Services

| Component         | Role                                                                   |
|-------------------|------------------------------------------------------------------------|
| Entry             | VirtualIP and nginx: TLS; HTTP to Room Service; WS to Room Realtime GW |
| Room Service      | client JWT, rooms, membership, kick, LiveKit token                     |
| Room Orchestrator | placement, failover, command to the Agent of one node                  |
| Room Realtime GW  | WS auth and room events                                                |
| Room Node Agent   | one per Media host: heartbeat, placement check, LiveKit API            |
| systemd           | stop LiveKit if the Agent process is gone                              |

A new Media host is LiveKit, Room Node Agent, and systemd. Room Orchestrator learns Media nodes from Redis keys written by Room Node Agent: `node:{id}:heartbeat`, `node:{id}:agent`, `node:{id}:address`, `node:{id}:load`. A node is available when `node:{id}:heartbeat` exists and `node:{id}:agent` equals that `nodeId`. Room Orchestrator calls the Agent by `agentUrl` from `node:{id}:address`. Clients reach LiveKit over direct UDP.

Among Room Orchestrator instances, the failover leader is the only instance that scans dead nodes and runs failover.

### Tokens

Client JWT is issued by Room Service and checked by Room Service and Room Realtime GW.

`voice/join` returns a LiveKit access token signed with that node's secret. LiveKit checks this token. The client JWT is not sent to LiveKit.

### Data

Postgres: users, rooms, invites, memberships. All reads and writes go to the primary through HAProxy `:5432`. Replicas exist for failover.

Redis: `{nodeId, placementIteration}`, voice presence, membership cache, heartbeats, node addresses. Sentinel returns the current Redis primary and detects a dead primary within 1–3 s. If Redis is down or a primary election is in progress, users already in voice stay on the current LiveKit.

`nodeId` is the LiveKit that holds the room. `placementIteration` grows when the room moves.

### Runtime

Users use HTTPS and WSS through Entry. Audio goes directly to the LiveKit of the placed room.

If a media node dies: close rooms on A, place them on B, increment `placementIteration`, send `relocate` with a new token. If the client has no WS, it calls `voice/join` after the audio drop. Stopping a node for maintenance uses the same path. Failover keeps voice presence.

No node capacity → 503. A node is chosen only when its remaining voice slots are at least 25, so a placed room can still fill to the voice cap. Room already has 25 users in voice → 409. A user already in that voice room can reconnect. After 502, 503, 504, a network error, or a drop, the client retries `voice/join` for up to 30 s, with a random pause of up to 1 s between attempts.

A new `voice/join` of the same user closes the previous voice session and emits `voice_left`. If the client does not connect to LiveKit within 30 s after `voice/join`, Room Service clears voice presence and the room gets `voice_left`. When failover of a node begins, Room Service starts the same 30 s window for every user still in voice on that node's rooms. If LiveKit reports disconnect while the room stays on that node, voice presence is also cleared. Silence does not clear presence.

After the client detects a voice connection problem, it retries returning to voice for up to 30 s. If voice is not restored, the UI stays in Connection problems; the user can leave voice and join again. Orchestrator RTO stays the interval from heartbeat expiry to `PUBLISH` of `relocate`. `orchestrator:failover:{nodeId}` TTL is 40 s so one node failover can finish inside that window.

Cluster capacity covers the seasonal peak of 3M users in voice and spare capacity to place rooms from failed media nodes. The 3M figure is the peak to serve, not the spare.

Automatic move of a room off a live node because audio is poor is out of scope. Relay for networks that block direct UDP is out of scope. LiveKit can enable its built-in relay later with `turn.enabled`.

Details: [architecture.md](../architecture.md), [diagrams](../diagrams/).

## Consequences

- Media scales by adding hosts. One room is not split across SFUs.
- Failover reconnects clients. Seamless RTP is out of scope.
- LiveKit cluster mode is unused, so a room cannot silently land on two nodes.
- A vanished client does not keep a voice slot. One user has one voice connection.
- Reconnect after a drop is spread out. Failover at peak depends on spare media capacity.
- Later ADRs record changes against this baseline.

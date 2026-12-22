# ADR 0001. Initial design

- Status: Accepted
- Date: 2026-12-21

## Context

rtc-rooms is voice rooms: rooms, membership, invites, kick. No guilds, chat, or video.

Audio on one SFU grows as `n(n−1)`. A dead Media host drops the call. Room control must survive that host. A client can also disappear without `voice/leave`. Target: 1M concurrent voice users, seasonal peak 3M, join p95 &lt; 1.5 s, failover RTO p95 &lt; 10 s, one datacenter.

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
| Room Node Agent   | one per Media host: heartbeat, ownership, LiveKit API                  |
| systemd           | stop LiveKit if the Agent process is gone                              |

A new Media host is LiveKit, Room Node Agent, and systemd. Room Orchestrator calls the Agent by `node:{id}:addr`. Clients reach LiveKit over direct UDP.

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

No node capacity → 503. Room already has 25 users in voice → 409. A user already in that voice room can reconnect. After 503 or a drop, the client retries after a random pause of up to 1 s.

A new `voice/join` of the same user closes the previous voice session and emits `voice_left`. If the client does not connect to LiveKit within 15 s after `voice/join`, Room Service clears voice presence and the room gets `voice_left`. If LiveKit reports disconnect while the room stays on that node, voice presence is also cleared. Silence does not clear presence.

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

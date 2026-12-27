# Architecture

## Context

Users talk to Entry over HTTPS and WSS. Audio goes directly to the LiveKit node that holds the room. Diagram: [diagrams/context.mmd](diagrams/context.mmd).

In scope: rooms, membership, invites, kick, voice join/leave, placement, failover. Membership is unlimited. A room admits at most 25 users in voice. Two concurrent `voice/join` calls cannot seat a 26th user.  
Out of scope: video, chat, guilds, multi-region, splitting one room across several SFUs, moving a room off a live node because audio is poor, relay for networks that block direct UDP. Clients are ordinary users; audio goes to LiveKit over UDP.

## Containers

| Component         | Role                                                                   |
|-------------------|------------------------------------------------------------------------|
| Entry             | VirtualIP and nginx: TLS, HTTP to Room Service, WS to Room Realtime GW |
| Room Service      | client JWT, rooms, membership, kick, LiveKit token                     |
| Room Orchestrator | placement, failover, command to the Agent of one node                  |
| Room Realtime GW  | WS authentication, membership check, and room events                   |
| Room Node Agent   | one per Media host: heartbeat, placement check, LiveKit API            |
| LiveKit           | SFU of that host                                                       |
| watchdog          | stop LiveKit if the Agent process is gone                              |
| Postgres          | users, rooms, invites, memberships                                     |
| Redis             | placement, voice presence, heartbeats, pub/sub                         |

A new Media host is LiveKit, Room Node Agent, and a watchdog that stops LiveKit if the Agent process is gone. Room Orchestrator learns Media nodes from Redis keys written by Room Node Agent. The Agent refreshes `node:{id}:heartbeat` only while LiveKit on that host answers. Room Orchestrator calls the Agent by `agentUrl` from `node:{id}:address`. A node is chosen only when remaining voice slots are at least 25.

LiveKit has a built-in relay, `turn.enabled`, off by default. It can be turned on later. It is out of scope.

Client JWT is issued by Room Service and checked by Room Service and Room Realtime GW. Room Realtime GW checks room membership with Room Service before subscribe.  
`voice/join` returns a LiveKit access token signed with the shared LiveKit secret. LiveKit checks this token. The client JWT is not sent to LiveKit. The node is chosen by `wsUrl`.

`nodeId` is the LiveKit that holds the room. `placementIteration` is the placement counter and grows when the room moves.

## Data

Postgres stores durable state. All reads and writes go to the primary through HAProxy `:5432`. Replicas exist for failover. Patroni and etcd promote a replica.

Redis stores live state: `{nodeId, placementIteration}`, who is in voice, membership cache, heartbeats, node addresses. Sentinel returns the current Redis primary and detects a dead primary within 1–3 s. Redis keeps this state on disk with AOF or RDB, and eviction is off.

If Redis is down or a primary election is in progress, users already in voice stay on the current LiveKit. New `voice/join`, placement, and failover wait for Redis. If a Media host dies while Redis is down, room move starts after Redis is back. After Redis is reachable again, failover waits a recovery grace so Agents can refresh heartbeat. A missing heartbeat in that window is not a dead node. A missing heartbeat is also not a dead node while the Agent still reports that LiveKit on that host answers. A Room Node Agent stops LiveKit after 5 s only when Redis is reachable and rooms still open on that LiveKit have a session that names another node.

Room events go through Redis `room-events`. Room Realtime GW pushes them to its sockets. Room Node Agent reports LiveKit participant join and leave to Room Service. If Room Service does not accept that report, the Agent returns 503 so LiveKit retries the webhook, and the Agent keeps the undelivered report and retries it until Room Service accepts it.

## Runtime

Diagrams: [diagrams/flows/voice-join.mmd](diagrams/flows/voice-join.mmd), [diagrams/flows/failover.mmd](diagrams/flows/failover.mmd).

Login and the sidebar read Postgres. After login the client opens WS and subscribes to its rooms. `voice/join` checks membership and the voice cap in Redis, places the room, and returns the LiveKit URL and token. Room Orchestrator opens the room on the Agent of that node. Room Service checks the cap and takes the voice slot in one atomic Redis operation, so two joins at 24 users cannot both succeed. If the room already has 25 users in voice, join returns 409. A user who is already in that voice room can reconnect. A new `voice/join` of the same user closes the previous voice session and emits `voice_left`. If LiveKit disconnects a client because the same identity joined elsewhere, that client does not call `voice/join` again.

If the client does not connect to LiveKit within 30 s after `voice/join`, Room Service clears voice presence and the room gets `voice_left`. If LiveKit reports disconnect while the room stays on that node, voice presence is also cleared. Silence does not clear presence. Failover keeps voice presence and starts the same 30 s join timeout when failover of that node begins. A LiveKit join without voice presence is removed from that LiveKit. After the client detects a voice connection problem, it retries returning to voice for up to 30 s. If voice is not restored, the UI stays in Connection problems; the user can leave voice and join again.

If a media node dies: close rooms on 1, place them on 2, increment `placementIteration`, send `relocate` with a new token. Room Service signs that token only when `room:{id}:session` still names node 2 and the same `placementIteration`. If the client has no WS, it calls `voice/join` after the audio drop and lands on 2. The client starts that join when LiveKit begins reconnecting. Leave during the retry cancels the reconnect. Stopping a node for maintenance uses the same path.

No node capacity → 503. After 502, 503, 504, a network error, or a drop, the client retries `voice/join` for up to 30 s, with a random pause of up to 1 s between attempts. Cluster capacity covers the seasonal peak of 3M users in voice and spare capacity to place rooms from failed media nodes.

## Deployment

See [diagrams/deployment.mmd](diagrams/deployment.mmd).

The baseline decision is [ADR 0001](adr/0001-initial-design.md).

HTTP and WebSocket APIs: [technical-design/](technical-design/). Redis keys, room events, and LiveKit tokens: [contracts.md](contracts.md), [ADR 0002](adr/0002-contracts-and-local-stand.md), [ADR 0003](adr/0003-session-checks-and-shared-livekit-secret.md).

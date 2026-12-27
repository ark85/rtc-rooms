# Contracts

Version 1. Redis keys, readers, and value formats: [ADR 0002](adr/0002-contracts-and-local-stand.md). Session checks and the shared LiveKit secret: [ADR 0003](adr/0003-session-checks-and-shared-livekit-secret.md). HTTP and WebSocket APIs: [technical-design/](technical-design/).

Renaming or removing a key, event, or field, or changing its type, meaning, or writer, needs a new ADR and a new version. Adding an optional field does not. Readers ignore unknown fields and event types.

## Redis keys

Only the writer writes and deletes a key.

| Key | Type and value | Writer | Reader | TTL |
|---|---|---|---|---|
| `room:{id}:session` | string, JSON `{nodeId, placementIteration}`; first placement is `SET NX` | Room Orchestrator | Room Orchestrator, Room Node Agent, Room Service | none |
| `node:{id}:rooms` | set of `roomId` | Room Orchestrator | Room Orchestrator | none |
| `room:{id}:voice` | set of `userId`; cap check, leave of the previous room, and add are one atomic operation | Room Service | Room Service, Room Orchestrator | none |
| `user:{id}:voice` | string, `roomId` | Room Service | Room Service | none |
| `room:{id}:members` | set of `userId`; missing key means read Postgres | Room Service | Room Service | none |
| `room-service:join-pending:{userId}` | string, `roomId`; set by `voice/join`, deleted on LiveKit connect or leave | Room Service | Room Service | `voice-join-timeout` |
| `room-service:join-deadlines` | sorted set of `userId`, score is the join deadline | Room Service | Room Service | none |
| `room-service:voice-participant-sid:{userId}` | string, LiveKit `participantSid` of the current voice connection | Room Service | Room Service | none |
| `room-service:cleanup-lock:{jobName}` | string, lock of one cleanup job | Room Service | Room Service | job lock TTL |
| `node:{id}:heartbeat` | key exists: node is alive | Room Node Agent | Room Orchestrator | 3 s |
| `node:{id}:agent` | string, `nodeId` of the Room Node Agent that serves this Media host; refreshed every 1 s | Room Node Agent | Room Orchestrator | — |
| `node:{id}:address` | string, JSON `{agentUrl, wsUrl}` | Room Node Agent | Room Orchestrator | none |
| `node:{id}:load` | string, number of users in voice on that LiveKit | Room Node Agent | Room Orchestrator | — |
| `orchestrator:failover-leader` | string, instance id of the Orchestrator that scans dead nodes and runs failover | Room Orchestrator | Room Orchestrator | 3 s |
| `orchestrator:failover:{nodeId}` | string, instance id of the orchestrator that moves rooms of that node | Room Orchestrator | Room Orchestrator | 40 s |

A missing heartbeat while Redis is down is not a dead node. After Redis is reachable again, a missing heartbeat during the recovery grace is not a dead node. A missing heartbeat is also not a dead node while the Agent still reports that LiveKit on that host answers. A node is available when `node:{id}:heartbeat` exists and `node:{id}:agent` equals that `nodeId`. Node secrets are never stored in Redis. TTL `—` means the timeout is not specified.

## Channel `room-events`

JSON. Every message has `version`, `type`, `roomId`. `version` is `ROOM_EVENTS_CONTRACT_VERSION`, shared by Room Service, Room Orchestrator, and Room Realtime GW. Current value is 1. Room Realtime GW forwards the message unchanged.

| type | More fields | Publisher | Delivered to |
|---|---|---|---|
| `voice_joined` | `userId` | Room Service | room subscribers |
| `voice_left` | `userId` | Room Service | room subscribers |
| `kicked` | `userId` | Room Service | room subscribers |
| `room_deleted` | none | Room Service | room subscribers |
| `relocate` | `userId`, `placementIteration`, `wsUrl`, `token` | Room Orchestrator | sockets of `userId` only |

- `kicked` also removes the user from the voice list; no `voice_left` follows. After sending it, the GW unsubscribes that user from the room.
- Delivery is at most once, without replay. If `relocate` is lost, the client calls `voice/join` after the audio drop.
- After a WS reconnect the client subscribes again and re-reads the voice list.
- A client ignores `relocate` with a `placementIteration` lower than the last one it saw for the room.

## LiveKit token

- One token per user and room. Lifetime 5 min. The node is chosen by `wsUrl`, not by a field inside the token.
- `voice/join` returns `wsUrl`, `token`, `nodeId`, and `placementIteration`.
- When failover of a node begins, Room Orchestrator asks Room Service to start the join timeout for every user in `room:{id}:voice` of that node's rooms, then closes, places, and relocates. For `relocate`, Room Orchestrator asks for a token per user and sends `nodeId` and `placementIteration`. Room Service signs only if the user is still a member, still in voice, and both match the current `room:{id}:session`. No token means no `relocate` for that user.
- Participant join and leave events carry `nodeId` and `placementIteration`. Room Service applies an event only when both match the current `room:{id}:session`. A late event from an earlier stay of the same node is ignored.
- No service or client logs a token or a full `relocate` message. Log `type`, `roomId`, `userId`, `placementIteration`.

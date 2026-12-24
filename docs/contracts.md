# Contracts

Version 1. Decision: [ADR 0002](adr/0002-contracts-and-local-stand.md). Readers, value formats, session checks, and the shared LiveKit secret: [ADR 0003](adr/0003-contract-readers-and-value-formats.md).

Renaming or removing a key, event, or field, or changing its type, meaning, or owner, needs a new ADR and a new version. Adding an optional field does not. Readers ignore unknown fields and event types.

## Redis keys

Only the owner writes and deletes a key.

| Key | Type and value | Owner | Reader | TTL |
|---|---|---|---|---|
| `room:{id}:session` | string, JSON `{nodeId, placementIteration}`; first placement is `SET NX` | Room Orchestrator | Room Orchestrator, Room Node Agent, Room Service | none |
| `node:{id}:rooms` | set of `roomId` | Room Orchestrator | Room Orchestrator | none |
| `room:{id}:voice` | set of `userId`; cap check and add are one atomic operation | Room Service | Room Service, Room Orchestrator | none |
| `user:{id}:voice` | string, `roomId` | Room Service | Room Service | none |
| `room:{id}:members` | set of `userId`; missing key means read Postgres | Room Service | Room Service | none |
| `room-service:join-pending:{userId}` | string, `roomId`; set by `voice/join`, deleted on LiveKit connect or leave | Room Service | Room Service | `voice-join-timeout` |
| `room-service:join-deadlines` | sorted set of `userId`, score is the join deadline | Room Service | Room Service | none |
| `room-service:voice-sid:{userId}` | string, LiveKit `participantSid` of the current voice connection | Room Service | Room Service | none |
| `room-service:cleanup-lock:{jobName}` | string, lock of one cleanup job | Room Service | Room Service | job lock TTL |
| `node:{id}:hb` | key exists: node is alive | Room Node Agent | Room Orchestrator | 3 s |
| `node:{id}:owner` | string, `nodeId`; refreshed every 1 s | Room Node Agent | Room Orchestrator | — |
| `node:{id}:addr` | string, JSON `{agentUrl, wsUrl}` | Room Node Agent | Room Orchestrator | none |
| `node:{id}:load` | string, number of users in voice on that LiveKit | Room Node Agent | Room Orchestrator | — |
| `orchestrator:leader` | string, leader instance id | Room Orchestrator | Room Orchestrator | 3 s |
| `orchestrator:failover:{nodeId}` | string, instance id of the orchestrator that moves rooms of that node | Room Orchestrator | Room Orchestrator | 20 s |

A missing heartbeat while Redis is down is not a dead node. A node is available when `node:{id}:hb` exists and `node:{id}:owner` equals that `nodeId`. Node secrets are never stored in Redis. TTL `—` means the timeout is not specified.

## Channel `room-events`

JSON. Every message has `v` = 1, `type`, `roomId`. Room Realtime GW forwards it unchanged.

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
- For `relocate`, Room Orchestrator asks Room Service for a token per user in `room:{id}:voice` and sends `nodeId` and `placementIteration`. Room Service signs only if the user is still a member, still in voice, and both match the current `room:{id}:session`. No token means no `relocate` for that user.
- Participant join and leave events carry `nodeId` and `placementIteration`. Room Service applies an event only when both match the current `room:{id}:session`. A late event from an earlier stay of the same node is ignored.
- No service or client logs a token or a full `relocate` message. Log `type`, `roomId`, `userId`, `placementIteration`.

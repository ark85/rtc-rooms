# Room Orchestrator

Repository: `rtc-rooms-orchestrator`. No public client API. Entry does not publish Orchestrator.

Index: [../README.md](../README.md).

## HTTP provided

`X-Internal-Token`.

| Method | Path | Request | Success | Consumers |
|---|---|---|---|---|
| POST | `/internal/rooms/{roomId}/place` | — | `{nodeId, placementIteration, wsUrl}` | Room Service `voice/join` |
| POST | `/internal/rooms/{roomId}/close` | — | 204 | Room Service room delete |
| POST | `/internal/rooms/{roomId}/participants/{userId}/remove` | — | 204 | Room Service leave, kick, reconnect, timeout |

`place` returns the current placement when the room already sits on a live node, and opens the room on that Agent. First placement is `SET NX` on `room:{id}:session`. Room Orchestrator learns nodes from Redis keys written by Room Node Agent. A node is chosen only when remaining voice slots are at least 25. No live node, Redis down, or Agent open failure → 503.

While Redis is down, failover waits. After Redis is reachable again, the failover leader waits `REDIS_RECOVERY_GRACE` (default 5 s) before treating a missing heartbeat as a dead node. A missing heartbeat is not a dead node while the Agent still reports that LiveKit answers. Before moving rooms it rechecks that the node is still not serving voice.

`close` and `remove` succeed with 204 when the room has no session. `remove` looks up the current node and forwards to that Agent.

| Method | Path | Consumers |
|---|---|---|
| GET | `/api/health-check/ping` | Docker healthcheck |
| GET | `/actuator/prometheus` | Prometheus |
| GET | `/swagger-ui.html`, `/v3/api-docs` | local operators on the Docker network |

## HTTP consumed

| Provider | Path | Used when |
|---|---|---|
| Room Node Agent | `GET /internal/livekit` | failover, before treating a missing heartbeat as a dead node |
| Room Node Agent | `POST /internal/rooms/{roomId}/open` `{placementIteration}` | `place`, failover move |
| Room Node Agent | `POST /internal/rooms/close` `{roomIds}` | `close`, failover of a dead node |
| Room Node Agent | `POST /internal/rooms/{roomId}/participants/{userId}/remove` | forwarded `remove` |
| Room Service | `POST /internal/rooms/{roomId}/voice-reconnect` | failover, when failover of the node begins |
| Room Service | `POST /internal/livekit-token` | failover, one call per user in `room:{id}:voice` |

Provider folders: [../rtc-rooms-node-agent/README.md](../rtc-rooms-node-agent/README.md), [../rtc-rooms-service/README.md](../rtc-rooms-service/README.md).

Agent URL comes from `node:{id}:address`. Token 404 or empty token means no `relocate` for that user. Calls send `X-Internal-Token`.

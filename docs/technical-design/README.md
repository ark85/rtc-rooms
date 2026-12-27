# Technical design: service APIs

This folder is the source for HTTP and WebSocket APIs between rtc-rooms processes. Each service has its own folder: provided APIs, consumers, and APIs that service calls. Redis keys, the `room-events` channel, and LiveKit join tokens stay in [../contracts.md](../contracts.md). Runtime behaviour is in [../architecture.md](../architecture.md).

| Folder | Service |
|---|---|
| [rtc-rooms-service](rtc-rooms-service/README.md) | Room Service |
| [rtc-rooms-orchestrator](rtc-rooms-orchestrator/README.md) | Room Orchestrator |
| [rtc-rooms-realtime](rtc-rooms-realtime/README.md) | Room Realtime GW |
| [rtc-rooms-node-agent](rtc-rooms-node-agent/README.md) | Room Node Agent |
| [rtc-rooms-client](rtc-rooms-client/README.md) | Client |

A consumer may call only a path listed in the provider folder. Adding, removing, or renaming a path, changing its auth, a required field, a status a consumer depends on, or a consumer, needs an update of the provider folder and every consumer folder in the same change.

Service READMEs list the same HTTP paths for local start. These folders are the cross-service inventory.

## Exposure

Entry is nginx. Users reach Room Service HTTP and Room Realtime GW WebSocket through Entry. Internal and actuator paths stay on the Docker network.

| Path | Entry |
|---|---|
| `/ws/` | proxy to Room Realtime GW |
| `/internal/**`, `/actuator/**` | 404 |
| every other path, including `/authentication/**`, `/rooms/**`, `/invites/**`, `/api/health-check/**`, `/swagger-ui.html` | proxy to Room Service |

Local HTTP: `http://localhost:18080`. Clients open WS at `/ws/`.

Room Service calls Room Orchestrator at `http://room-orchestrator:8080`. Room Orchestrator calls a Room Node Agent at `agentUrl` from `node:{id}:address`. Room Orchestrator, Room Realtime GW, and Room Node Agent call Room Service at `http://room-service-1:8080` and `http://room-service-2:8080`.

## Auth and headers

| Caller | Credential |
|---|---|
| Client → Room Service | `Authorization: Bearer <client JWT>` except register and login |
| Client → Room Realtime GW | client JWT as WS `{type:auth, token}` or handshake `Authorization: Bearer …` |
| Room Realtime GW → Room Service | the same client JWT |
| Room Service, Room Orchestrator, Room Node Agent on `/internal/**` | `X-Internal-Token` |
| LiveKit → Room Node Agent | webhook JWT in `Authorization`, signed with the LiveKit API secret |
| Room Node Agent → LiveKit | LiveKit Room Service JWT (`roomCreate`, `roomList`, `roomAdmin`) |

Missing or wrong internal token → 401 `{"error":"unauthorized"}`. Missing or invalid client JWT on a protected Room Service path → 401. Services accept and return `X-Request-Id`. Error bodies are `{"error":"<reason>"}`.

Room Service, Room Orchestrator, and Room Node Agent send `X-Internal-Token` on Feign calls to `/internal/**`. Room Realtime GW sends the client JWT on `GET /rooms/{roomId}`.

## Call map

| Consumer | Provider | API | Used when |
|---|---|---|---|
| Client | Room Service | public HTTP | login, rooms, membership, voice |
| Client | Room Realtime GW | `/ws/` | auth, subscribe, room events |
| Client | LiveKit | WebRTC | audio after `voice/join` or `relocate` |
| Room Service | Room Orchestrator | `/internal/rooms/{roomId}/place` | `voice/join` |
| Room Service | Room Orchestrator | `/internal/rooms/{roomId}/close` | room delete |
| Room Service | Room Orchestrator | `/internal/rooms/{roomId}/participants/{userId}/remove` | leave, kick, reconnect, join timeout |
| Room Orchestrator | Room Service | `/internal/rooms/{roomId}/voice-reconnect` | failover join timeout |
| Room Realtime GW | Room Service | `GET /rooms/{roomId}` | WS subscribe membership |
| Room Orchestrator | Room Node Agent | `/internal/rooms/{roomId}/open` | place, failover |
| Room Orchestrator | Room Node Agent | `/internal/rooms/close` | room close, failover |
| Room Orchestrator | Room Node Agent | `/internal/rooms/{roomId}/participants/{userId}/remove` | forwarded from Room Service |
| Room Orchestrator | Room Service | `/internal/livekit-token` | failover `relocate` |
| Room Node Agent | Room Service | `/internal/livekit/participant-joined`, `/internal/livekit/participant-left` | LiveKit webhook |
| Room Node Agent | LiveKit | Twirp RoomService | open, close, remove, list rooms |
| LiveKit | Room Node Agent | `/livekit/webhook` | participant join and leave |
| LiveKit watchdog | Room Node Agent | `/api/health-check/ping`, `/api/livekit/status` | keep or stop LiveKit |
| Prometheus | every backend | `/actuator/prometheus` | scrape |
| Docker health | every backend | `/api/health-check/ping` | compose healthcheck |

## Drift checks

Use these folders when a service starts calling a path, or a controller changes a path.

1. The provider folder must already list the method and path.
2. The consumer must appear in that provider row, in the call map, and in the consumer folder.
3. Request fields, success body, and statuses the consumer reads must match the provider row.
4. A path used only by one service still belongs in the provider folder, because the other repositories copy the client.

Redis and event contracts: [../contracts.md](../contracts.md).

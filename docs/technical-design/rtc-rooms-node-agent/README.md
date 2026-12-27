# Room Node Agent

Repository: `rtc-rooms-node-agent`. One Agent per Media host. Orchestrator reaches it by `agentUrl`. Entry does not publish the Agent.

Index: [../README.md](../README.md).

## HTTP provided

| Method | Path | Auth | Request | Success | Consumers |
|---|---|---|---|---|---|
| GET | `/internal/livekit` | `X-Internal-Token` | — | `{reachable}` | Room Orchestrator |
| POST | `/internal/rooms/{roomId}/open` | `X-Internal-Token` | `{placementIteration}` | 204 | Room Orchestrator |
| POST | `/internal/rooms/close` | `X-Internal-Token` | `{roomIds}` | 204 | Room Orchestrator |
| POST | `/internal/rooms/{roomId}/participants/{userId}/remove` | `X-Internal-Token` | — | 204 | Room Orchestrator |
| POST | `/livekit/webhook` | LiveKit webhook JWT | LiveKit event body | 204 | LiveKit of that host |
| GET | `/api/health-check/ping` | none | — | `{status:"ok"}` | watchdog, Docker healthcheck |
| GET | `/api/livekit/status` | none | — | `{keep}` | LiveKit watchdog |
| GET | `/actuator/prometheus` | none | — | metrics | Prometheus |

`GET /internal/livekit` returns `{reachable:true}` when LiveKit on that host answers `ListRooms`. Orchestrator treats a missing heartbeat as a live media node while that answer is true.

`open` creates the LiveKit room. Room placed on another node, or a stale `placementIteration`, → 409. LiveKit down → 503. Orchestrator treats any open failure as place failure. The Agent refreshes `node:{id}:heartbeat` only while LiveKit answers.

The webhook accepts `participant_joined`, `participant_left`, and `participant_connection_aborted`. The Agent forwards join and leave to Room Service only while the room stays on this node. Notify tries every Room Service URL and retries that round up to 3 times. If Room Service still has not accepted the event, or Redis is down, the webhook returns 503 so LiveKit retries. The Agent also keeps the undelivered participant event and retries it every 1 s until Room Service accepts it. A later leave of the same participant drops a queued join of that sid. Invalid webhook signature → 401.

Watchdog starts LiveKit only after ping succeeds and status is `{keep:true}`. After two misses it stops LiveKit.

## HTTP consumed

| Provider | Path | Used when |
|---|---|---|
| LiveKit | `POST /twirp/livekit.RoomService/CreateRoom` `{name, empty_timeout, departure_timeout, max_participants}` | `open` |
| LiveKit | `POST /twirp/livekit.RoomService/DeleteRoom` `{room}` | `close`, rooms still open on this LiveKit whose session names another node |
| LiveKit | `POST /twirp/livekit.RoomService/RemoveParticipant` `{room, identity}` | `remove` |
| LiveKit | `POST /twirp/livekit.RoomService/ListRooms` | placement check, metrics |
| Room Service | `POST /internal/livekit/participant-joined` | webhook join |
| Room Service | `POST /internal/livekit/participant-left` | webhook leave or aborted |

Provider folder for Room Service: [../rtc-rooms-service/README.md](../rtc-rooms-service/README.md).

CreateRoom uses `empty_timeout` 300, `departure_timeout` 20, and `max_participants` from `VOICE_MAX`. LiveKit room name is the rtc-rooms `roomId`. Participant identity is `userId`. Room Service calls send `X-Internal-Token`. LiveKit Room Service calls send a JWT with `roomCreate`, `roomList`, and `roomAdmin`.

## LiveKit

LiveKit is the SFU of one Media host. Clients connect with the join token from Room Service. Room Node Agent is the only rtc-rooms process that calls the LiveKit Room Service API and receives LiveKit webhooks. LiveKit of that host is the caller of `/livekit/webhook`: compose sets `LIVEKIT_WEBHOOK_URL`, and the watchdog writes that URL into `/etc/livekit.yaml`.

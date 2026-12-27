# Room Realtime GW

Repository: `rtc-rooms-realtime`. Clients reach `/ws/` through Entry. The GW REST API is not published through Entry.

Index: [../README.md](../README.md).

## WebSocket provided

Path: `/ws/`. Consumers: Client.

Until authentication succeeds the socket accepts only `auth`. Auth timeout is 5 s.

Client messages:

```json
{"type":"auth","token":"<client jwt>"}
{"type":"subscribe","roomId":"<uuid>"}
{"type":"unsubscribe","roomId":"<uuid>"}
```

Control messages have `version` = 1: `auth_ok`, `subscribed`, `unsubscribed`, `error`. Room events from Redis `room-events` are forwarded unchanged. `relocate` goes only to sockets of that `userId`. After `kicked`, that user is unsubscribed. After `room_deleted`, every local socket of the room is unsubscribed.

Subscribe calls Room Service `GET /rooms/{roomId}` with the client JWT. The current Client authenticates with the first WS message.

## HTTP consumed

Provider folder: [../rtc-rooms-service/README.md](../rtc-rooms-service/README.md).

| Provider | Path | Used when |
|---|---|---|
| Room Service | `GET /rooms/{roomId}` | WS `subscribe` |

200 means member. 401, 403, or 404 means not a member. Any other failure is retried on the next Room Service URL.

## Other paths

| Method | Path | Consumers |
|---|---|---|
| GET | `/api/health-check/ping` | Docker healthcheck |
| GET | `/actuator/prometheus` | Prometheus |
| GET | `/swagger-ui.html`, `/v3/api-docs` | local operators on the Docker network |

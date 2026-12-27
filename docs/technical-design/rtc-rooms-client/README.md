# Client

Repository: `rtc-rooms-client`. The browser talks HTTP and WS to Entry. Audio goes to the LiveKit `wsUrl` from `voice/join` or `relocate`.

Index: [../README.md](../README.md).

The Client provides no HTTP API to other rtc-rooms services.

## HTTP and WS consumed

| Client action | API | Provider folder |
|---|---|---|
| register, login | Room Service `/authentication/register`, `/authentication/login` | [../rtc-rooms-service/README.md](../rtc-rooms-service/README.md) |
| room list and mutations | Room Service `/rooms`, `/rooms/{id}`, `/invites/{code}/accept` | [../rtc-rooms-service/README.md](../rtc-rooms-service/README.md) |
| members, invites, kick, leave | Room Service `/rooms/{id}/members`, `/invites`, `/leave` | [../rtc-rooms-service/README.md](../rtc-rooms-service/README.md) |
| voice list, join, leave | Room Service `/rooms/{id}/voice`, `/voice/join`, `/voice/leave` | [../rtc-rooms-service/README.md](../rtc-rooms-service/README.md) |
| live events | Room Realtime GW `/ws/` | [../rtc-rooms-realtime/README.md](../rtc-rooms-realtime/README.md) |
| audio | LiveKit at `wsUrl` with the LiveKit token | Room Node Agent host |

After 503 the client retries `voice/join` for up to 10 s, with a random pause of up to 1 s between attempts. After a WS reconnect it authenticates, subscribes, and re-reads members and the voice list.

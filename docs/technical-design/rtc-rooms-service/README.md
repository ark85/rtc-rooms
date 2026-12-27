# Room Service

Repository: `rtc-rooms-service`. Public HTTP goes through Entry. Internal HTTP is Docker-network only.

Index: [../README.md](../README.md).

## HTTP provided

### Public HTTP

Client JWT on every path except register and login.

| Method | Path | Request | Success | Consumers |
|---|---|---|---|---|
| POST | `/authentication/register` | `{userId, password}` | `{token}` | Client |
| POST | `/authentication/login` | `{userId, password}` | `{token}` | Client |
| GET | `/rooms` | — | `[{id, title, roomOwnerUserId, maxVoice, createdAt}]` | Client |
| POST | `/rooms` | `{title}` | room | Client |
| GET | `/rooms/{roomId}` | — | room | Client; Room Realtime GW membership check |
| PATCH | `/rooms/{roomId}` | `{title}` | room | Client, room owner |
| DELETE | `/rooms/{roomId}` | — | 204 | Client, room owner |
| POST | `/rooms/{roomId}/invites` | `{ttlSeconds?}` or empty | `{code, roomId, expiresAt}` | Client, room owner |
| POST | `/invites/{inviteCode}/accept` | — | room | Client |
| GET | `/rooms/{roomId}/members` | — | `{userIds}` | Client, member |
| POST | `/rooms/{roomId}/members` | `{userId}` | 204 | Client, room owner |
| DELETE | `/rooms/{roomId}/members/{userId}` | — | 204 | Client, room owner |
| POST | `/rooms/{roomId}/leave` | — | 204 | Client, member who is not the room owner |
| GET | `/rooms/{roomId}/voice` | — | `{userIds}` | Client, member |
| POST | `/rooms/{roomId}/voice/join` | — | `{wsUrl, token, nodeId, placementIteration}` | Client, member |
| POST | `/rooms/{roomId}/voice/leave` | — | 204 | Client, member |

Room Realtime GW treats `GET /rooms/{roomId}` as a membership check: 200 means member; 401, 403, or 404 means not a member; any other failure is retried on the next Room Service URL.

Statuses the client depends on:

| Status | When |
|---|---|
| 400 | invalid body |
| 401 | missing JWT, or login credentials |
| 403 | not a member, room-owner-only action, room owner leave, kick room owner |
| 404 | room, invite, or user missing; expired invite |
| 409 | user already exists; voice room full |
| 503 | no node capacity, placement unavailable, Redis or Postgres down |

`voice/join` calls Room Orchestrator `place`. Orchestrator 503 becomes Room Service 503 `no node capacity`. Other place failures become 503 `placement unavailable`.

Room delete calls Orchestrator `close`. Leave, kick, voice leave, reconnect, and join timeout call Orchestrator `remove`. Those Orchestrator calls ignore Feign failure after the local state change.

### Internal HTTP

`X-Internal-Token`. Entry returns 404.

| Method | Path | Request | Success | Consumers |
|---|---|---|---|---|
| POST | `/internal/livekit-token` | `{userId, roomId, nodeId, placementIteration}` | `{token}` | Room Orchestrator, failover |
| POST | `/internal/rooms/{roomId}/voice-reconnect` | — | 204 | Room Orchestrator, failover |
| POST | `/internal/livekit/participant-joined` | `{roomId, userId, nodeId, placementIteration, participantSid?}` | 204 | Room Node Agent |
| POST | `/internal/livekit/participant-left` | same | 204 | Room Node Agent |

`/internal/livekit-token` signs only when the user is still a member, still in voice, and `nodeId` and `placementIteration` match `room:{id}:session`. Otherwise 404 and Orchestrator skips `relocate` for that user. A successful sign starts the 30 s join timeout. `/internal/rooms/{roomId}/voice-reconnect` starts that timeout for every user currently in `room:{id}:voice`. Room Orchestrator calls it when failover of the node begins.

Participant events are applied only when `nodeId` and `placementIteration` match the current session. A late event still returns 204.

### Other paths

| Method | Path | Consumers |
|---|---|---|
| GET | `/api/health-check/ping` | Docker healthcheck; also reachable through Entry → `{status:"ok"}` |
| GET | `/actuator/prometheus` | Prometheus |
| GET | `/swagger-ui.html`, `/v3/api-docs` | local operators through Entry |

## HTTP consumed

Provider folder: [../rtc-rooms-orchestrator/README.md](../rtc-rooms-orchestrator/README.md).

| Provider | Path | Used when |
|---|---|---|
| Room Orchestrator | `POST /internal/rooms/{roomId}/place` | `voice/join` |
| Room Orchestrator | `POST /internal/rooms/{roomId}/close` | room delete |
| Room Orchestrator | `POST /internal/rooms/{roomId}/participants/{userId}/remove` | leave, kick, reconnect, join timeout |

Orchestrator URL: `http://room-orchestrator:8080`. Calls send `X-Internal-Token`.

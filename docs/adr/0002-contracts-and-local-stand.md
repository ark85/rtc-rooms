# ADR 0002. Contracts and compose deploy

- Status: Accepted
- Date: 2026-12-23

## Context

The services of rtc-rooms live in separate repositories. Redis keys and room events had no writer and no version, so each service could read them differently.

[ADR 0001](0001-initial-design.md) remains the baseline. This ADR adds contracts between services and the Media host watchdog.

## Decision

### Contracts

[contracts.md](../contracts.md) is the source for Redis keys, the `room-events` channel, and LiveKit tokens. The table lists type, value, writer, readers, and TTL of every key.

- Each key has one writer. Only the writer writes and deletes it.
- Readers of a key are the services named in that table. Room Orchestrator, Room Node Agent, and Room Service read `room:{id}:session`.
- Each event type has one publisher.
- Every event has the envelope `version`, `type`, `roomId`.
- A node is available when `node:{id}:heartbeat` exists and `node:{id}:agent` equals that `nodeId`.
- A missing heartbeat while Redis is down, or during the recovery grace after Redis returns, is not a dead node. A missing heartbeat is also not a dead node while the Agent still reports that LiveKit on that host answers.

### Relocate

- `relocate` carries a personal token, because LiveKit binds the token to the user identity.
- Room Service signs the token only if the user is still a member and still in voice at sign time.
- Room Realtime GW delivers `relocate` only to the sockets of that user.
- Tokens are not logged.

### Compose

- docker-compose may run local, demo, and production deploys.
- rtc-rooms-service holds the compose file and metrics. The inventory matches [deployment.mmd](../diagrams/deployment.mmd).
- rtc-rooms-node-agent owns the local demo Media hosts `livekit-1` and `livekit-2`.
- Capacity 1M / 3M is not a compose acceptance test.

### Media host watchdog

If the Room Node Agent process is gone, LiveKit on that host must stop. ADR 0001 names systemd for this on a Media host.

Any mechanism is allowed if it keeps that effect: systemd, a compose dependency or restart policy, a container entrypoint, or another supervisor. rtc-rooms-node-agent chooses and documents the mechanism for its deploy.

### Metrics

- `voice_users` is exported by Room Node Agent.
- RTO is exported by Room Orchestrator: from expiry of `node:{id}:heartbeat` to `PUBLISH` of `relocate`. This is part of recovery. The 30 s client retry window in [ADR 0001](0001-initial-design.md) starts at the client connection-problem state. If voice is not restored, the UI stays in Connection problems and the user can leave voice and join again.
- Dual-home is counted from the rooms each Agent sees in LiveKit, not from `room:{id}:session`. Each Agent exports `livekit_room` with `room_id` for every room open on its LiveKit.

## Consequences

- A contract change needs a new ADR.
- Placement and failover share one definition of a live node: heartbeat plus matching `node:{id}:agent`.
- Pub/sub may drop events. Clients recover by `voice/join` and by re-reading the voice list.

# rtc-rooms

Voice rooms service.

Architecture: [docs/README.md](docs/README.md). Service APIs: [docs/technical-design/](docs/technical-design/).

## How to start

Start the repositories in this order. Each service has its own README with the same start steps.

1. `rtc-rooms-service` — Room Service, Postgres, Redis, Entry, monitoring
2. `rtc-rooms-orchestrator`
3. `rtc-rooms-realtime`
4. `rtc-rooms-node-agent`
5. `rtc-rooms-client`

In every backend repository:

* Fill `.env` from `.env.example`
  * Generate `JWT_SECRET` by e.g. `Encoders.BASE64.encode(Jwts.SIG.HS256.key().build().getEncoded())`
  * Generate LiveKit keys with `docker run --rm livekit/livekit-server:v1.9.11 generate-keys`
  * Use the same `JWT_SECRET`, `INTERNAL_TOKEN`, `REDIS_PASSWORD`, `ROOM_EVENTS_CONTRACT_VERSION`, and LiveKit keys in every repository that needs them
* Call `docker compose up -d`
  * Add `--build` after application changes

HTTP: `http://localhost:18080`. Client: `http://localhost:5173` or `http://localhost:18090`.

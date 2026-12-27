# rtc-rooms architecture

Voice rooms: one room on one LiveKit node, at most 25 users in voice, one datacenter. Membership has no size cap.

Target: 1M concurrent voice users, join p95 &lt; 1.5 s. After the client detects a connection problem it retries returning to voice for up to 30 s; if that fails, the UI stays in Connection problems and the user can leave voice and join again.

| File | Content |
|---|---|
| [architecture.md](architecture.md) | C4 context, containers, data, runtime |
| [technical-design/](technical-design/) | HTTP and WebSocket APIs, one folder per service |
| [contracts.md](contracts.md) | Redis keys, room events, LiveKit tokens between services |
| [diagrams/context.mmd](diagrams/context.mmd) | C4 L1 |
| [diagrams/containers.mmd](diagrams/containers.mmd) | C4 L2 |
| [diagrams/deployment.mmd](diagrams/deployment.mmd) | processes, replicas, proxies |
| [diagrams/flows/voice-join.mmd](diagrams/flows/voice-join.mmd) | voice join |
| [diagrams/flows/failover.mmd](diagrams/flows/failover.mmd) | media node failover |
| [adr/](adr/) | architecture decisions |

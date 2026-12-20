# rtc-rooms architecture

Voice rooms: one room on one LiveKit node, at most 25 users in voice, one datacenter. Membership has no size cap.

Target: 1M concurrent voice users, join p95 &lt; 1.5 s, failover RTO p95 &lt; 10 s.

| File | Content |
|---|---|
| [architecture.md](architecture.md) | C4 context, containers, data, runtime |
| [diagrams/context.mmd](diagrams/context.mmd) | C4 L1 |
| [diagrams/containers.mmd](diagrams/containers.mmd) | C4 L2 |
| [diagrams/deployment.mmd](diagrams/deployment.mmd) | processes, replicas, proxies |
| [adr/](adr/) | architecture decisions; [0001](adr/0001-initial-design.md) is the initial design |

# ADR 0003. Contract readers, session checks, and shared LiveKit secret

- Status: Accepted
- Date: 2026-12-23

## Context

[ADR 0002](0002-contracts-and-local-stand.md) made [contracts.md](../contracts.md) the source for Redis keys. Several entries did not match the design runtime.

Room Node Agent decides ownership from `room:{id}:session`. The table listed only Room Orchestrator as a reader.

Room Service signed a LiveKit token for `relocate` from the `nodeId` in the internal request. A token could be signed for a node that does not hold the room.

`node:{id}:owner` named Room Orchestrator as a reader, but the value format was missing. `node:{id}:addr` and `node:{id}:load` also had no value format, so readers could disagree.

[ADR 0001](0001-initial-design.md) signed each LiveKit token with that node's secret. Room Service then had to keep a key pair for every Media host. Adding hosts meant updating Room Service configuration.

## Decision

- Room Node Agent and Room Service are readers of `room:{id}:session`. The owner stays Room Orchestrator.
- `node:{id}:owner` is the string `nodeId`. Room Orchestrator treats a node as available only when `node:{id}:hb` exists and `node:{id}:owner` equals that `nodeId`.
- `node:{id}:addr` is JSON `{agentUrl, wsUrl}`.
- `node:{id}:load` is the number of users currently in voice on that LiveKit.
- `orchestrator:leader` is the leader instance id, TTL 3 s.
- Room Service signs a relocate token only when the user is still a member, still in voice, and the session `nodeId` and `placementIteration` equal the requested placement.
- Participant join and leave events are applied only when the reporting `nodeId` and `placementIteration` match that session.
- LiveKit uses one shared API key and secret. The token is per user and room. The node is chosen by `wsUrl`.

Version stays 1: keys, owners, and event types do not change.

## Consequences

- Agent ownership checks, relocate signing, and participant events use the same session key.
- Placement and failover share one definition of a live, owned node.
- A relocate token is bound to the current placement of the room.
- A late relocate request from an earlier stay of the same node does not get a token, because `placementIteration` grew when the room moved.
- A late event from the previous node does not change voice presence.
- A late event from an earlier stay of the same node does not change voice presence, because `placementIteration` grew when the room moved.
- A new Media host does not add a LiveKit secret to Room Service.
- A leaked LiveKit secret is valid on every host. Room isolation stays with placement, `wsUrl`, and Agent ownership.

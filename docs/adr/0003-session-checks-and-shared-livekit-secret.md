# ADR 0003. Session checks and shared LiveKit secret

- Status: Accepted
- Date: 2026-12-23

## Context

[ADR 0002](0002-contracts-and-local-stand.md) made [contracts.md](../contracts.md) the source for Redis keys and LiveKit tokens.

Room Service signed a LiveKit token for `relocate` from the `nodeId` in the internal request. A token could be signed for a node that does not hold the room.

Participant join and leave events could change voice presence after the room had already moved to another node.

[ADR 0001](0001-initial-design.md) signed each LiveKit token with that node's secret. Room Service then had to keep a key pair for every Media host. Adding hosts meant updating Room Service configuration.

## Decision

- Room Service signs a relocate token only when the user is still a member, still in voice, and the session `nodeId` and `placementIteration` equal the requested placement.
- Participant join and leave events are applied only when the reporting `nodeId` and `placementIteration` match the current `room:{id}:session`.
- LiveKit uses one shared API key and secret. The token is per user and room. The node is chosen by `wsUrl`.

## Consequences

- Agent placement checks, relocate signing, and participant events use the same session key.
- A relocate token is bound to the current placement of the room.
- A late relocate request from an earlier stay of the same node does not get a token, because `placementIteration` grew when the room moved.
- A late event from the previous node does not change voice presence.
- A late event from an earlier stay of the same node does not change voice presence, because `placementIteration` grew when the room moved.
- A new Media host does not add a LiveKit secret to Room Service.
- A leaked LiveKit secret is valid on every host. Room isolation stays with placement, `wsUrl`, and the Agent placement check.

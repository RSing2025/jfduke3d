# T02 — Enemy AI architecture

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
Common actor loop locates player and passes actor, player and distance to execute; camera/reactor special cases handled natively. Actor toggle changes visibility/collision state.

[Source: actors.c lines 4100–4300](https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L4100-L4300)

## Proposed STATION ZERO design
Shared actor controller, data-driven capabilities, explicit attack/pain/death and faction states.

## Proposed acceptance tests (not run)
Test detection, disengagement, attack cancellation, hack allegiance and death once per actor.

## Open evidence
Original CON behavior and interpreter opcodes not audited.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

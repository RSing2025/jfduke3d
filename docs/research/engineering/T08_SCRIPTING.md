# T08 — Gameplay scripting

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
Native logic delegates generic actors to execute with actor/player/distance. Reactor native logic activates tagged master switches. Confirms hybrid dispatch, not scripting language semantics.

[Source: actors.c lines 4100–4300](https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L4100-L4300)

## Proposed STATION ZERO design
Prefer typed data and reusable actions over a new interpreter unless current engine needs one.

## Proposed acceptance tests (not run)
Validate invalid action references and deterministic objective transitions; no arbitrary script execution needed.

## Open evidence
Parser, interpreter and original scripts pending.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

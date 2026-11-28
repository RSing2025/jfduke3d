# T11 — Save systems and persistence

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
saveplayer writes version, mode, slot name, episode, level, difficulty, map path, screenshot and world arrays. This is observed save layout prefix only.

[Source: menues.c lines 484–560](https://github.com/RSing2025/jfduke3d/blob/master/src/menues.c#L484-L560)

## Proposed STATION ZERO design
Versioned explicit save schema, stable object IDs, atomic write and validated migration; persist sabotage/cred/alert.

## Proposed acceptance tests (not run)
Round-trip each ending and secret state; reject corrupted/incompatible saves without losing previous valid slot.

## Open evidence
Full serialization and restore coverage pending.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

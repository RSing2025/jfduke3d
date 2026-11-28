# T07 — Physics and collision

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
movesprite distinguishes effects, enemies and projectiles; clipmove radius varies; some enemy sector restrictions roll movement back; vertical movement checked against cached ceiling/floor.

[Source: actors.c lines 459–555](https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L459-L555)

## Proposed STATION ZERO design
Separate collision profiles for ground, flying, large actors and projectiles; use explicit permitted zones.

## Proposed acceptance tests (not run)
Test narrow door, wall collision, floor/ceiling boundaries and projectile contact.

## Open evidence
Underlying Build clipmove and player collision algorithms pending.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

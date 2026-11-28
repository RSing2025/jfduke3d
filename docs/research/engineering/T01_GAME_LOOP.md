# T01 — Game loop and simulation

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
The outer loop processes events and console commands, conditionally calls moveloop, handles end-of-level, calculates a clamped interpolation fraction from clock difference and TICSPERFRAME, then calls displayrooms/displayrest and nextpage. A timer catch-up loop follows.

[Source: game.c lines 8040–8200](https://github.com/RSing2025/jfduke3d/blob/master/src/game.c#L8040-L8200)

## Proposed STATION ZERO design
Keep authoritative simulation and rendering separate; inspect existing Station Zero timing before changes.

## Proposed acceptance tests (not run)
Compare shot counts, movement and power depletion over equal simulation duration at 30/60/120 FPS; test pause and level transitions.

## Open evidence
moveloop internals, clock constants and catch-up limits not audited.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

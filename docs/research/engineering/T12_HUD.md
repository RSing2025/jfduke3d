# T12 — HUD and interface architecture

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
statusbarsprite scales logical coordinates and anchors them according to screen size, then calls rotatesprite; fragbar has own placement; patchstatusbar begins region logic.

[Source: game.c lines 75–115](https://github.com/RSing2025/jfduke3d/blob/master/src/game.c#L75-L115)

## Proposed STATION ZERO design
Responsive logical HUD layout driven by live ammo, health, powers and alert; no baked ammunition digits.

## Proposed acceptance tests (not run)
Test phone and desktop aspect ratios, safe areas, live ammo and reload updates.

## Open evidence
Full HUD data binding and accessibility behavior pending.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

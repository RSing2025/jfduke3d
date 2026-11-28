# T04 — Lighting and atmosphere

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
animatewalls swaps screen tiles for brief static effects, cycles damaged screens, pans forcefield overlays and alters their animation on impact. This is material animation evidence, not full dynamic lighting implementation.

[Source: sector.c lines 409–520](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c#L409-L520)

## Proposed STATION ZERO design
Use stateful material animations for screens, forcefields and alarms; separate actual lighting budget.

## Proposed acceptance tests (not run)
Verify screen restoration, forcefield hit cue and emergency-state readability.

## Open evidence
Sector shading effectors and renderer lighting not audited.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

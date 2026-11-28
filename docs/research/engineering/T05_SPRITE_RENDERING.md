# T05 — Sprite rendering and animation

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
displayweapon uses kickback counter, weapon position, sine sway, hard landing and shade/palette; certain animation states suppress ordinary weapon display. Logical position references a 320-wide coordinate convention.

[Source: player.c lines 1355–1450](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c#L1355-L1450)

## Proposed STATION ZERO design
Separate sprite frames from procedural offsets, anchor metadata and state priority; retain consistent pixel sampling.

## Proposed acceptance tests (not run)
Test no overlap between access animation and weapon fire, no recoil drift, clean alpha and scaling.

## Open evidence
World-facing sprite angle selection and renderer internals pending.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

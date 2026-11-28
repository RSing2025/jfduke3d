# T10 — Level editor and production tools

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
Map preprocessing recognizes tags, ceiling textures and exit markers; official JFDuke docs expose map, changelevel, god, noclip and rendering commands. No editor code inspected.

[Source: premap.c lines 702–770](https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c#L702-L770)

## Proposed STATION ZERO design
Add map validation and developer-only warp/debug tools; expose typed authoring fields instead of magic numbers.

## Proposed acceptance tests (not run)
Detect duplicate IDs, dangling triggers and unreachable required exits; disable cheats in release if required.

## Open evidence
Editor implementation, file format and Station Zero authoring workflow pending.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

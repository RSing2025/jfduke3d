# T09 — Performance and asset management

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
cacheit loads common sprites, wall/overlay tiles, sector surfaces and visible map sprite resources; optional OpenGL precache; sounds are preloaded separately.

[Source: premap.c lines 241–340](https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c#L241-L340)

## Proposed STATION ZERO design
Build level manifests including runtime spawn dependencies; measure loading, memory and frame times before optimization.

## Proposed acceptance tests (not run)
Test cold load, repeated transitions, missing assets and peak combat with instrumentation.

## Open evidence
No profiling run or device budgets verified.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

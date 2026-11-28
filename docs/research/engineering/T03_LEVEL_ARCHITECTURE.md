# T03 — Level and sector architecture

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
Prelevel resets automap visibility, scans sector tags for secret totals and exits, configures parallax ceiling backgrounds. Sector animation code (sector.c 274–350) moves geometry toward targets and carries players and sprites on moving floors.

[Source: premap.c lines 702–770](https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c#L702-L770)

## Proposed STATION ZERO design
Map entities with stable IDs, typed triggers, references to doors/lifts and objective flags.

## Proposed acceptance tests (not run)
Test linked switch, lift rider, missing target and secret counted once.

## Open evidence
Map binary format, editor workflow and full tag catalog pending.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.

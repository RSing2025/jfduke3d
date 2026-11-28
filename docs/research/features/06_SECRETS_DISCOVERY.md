# Discover — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## D01 — Hidden rooms and secret counting

**User story:** As a player, I want to experience hidden rooms and secret counting so that I can find optional rewards.

**Proposed acceptance and test:** Enter secret sector and verify count increases once; repeat visit test.

**Art/audio dependencies (candidate):** Environmental clues and feedback.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — checksectors L2924; secret_rooms L2938; premap.c:prelevel L747.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## D02 — Hidden pickups and alternate routes

**User story:** As a player, I want to experience hidden pickups and alternate routes so that I can find optional rewards.

**Proposed acceptance and test:** Find optional reward and route; map-specific placement pending.

**Art/audio dependencies (candidate):** Hidden doors and pickups.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — checksectors L2924; actors.c:addweapon L144.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## D03 — Secret levels and Easter eggs

**User story:** As a player, I want to experience secret levels and easter eggs so that I can find optional rewards.

**Proposed acceptance and test:** Verify alternate exits and optional interactions against original maps; not yet confirmed.

**Art/audio dependencies (candidate):** Map-specific assets.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — checksectors L2924; premap.c:enterlevel L1412.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

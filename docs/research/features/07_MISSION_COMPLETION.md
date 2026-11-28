# Complete mission — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## O01 — Unlock route and exit

**User story:** As a player, I want to experience unlock route and exit so that I can progress through the game.

**Proposed acceptance and test:** Acquire access card, unlock route, activate exit.

**Art/audio dependencies (candidate):** Keycards and exit switches.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — checkhitswitch L1157; checksectors L2924; premap.c:prelevel L753.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## O02 — Hazards and scripted encounters

**User story:** As a player, I want to experience hazards and scripted encounters so that I can progress through the game.

**Proposed acceptance and test:** Verify environmental damage and triggered enemy spawns.

**Art/audio dependencies (candidate):** Hazard textures and warning cues.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — checkplayerhurt L1806; operaterespawns L992; actors.c:ifsquished L239.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## O03 — Boss encounters

**User story:** As a player, I want to experience boss encounters so that I can progress through the game.

**Proposed acceptance and test:** Verify boss-specific attack and defeat progression; actor scripts and parameters pending.

**Art/audio dependencies (candidate):** Boss sprites and encounter assets.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — actors.c:moveactors L2989.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

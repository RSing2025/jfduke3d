# Interact — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## I01 — Doors, switches and access cards

**User story:** As a player, I want to experience doors, switches and access cards so that I can progress through the game.

**Proposed acceptance and test:** Operate unlocked door and reject locked access until correct key.

**Art/audio dependencies (candidate):** Door states, switches, keycards.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — operatesectors L552; checkhitswitch L1157, access cases L1195.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## I02 — Moving machinery and forcefields

**User story:** As a player, I want to experience moving machinery and forcefields so that I can progress through the game.

**Proposed acceptance and test:** Trigger machinery; verify collision and state transitions.

**Art/audio dependencies (candidate):** Moving geometry, field effects and sound.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — setanimation L350; operateforcefields L1123.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## I03 — Destruction and explosive props

**User story:** As a player, I want to experience destruction and explosive props so that I can progress through the game.

**Proposed acceptance and test:** Damage breakable surfaces and explosive props; verify debris and collision transitions.

**Art/audio dependencies (candidate):** Intact and damaged tiles, debris, explosion.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — breakwall L1558; checkhitwall L1566; checkhitsprite L1944; actors.c:hitradius L278.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## I04 — Cameras, mirrors and playful props

**User story:** As a player, I want to experience cameras, mirrors and playful props so that I can progress through the game.

**Proposed acceptance and test:** Inspect camera and mirror behavior; identify other interactables in map data.

**Art/audio dependencies (candidate):** Camera views, reflective surfaces, prop states.

**Source anchors:** [sector.c](https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c) — animatecamsprite L383; premap.c:xyzmirror L385.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

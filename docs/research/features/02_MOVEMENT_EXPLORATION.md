# Explore — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## M01 — Movement and turning

**User story:** As a player, I want to experience movement and turning so that I can progress through the game.

**Proposed acceptance and test:** Move, turn, strafe; verify collision and speed changes.

**Art/audio dependencies (candidate):** View motion and footsteps.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — getinput L1863; processinput L2343.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## M02 — Jump, crouch, swim and jetpack

**User story:** As a player, I want to experience jump, crouch, swim and jetpack so that I can progress through the game.

**Proposed acceptance and test:** Test vertical movement and environment transitions; verify equipment and collision behavior.

**Art/audio dependencies (candidate):** Water palette, equipment feedback.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — processinput L2343; setpal L37.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## M03 — Elevators and automap

**User story:** As a player, I want to experience elevators and automap so that I can progress through the game.

**Proposed acceptance and test:** Operate lift and inspect map; verify traversal and map visibility.

**Art/audio dependencies (candidate):** Lift textures, map UI.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — sector.c:operatesectors L552; menues.c:drawoverheadmap L4019.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

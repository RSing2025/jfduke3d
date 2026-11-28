# Start game — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## G01 — New game

**User story:** As a player, I want to experience new game so that I can progress through the game.

**Proposed acceptance and test:** Start a fresh campaign; verify initial level and player state.

**Art/audio dependencies (candidate):** Menu, selection feedback.

**Source anchors:** [menues.c](https://github.com/RSing2025/jfduke3d/blob/master/src/menues.c) — menus L1107; premap.c:newgame L1018.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## G02 — Episode and difficulty

**User story:** As a player, I want to experience episode and difficulty so that I can progress through the game.

**Proposed acceptance and test:** Select available episode and difficulty; verify selection persists into level.

**Art/audio dependencies (candidate):** Episode and difficulty labels.

**Source anchors:** [menues.c](https://github.com/RSing2025/jfduke3d/blob/master/src/menues.c) — menus L1107; premap.c:newgame L1018.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## G03 — Configuration and custom maps

**User story:** As a player, I want to experience configuration and custom maps so that I can progress through the game.

**Proposed acceptance and test:** Adjust settings and load supported user map; verify invalid selection handled.

**Art/audio dependencies (candidate):** Settings and map browser.

**Source anchors:** [menues.c](https://github.com/RSing2025/jfduke3d/blob/master/src/menues.c) — preparevideomenu L646; getfilenames L1087.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

# Progress — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## P01 — Level transition

**User story:** As a player, I want to experience level transition so that I can progress through the game.

**Proposed acceptance and test:** Complete map and enter correct next map; verify retained and reset state.

**Art/audio dependencies (candidate):** Loading and transition art.

**Source anchors:** [premap.c](https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c) — newgame L1018; enterlevel L1412; resetprestat L609.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## P02 — Save and load

**User story:** As a player, I want to experience save and load so that I can progress through the game.

**Proposed acceptance and test:** Save, change state, reload and compare restored state.

**Art/audio dependencies (candidate):** Save slot UI.

**Source anchors:** [premap.c](https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c) — menues.c:saveplayer L484; loadplayer L171.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## P03 — Stats and episode endings

**User story:** As a player, I want to experience stats and episode endings so that I can progress through the game.

**Proposed acceptance and test:** Verify level totals and ending triggers; statistics rendering pending source audit.

**Art/audio dependencies (candidate):** Statistics screen, cinematics, audio.

**Source anchors:** [premap.c](https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c) — resetprestat L609; menues.c:playanm L4445; endanimsounds L4269.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

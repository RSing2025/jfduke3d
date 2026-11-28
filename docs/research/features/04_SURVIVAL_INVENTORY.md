# Survive — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## S01 — Health and armor

**User story:** As a player, I want to experience health and armor so that I can stay alive and resourceful.

**Proposed acceptance and test:** Verify damage, armor absorption and death; exact pickup rules pending.

**Art/audio dependencies (candidate):** Health and armor icons, HUD.

**Source anchors:** [actors.c](https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c) — player.c:incur_damage L62; quickkill L92.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## S02 — Ammo and weapon ownership

**User story:** As a player, I want to experience ammo and weapon ownership so that I can stay alive and resourceful.

**Proposed acceptance and test:** Collect ammo, respect limits, switch available weapons.

**Art/audio dependencies (candidate):** Pickup sprites and ammo display.

**Source anchors:** [actors.c](https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c) — addammo L115; addweapon L144; checkavailweapon L185.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## S03 — Portable equipment

**User story:** As a player, I want to experience portable equipment so that I can stay alive and resourceful.

**Proposed acceptance and test:** Test medkit, Holoduke, steroids, night vision and scuba individually; rules pending.

**Art/audio dependencies (candidate):** Equipment icons and state effects.

**Source anchors:** [actors.c](https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c) — checkavailinven L165; player.c:doincrements L2131.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

# Fight — feature research v0.1

All stories and tests are reconstructed proposals, not original requirements or executed tests. Function locations are inspected source anchors; detailed branch semantics and original assets remain to audit.

## C01 — Mighty Foot and pistol

**User story:** As a player, I want to experience mighty foot and pistol so that I can engage enemies effectively.

**Proposed acceptance and test:** Attack at valid range; verify damage, firing feedback and pistol ammo.

**Art/audio dependencies (candidate):** Melee and pistol frames; impacts.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — animateknee L1228; displayweapon L1355; processinput L3802.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## C02 — Shotgun

**User story:** As a player, I want to experience shotgun so that I can engage enemies effectively.

**Proposed acceptance and test:** Fire shell, test spread, damage, ammo and cycling; exact values pending.

**Art/audio dependencies (candidate):** Weapon tiles, shell, muzzle and sound.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — shoot L492; displayweapon L1502; processinput L3845; premap.c:cachespritenum L192.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## C03 — Ripper and RPG

**User story:** As a player, I want to experience ripper and rpg so that I can engage enemies effectively.

**Proposed acceptance and test:** Test automatic fire and rocket collision; verify ammo and splash behavior.

**Art/audio dependencies (candidate):** Weapon sprites, projectile, explosion.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — shoot L858; processinput L2343; actors.c:moveweapons L2298.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## C04 — Pipe bombs and tripbombs

**User story:** As a player, I want to experience pipe bombs and tripbombs so that I can engage enemies effectively.

**Proposed acceptance and test:** Test placement or throw, trigger and damage; exact branches pending.

**Art/audio dependencies (candidate):** Bomb, mine, blast effects.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — shoot L312; actors.c:movestandables L1358.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## C05 — Shrinker, Freezethrower and Expander

**User story:** As a player, I want to experience shrinker, freezethrower and expander so that I can engage enemies effectively.

**Proposed acceptance and test:** Test each supported weapon and target response; edition-specific behavior pending.

**Art/audio dependencies (candidate):** Energy bolts and enemy state variants.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — shoot L312; processinput L2343; actors.c:moveactors L2989.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

## C06 — Enemy encounters and feedback

**User story:** As a player, I want to experience enemy encounters and feedback so that I can engage enemies effectively.

**Proposed acceptance and test:** Verify enemy attack, pain, death and damage feedback; roster and scripts pending.

**Art/audio dependencies (candidate):** Directional enemy frames, sounds and effects.

**Source anchors:** [player.c](https://github.com/RSing2025/jfduke3d/blob/master/src/player.c) — actors.c:moveactors L2989; ifhitbyweapon L853; player.c:incur_damage L62.

**Open evidence:** exact parameters, edition differences, runtime results and asset inventory are not verified.

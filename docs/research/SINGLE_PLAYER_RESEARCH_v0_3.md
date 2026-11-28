# Single-player research synthesis v0.3

Status: bounded static-source research pass, not exhaustive reverse engineering. Companion to FEATURE_CATALOG.md and features/03_COMBAT_WEAPONS_v0_2.md. All STATION ZERO proposals below are independent design recommendations, not implemented or tested. Source links refer to inspected fork master; line numbers can drift.

| Activity | Verified evidence | Proposed STATION ZERO requirement / acceptance test |
|---|---|---|
| Start | premap.c 1018–1096 newgame sets episode, level, skill, clears secret/bonus state; non-coop initialization grants pistol, knee and 48 pistol ammo. game.c 8000–8100 loads save or enters selected level. | Start clean campaign with correct difficulty, initial weapon and ammo; test restart versus resume. |
| Explore | player.c 2800–2980 separate swim, jetpack and ordinary movement branches; swimming accelerates/damps vertical velocity, jetpack clears ground/fall states, constrains ceiling/floor; wet footprints and bubbles. | Start with grounded traversal, add bounded low-gravity rooms only if approved; validate transitions, collision, landing cues. |
| Fight | actors.c 2298–2420 projectile update uses type-specific movement, collision and smoke; underwater RPG velocity is halved. actors.c 4100–4300 dispatches remaining actors via execute(i,p,x) after locating player. | Separate projectile, AI and presentation states; test collision, hit feedback and capability combinations. Exact enemy AI scripts/pain/death remain unavailable in this pass. |
| Survive | player.c 2131–2320 decrements active steroids, night vision, hologram, jetpack and scuba resources; turns off depleted equipment; scuba auto-activates underwater; air depletion accumulates damage. | Cyber powers use explicit cost, duration, exhaustion and cooldown policies; HUD reflects authoritative state. Test depletion and transitions. |
| Interact | sector.c 1157–1220 reads matching access bits for three switch palettes; player.c 2131–2320 commits access at counter 12 and clears bit. sector.c 1566–1680 breakable glass/fans update collision and art; forcefields emit ripples; mirrors break for selected explosive hits. actors.c 4100–4300 cameras rotate and may become disabled when shot; reactor destruction activates matching master switches. | Data-driven interactive objects with intact/active/disabled/destroyed states, objective triggers, sound and collision changes. Test save/load and repeated interaction. |
| Discover | premap.c 672–770 counts secret-tagged sectors; sector.c 2924–3030 secret entry clears tag, increments count and issues feedback once. | Persistent unique secret IDs, optional reward and feedback; repeated entry/load must not duplicate count. |
| Complete mission | actors.c 2989–3150 grouped targets can trigger activators, forcefields and master switches; sector.c 2924–3030 exit sectors set end-of-level state or delayed exit sound. | Explicit objective prerequisites and optional sabotage; test valid exit paths including neither objective. Boss-specific scripts not verified. |
| Progress | game.c 8000–8100 main loop runs gameplay, bonus screen and level transition on end-of-level; menues.c 484–560 saves version, episode, skill, screenshot and world arrays; 171–245 checks version and player count. | Versioned save schema; persist comms/station flags, reputation and alert; reject incompatible saves safely; test all three landing outcomes. |

## Orbital art and environment
premap.c 672–770 setupbackdrop defines MOONSKY1 and BIGORBIT1 tile-offset arrangements and parallax sky setup. Source supports tiled orbital sky backgrounds, not independently moving Earth layers. STATION ZERO proposal: original Earth panorama, starfield, observation window frames, exterior structure layers and controlled parallax; ensure no visible seams. Exact source tiles, palette, dimensions and actual map usage require original data. Breakable windows are optional authored encounters, not universal.

## Technical and research closure
Source anchors:
- https://github.com/RSing2025/jfduke3d/blob/master/src/player.c#L2131-L2320
- https://github.com/RSing2025/jfduke3d/blob/master/src/player.c#L2800-L2980
- https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L2298-L2420
- https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L2989-L3150
- https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L4100-L4300
- https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c#L1157-L1220
- https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c#L1566-L1680
- https://github.com/RSing2025/jfduke3d/blob/master/src/sector.c#L2924-L3030
- https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c#L672-L770
- https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c#L1018-L1096
- https://github.com/RSing2025/jfduke3d/blob/master/src/menues.c#L171-L245
- https://github.com/RSing2025/jfduke3d/blob/master/src/menues.c#L484-L560
- https://github.com/RSing2025/jfduke3d/blob/master/src/game.c#L8000-L8100

Original game data is separately required; official setup https://www.jonof.id.au/jfduke3d/readme.html (commercial or shareware). GPL v2 or later game code; separate Build license. No direct code or original art reuse recommended without review.

Remaining evidence: original CON actor scripts and base damage, per-enemy AI/pain/death/animation, map layouts and secret locations, full art/audio inventory, full engine/tick audit and actual runtime tests. Multiplayer outside current single-player scope. No claim that all research or SLO-28 is complete. Existing STATION ZERO tickets remain unchanged.

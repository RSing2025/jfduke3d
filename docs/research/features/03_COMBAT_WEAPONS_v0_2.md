# Combat and weapons research v0.2

## Scope and evidence
Static inspection of RSing2025/jfduke3d src/player.c lines 62–91, 490–600, 1355–1695, 3500–4120 and src/actors.c lines 115–122, 853–935. Standard Duke mode unless noted. Counter values are internal states, not milliseconds or unique art frames. No runtime test performed. Original data and scripts required for exact base damage and visual audit.

## Weapon event matrix
| Weapon | Source-observed events |
|---|---|
| Mighty Foot | Attack at 7; repeat/finish at 14 |
| Pistol | Ammo decremented when firing starts; shot and sound at 1; casing at 2; ordinary cycle resets at 5; if remaining ammo is positive and divisible by 12, clip sequence continues, eject sound 5, insert sound 8, reset 27 |
| Shotgun | Seven hitscan calls and one shell consumed at 4; availability check 13; cock sound 15; casing 24; reset 31; some counters skipped |
| Ripper | Fire and consume ammo at 3, 6, 9, 12; release/empty check at firing event; loop when held |
| RPG | Projectile and ammo decrement at 4; reset at 20 |
| Shrinker | Projectile after counter 10 |
| Expander | Projectile after counter 3 |
| Freezethrower | Projectile at 3; loop while held and ammo remains |
| Devastator | Rocket on odd counters, short cycle resets after 5; ammo check |
| Pipe bomb | Hold-dependent throw, crouched alternative, remote control in Duke mode; NAM differs |
| Tripbomb | Validates wall, proximity and other mines; placement event at 3; cycle ends at 16 |

Source: https://github.com/RSing2025/jfduke3d/blob/master/src/player.c#L3500-L4120

## Rendering and recoil
displayweapon uses kickback_pic to select tiles and offsets. Equip/holster uses squared weapon_pos; sine sway and hard landing alter vertical/horizontal positions. Shotgun uses dramatic offset changes during early firing states and six relative tile offsets plus base tile across its cycle. Pistol uses five-entry firing lookup with repeated tiles and layered magazine/reload art. RPG uses sine-derived offsets; Ripper uses vertical movement, random lateral jitter and separate flash layers. These are viewmodel effects, not proof of camera recoil. Source https://github.com/RSing2025/jfduke3d/blob/master/src/player.c#L1355-L1695

## Damage and feedback
Pistol, shotgun and Ripper share hitscan branch. Spread varies with weapon and autoaim result; base damage from actorscrptr plus random 0–5. Impact handling distinguishes sprite and world; smoke spawned on some surface hits. Player armor absorbs a nominal 20–49% of negative damage subject to integer truncation and remaining shield. addammo clamps to weapon max. ifhitbyweapon processes pending damage, returns hit type and clears pending hit; explosive categories use larger velocity impulses on player than default. Enemy pain/death behavior not fully audited.
Sources:
- https://github.com/RSing2025/jfduke3d/blob/master/src/player.c#L490-L600
- https://github.com/RSing2025/jfduke3d/blob/master/src/player.c#L62-L91
- https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L115-L122
- https://github.com/RSing2025/jfduke3d/blob/master/src/actors.c#L853-L935

## STATION ZERO proposed implementation
Independent design, not copied code. Use authoritative game-time weapon state machine (idle, equip, fire, recovery, reload, holster) with one-shot event markers for ammo consumption, hit/projectile, flash, sound, casing and magazine commit. Render sprites with weapon-specific recoil impulse and recovery, optional small camera kick, movement sway, landing offset. Avoid double recoil if art already includes movement. Separate dynamic magazine/reserve HUD; never bake numbers into art. Decouple simulation timing from unique sprite count. Test at 30/60/120 rendering FPS. Proposed Viper 30 rounds/900 RPM (66.7 ms interval), KAZE 36/600 RPM (100 ms); not verified balance targets. Viper should have brief frequent impulses; KAZE more deliberate impulses; shotgun heavier and slower; pistol sharp and brief. No arbitrary numerical recoil values until engine scale verified.

## Candidate acceptance tests
- One accepted firing event consumes exactly one round and applies one damage event or expected pellet/projectile set; no duplicate on frame skip.
- Empty magazine cannot deal damage; reload transfers only available reserve, once, at commit marker.
- Hold automatic fire across varying render rates; compare shot counts at equal simulated duration.
- Tap/release, switch during recovery, interrupt reload, pause/resume, death and empty ammo preserve consistent state.
- Flash, audio, casing and viewmodel recoil align with shot event; recovery returns to idle anchor without drift.
- Enemy hit feedback readable; mechanical and organic effects distinguished; shield and health behavior tested separately.
- Validate first-person sprite anchors, gloves, alpha, palette, muzzle position in game.

## Remaining research
Inspect full shoot branches, projectile lifecycle, actor scripts, damage constants, tick scheduling, enemy pain and death, HUD rendering. Obtain original assets lawfully; no run or art audit yet. JFDuke3D setup/license: https://www.jonof.id.au/jfduke3d/readme.html (GPL v2 or later; separate Build license).

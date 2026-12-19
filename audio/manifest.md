# Dragonling Hoard audio manifest

Generated 2026-12-11T11:50:08-05:00 (ET). Machine-readable version: `manifest.json`. Plan: `AUDIO_PLAN.md`. Licences: `LICENSES.md`.

## Engine cue mapping (today's `AudioCue` in src/engine/audio.ts)

| Engine cue | Plays asset |
|---|---|
| `tap` | `tap` |
| `merge` | `merge_t1` |
| `rare` | `rare_gilded` |
| `discover` | `discover` |
| `error` | `error` |
| `ui` | `ui` |

## Music by game state

| Game state | Asset |
|---|---|
| home/merge screen | `music_home` |
| world map | `music_map` |
| battle (World 1 fire / 2 water / 3 earth) | `music_battle_w1`, `music_battle_w2`, `music_battle_w3` |
| boss battle (World 1 / 2 / 3) | `music_boss_w1`, `music_boss_w2`, `music_boss_w3` |
| boss appears (before boss loop) | `stinger_boss_appear` |
| victory | `stinger_victory` (optional per world: stinger_victory_w1/_w2/_w3) |
| defeat | `stinger_defeat` |
| world cleared (final boss of a world) | `stinger_world_clear` |
| fallback if world unknown | battle: `music_battle_w1`, boss: `music_boss_w1` |

## Asset aliases and wiring notes

| Event / pattern | Plays / note |
|---|---|
| `egg_unlock` | `gem_egg_purchase` |
| `attack_basic` | Basic dragon attack launch/landing (4 variants, pick randomly, no immediate repeat, cap 4 voices). Separate from hit (soft damage "bop"): a basic attack can play attack_basic when it lands and hit for the damage tick, but do not stack both on the same frame at full volume (drop hit to 0.6x if both play). |
| `special_<element>` | Big element special (fire, water, earth, ice, lightning, plant, metal, air, crystal, sound; 1.2-1.6 s, 1 file each). attack_<element> stays as the lighter, shorter element attack; play special_<element> for the new special animations instead of attack_<element>, not on top of it. Max 2 voices, min interval 150 ms. Element id = the lowercase Element id in elements.ts. No special_ file for steam, magma, swamp, light or shadow: fall back to attack_<element>. |
| `gem_egg_purchase` | Gem Egg Shop: play once when the gems are spent and the egg is unlocked; egg_unlock is an alias of the same asset. Do not also play purchase_success (real-money) or ui_confirm. |
| `equip_merge` | Equipment merge (3 variants, random pick). Play when the merged piece appears. |
| `equip_snap` | Equip / unequip tap (2 variants, random pick). |

Notes: `merge`: today merge fires for merges AND in beginHatch(); give hatch its own cue "hatch" when wiring. `rare`: rolled.rare gives gilded/silvered/pearled; play rare_<type> when available, else rare_gilded.

## Playback hints

- Duck music by -8 dB (attack 60 ms, release 400 ms) under: stinger_*, discover, rare_*, level_up, purchase_success, boss_phase_change.
- Music crossfade 600 ms.
- After a battle: play stinger_victory or stinger_defeat (music ducked/stopped), then fade music_map back in over 1.5 s once the stinger ends.
- Silent switch: set AVAudioSession category .ambient (iOS 15-16.3 needs a small native plugin; iOS 16.4+ can use navigator.audioSession.type = "ambient").
- Loops: play with `AudioBufferSourceNode.loop = true` and `loopStart`/`loopEnd` from the manifest (seconds); do not loop the whole file.

## music

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `music_map` |  | `music/music_map.m4a` | 51.00 | yes: 22050–2227050 smp (0.500000–50.500000 s) | 0.55 | procedural + VCSL (CC0) | World map / team pick. Light "setting off on a picnic" feel: ukulele-style plucks, glockenspiel and marimba melody, woodblock and shaker, round bass. 96 bpm, C major, 20 bars. |
| `music_battle_w1` |  | `music/music_battle_w1.m4a` | 61.00 | yes: 22050–2668050 smp (0.500000–60.500000 s) | 0.5 | procedural + VCSL (CC0) | Normal battle stages, W1 Ember Caldera (fire). Bouncy, energetic but cute: 8th-note riff, octave-bounce bass, pop drums with fills every 8 bars. Same score in every world; this mix: warm brass lead and stabs, ukulele-style plucks, plucked bass, claps and tambourine. 128 bpm, C major, 32 bars. |
| `music_battle_w2` |  | `music/music_battle_w2.m4a` | 61.00 | yes: 22050–2668050 smp (0.500000–60.500000 s) | 0.5 | procedural + VCSL (CC0) | Normal battle stages, W2 Seaside Cove (water). Bouncy, energetic but cute: 8th-note riff, octave-bounce bass, pop drums with fills every 8 bars. Same score in every world; this mix: vibraphone and glockenspiel bells, harp arpeggios, soft pads, round sine bass, a bell every 8 bars. 128 bpm, C major, 32 bars. |
| `music_battle_w3` |  | `music/music_battle_w3.m4a` | 61.00 | yes: 22050–2668050 smp (0.500000–60.500000 s) | 0.5 | procedural + VCSL (CC0) | Normal battle stages, W3 Mesa (earth). Bouncy, energetic but cute: 8th-note riff, octave-bounce bass, pop drums with fills every 8 bars. Same score in every world; this mix: woody marimba lead and chords, nylon pluck, bongos and congas, woodblock clave, shaker. 128 bpm, C major, 32 bars. |
| `music_boss_w1` |  | `music/music_boss_w1.m4a` | 57.47 | yes: 22050–2512403 smp (0.500000–56.970590 s) | 0.5 | procedural + VCSL (CC0) | Boss and world-boss stages, W1 Ember Caldera (fire). Tense but kawaii: A minor with an E-major lift, driving octave ostinato bass, tresillo stabs, timpani on every 4-bar downbeat, 16th shakers. Same score in every world; this mix: warm brass lead and stabs, ukulele-style plucks, plucked bass, claps and tambourine. 136 bpm, 32 bars. |
| `music_boss_w2` |  | `music/music_boss_w2.m4a` | 57.47 | yes: 22050–2512403 smp (0.500000–56.970590 s) | 0.5 | procedural + VCSL (CC0) | Boss and world-boss stages, W2 Seaside Cove (water). Tense but kawaii: A minor with an E-major lift, driving octave ostinato bass, tresillo stabs, timpani on every 4-bar downbeat, 16th shakers. Same score in every world; this mix: vibraphone and glockenspiel bells, harp arpeggios, soft pads, round sine bass, a bell every 8 bars. 136 bpm, 32 bars. |
| `music_boss_w3` |  | `music/music_boss_w3.m4a` | 57.47 | yes: 22050–2512403 smp (0.500000–56.970590 s) | 0.5 | procedural + VCSL (CC0) | Boss and world-boss stages, W3 Mesa (earth). Tense but kawaii: A minor with an E-major lift, driving octave ostinato bass, tresillo stabs, timpani on every 4-bar downbeat, 16th shakers. Same score in every world; this mix: woody marimba lead and chords, nylon pluck, bongos and congas, woodblock clave, shaker. 136 bpm, 32 bars. |
| `music_home` |  | `music/music_home.m4a` | 94.66 | yes: 22050–4152391 smp (0.500000–94.158526 s) | 0.55 | procedural + VCSL (CC0) | Merge/realm home screen (style B, decided by Frank): cozy, bright lo-fi. Soft FM electric-piano keys on a Fmaj7-Em7-Dm7-Cmaj7 turnaround, warm sine bass, brushed beat (soft kick, brush swishes, cross-stick, swung shaker), vibraphone melody with music-box and glockenspiel sparkles. 82 bpm, swung 8ths, 32 bars (A intro, B melody, B' melody 2 + glock, C breakdown). |

## stinger

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `stinger_boss_appear` |  | `music/stinger_boss_appear.m4a` | 3.79 | no | 0.7 | procedural + VCSL (CC0) | Boss stage opens: soft timpani roll building up, three rising cute-serious stabs (A minor), then a round low "bwom". Duck or stop the music while it plays. |
| `stinger_victory` |  | `music/stinger_victory.m4a` | 4.37 | no | 0.7 | procedural + VCSL (CC0) | Stage victory (finish("victory")): bright marimba + glockenspiel fanfare up to C, warm chord, sparkle tail. Then fade music_map back in (see playback hints). |
| `stinger_defeat` |  | `music/stinger_defeat.m4a` | 4.43 | no | 0.6 | procedural + VCSL (CC0) | Defeat (finish("defeat")): gentle, sympathetic "aww" - a slow descending vibraphone line that lands on a soft F-to-C (plagal) major cadence. Never sad-trombone. Then fade music_map back in. |
| `stinger_world_clear` |  | `music/stinger_world_clear.m4a` | 6.04 | no | 0.7 | procedural + VCSL (CC0) | World boss first clear: longer march-like fanfare (C - A minor - G - C), marimba, warm brass, glockenspiel, harp gliss, timpani and a hand-chime bell on the final chord. |
| `stinger_victory_w1` |  | `music/stinger_victory_w1.m4a` | 4.36 | no | 0.7 | procedural + VCSL (CC0) | Optional world flavour of stinger_victory for W1 Ember Caldera (fire): same fanfare plus warm brass doubling, ukulele strum and ember sparkles. |
| `stinger_victory_w2` |  | `music/stinger_victory_w2.m4a` | 4.37 | no | 0.7 | procedural + VCSL (CC0) | Optional world flavour of stinger_victory for W2 Seaside Cove (water): same fanfare plus harp gliss, vibraphone doubling and a harbour bell at the end. |
| `stinger_victory_w3` |  | `music/stinger_victory_w3.m4a` | 4.36 | no | 0.7 | procedural + VCSL (CC0) | Optional world flavour of stinger_victory for W3 Mesa (earth): same fanfare plus conga roll and a woodblock tumble, low marimba. |

## sfx_ui

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `tap` | `tap` | `sfx/tap_a.wav`<br>`sfx/tap_b.wav`<br>`sfx/tap_c.wav` | 0.11 | no | 0.53 | procedural + VCSL (CC0) | Tiny soft wooden blip (VCSL woodblock pp + a quiet marimba tick). Plays a lot, so it is soft and dull-topped. |
| `ui` | `ui` | `sfx/ui_a.wav`<br>`sfx/ui_b.wav` | 0.13 | no | 0.38 | procedural + VCSL (CC0) | Generic button: soft round "pop" with a small upward pitch bend plus a marimba tick on G5. Default for every button. |
| `ui_open` |  | `sfx/ui_open.wav` | 0.30 | no | 0.38 | procedural + VCSL (CC0) | Panel or modal opens: two-note upward marimba pluck (G5 to C6) and a soft paper "fwip". |
| `ui_close` |  | `sfx/ui_close.wav` | 0.27 | no | 0.32 | procedural + VCSL (CC0) | Panel closes or back: the same two notes going down (C6 to G5) with a falling "fwip". |
| `ui_confirm` |  | `sfx/ui_confirm.wav` | 0.40 | no | 0.41 | procedural + VCSL (CC0) | Confirm or spend-gold button: clean "ding" (VCSL glockenspiel C6 + G6 together, marimba C6 underneath). |
| `error` | `error` | `sfx/error.wav` | 0.28 | no | 0.31 | procedural + VCSL (CC0) | Blocked action: soft low wooden "bonk-bonk" (pitched-down woodblock + a round low sine), friendly, not a buzzer. |
| `pickup` |  | `sfx/pickup_a.wav`<br>`sfx/pickup_b.wav` | 0.15 | no | 0.3 | procedural | Pick up a creature: short airy upward swoosh with a tiny sine glide. |

## sfx_merge

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `merge_t1` | `merge` | `sfx/merge_t1_a.wav`<br>`sfx/merge_t1_b.wav`<br>`sfx/merge_t1_c.wav` | 0.91–0.92 | no | 0.56 | procedural + VCSL (CC0) | Merge into a tier-1 dragon: rising 3-note VCSL marimba chime doubled by glockenspiel, starting one pentatonic step higher per tier (C-E-A area). 3 micro-variants (detune up to 6 cents, timing and velocity). |
| `merge_t2` |  | `sfx/merge_t2_a.wav`<br>`sfx/merge_t2_b.wav`<br>`sfx/merge_t2_c.wav` | 0.86–0.88 | no | 0.55 | procedural + VCSL (CC0) | Merge into a tier-2 dragon: rising 3-note VCSL marimba chime doubled by glockenspiel, starting one pentatonic step higher per tier (D-G-C area). 3 micro-variants (detune up to 6 cents, timing and velocity). |
| `merge_t3` |  | `sfx/merge_t3_a.wav`<br>`sfx/merge_t3_b.wav`<br>`sfx/merge_t3_c.wav` | 0.91–0.92 | no | 0.53 | procedural + VCSL (CC0) | Merge into a tier-3 dragon: rising 3-note VCSL marimba chime doubled by glockenspiel, starting one pentatonic step higher per tier (E-A-D area). 3 micro-variants (detune up to 6 cents, timing and velocity). |
| `merge_t4` |  | `sfx/merge_t4_a.wav`<br>`sfx/merge_t4_b.wav`<br>`sfx/merge_t4_c.wav` | 0.87–0.88 | no | 0.49 | procedural + VCSL (CC0) | Merge into a tier-4 dragon: rising 3-note VCSL marimba chime doubled by glockenspiel, starting one pentatonic step higher per tier (G-C-E area). 3 micro-variants (detune up to 6 cents, timing and velocity). |
| `hatch` |  | `sfx/hatch_a.wav`<br>`sfx/hatch_b.wav` | 1.16–1.18 | no | 0.39 | procedural + VCSL (CC0) | Egg hatches: two soft shell cracks, a cute "pip-pip" dragonling chirp, then a little glockenspiel sparkle. |
| `egg_drop` |  | `sfx/egg_drop_a.wav`<br>`sfx/egg_drop_b.wav` | 0.35 | no | 0.39 | procedural | Hatch button tapped and an egg drops onto the meadow: soft thud plus a little "boing". |
| `charge_ready` |  | `sfx/charge_ready.wav` | 0.42 | no | 0.28 | procedural + VCSL (CC0) | A Hatch charge has recharged: tiny soft glockenspiel chime (E6) with a quiet partner a fifth above. |

## sfx_reward

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `rare_gilded` | `rare` | `sfx/rare_gilded.wav` | 1.62 | no | 0.55 | procedural + VCSL (CC0) | Rare result, Gilded: BRIGHT sparkle sweep, fast rising VCSL glockenspiel run up the pentatonic, a gold "kling" chord at the top and a high shimmer. |
| `rare_silvered` |  | `sfx/rare_silvered.wav` | 2.19 | no | 0.65 | procedural | Rare result, Silvered: CLEAR, cool sparkle sweep of pure glassy sine bells (glass-harmonica feel), rising then settling on a clean octave. |
| `rare_pearled` |  | `sfx/rare_pearled.wav` | 2.38 | no | 0.57 | procedural | Rare result, Pearled: SOFT sparkle sweep, slower rounded music-box notes with a warm pad bloom underneath. |
| `discover` | `discover` | `sfx/discover.wav` | 1.82 | no | 0.76 | procedural + VCSL (CC0) | New dragon discovered: short fanfare (VCSL marimba C5-E5-G5 ... C6, short-short-short-long) doubled by glockenspiel, with a page-flip "book flash" swish at the start. |
| `gold_pickup` |  | `sfx/gold_pickup_a.wav`<br>`sfx/gold_pickup_b.wav`<br>`sfx/gold_pickup_c.wav`<br>`sfx/gold_pickup_d.wav` | 0.22–0.24 | no | 0.41 | procedural + VCSL (CC0) | Gold coin "tink": glockenspiel tone plus a soft fifth above and a marimba tick. 4 pitch variants (C7, D7, E7, G7 sounding) so bursts sound musical. Engine: cap 6 voices, at least 40 ms apart. |
| `gem_pickup` |  | `sfx/gem_pickup_a.wav`<br>`sfx/gem_pickup_b.wav`<br>`sfx/gem_pickup_c.wav` | 0.77–0.84 | no | 0.58 | procedural + VCSL (CC0) | Gem pickup: glassy crystal "chime-ting" (VCSL hand chime pitched up + glockenspiel) with a short sparkle tail; brighter and longer than gold. 3 variants. |
| `upgrade` |  | `sfx/upgrade.wav` | 0.83 | no | 0.49 | procedural + VCSL (CC0) | Shop upgrade bought: quick stepped 3-note marimba rise (C5-E5-G5) and a soft low "fwump" lift. |
| `level_up` |  | `sfx/level_up.wav` | 1.37 | no | 0.67 | procedural + VCSL (CC0) | Level up: bigger 5-note rising arpeggio (C5 D5 E5 G5 C6) on marimba and glockenspiel, ending in a shimmer. |
| `purchase_success` |  | `sfx/purchase_success.wav` | 1.67 | no | 0.86 | procedural + VCSL (CC0) | Real-money purchase completed (gems, starter pack, Pass): warm "ta-da", a G-A pickup then a full C chord (marimba, hand chimes, soft pad) and a sparkle. No coin clatter, so it feels generous rather than salesy. |
| `offline_reward` |  | `sfx/offline_reward.wav` | 1.34 | no | 0.44 | procedural + VCSL (CC0) | Offline earnings popup: gentle shower of gold tinks (about ten, pentatonic, spread over 0.8 s). |
| `gem_egg_purchase` |  | `sfx/gem_egg_purchase.wav` | 2.00 | no | 0.81 | procedural + VCSL (CC0) | Gem Egg Shop purchase: two bright gem "tink-tink" spend clinks, a soft shell "pip", a rising harp glissando into a warm glowing chime chord (G-C-D-E) and a little dragonling "pip" with sparkles. Cozy and rewarding; also use for the egg-unlock moment (egg_unlock aliases this). |

## sfx_battle

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `hit` |  | `sfx/hit_a.wav`<br>`sfx/hit_b.wav`<br>`sfx/hit_c.wav`<br>`sfx/hit_d.wav` | 0.14 | no | 0.29 | procedural + VCSL (CC0) | Generic auto-attack impact: soft padded "bop" (felt mallet on a pillow) with a tiny pitch drop. 4 variants. Engine: cap 4 voices. |
| `hit_crit` |  | `sfx/hit_crit_a.wav`<br>`sfx/hit_crit_b.wav` | 0.26–0.28 | no | 0.4 | procedural + VCSL (CC0) | Advantage (+50%) hit: the soft "bop" plus a bright sparkle "ting" on top. |
| `heal` |  | `sfx/heal.wav` | 1.17 | no | 0.5 | procedural | Heal special: soft rising harp-like gliss (Karplus-Strong plucks up the pentatonic). |
| `shield` |  | `sfx/shield.wav` | 0.95 | no | 0.3 | procedural | Shield or guard special (also a boss shield going up): glassy "vwomm" with a slow attack and gentle filter bloom. |
| `attack_basic` |  | `sfx/attack_basic_a.wav`<br>`sfx/attack_basic_b.wav`<br>`sfx/attack_basic_c.wav`<br>`sfx/attack_basic_d.wav` | 0.17 | no | 0.46 | procedural + VCSL (CC0) | Dragon basic attack: crisp "swish-thwack": a tiny rising air swipe into a tight round impact (pitch-dropped thump, woodblock tick and a short marimba pop). Snappier and brighter than the soft "hit" bop. 4 variants, each a different pitch. |

## sfx_attack

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `attack_fire` |  | `sfx/attack_fire.wav` | 0.61 | no | 0.64 | procedural + VCSL (CC0) | Fire special: cute "fwoosh" puff with warm low-mid body and tiny ember crackle sparkles. |
| `attack_water` |  | `sfx/attack_water.wav` | 1.07 | no | 0.61 | procedural + VCSL (CC0) | Water special: bubbly splash of rising bubble "plinks" over a soft wave swish. |
| `attack_earth` |  | `sfx/attack_earth.wav` | 0.73 | no | 0.43 | procedural + VCSL (CC0) | Earth special: soft round "thoomp" plus a tumble of pebble-like woodblock taps (no harsh rock noise). |
| `attack_steam` |  | `sfx/attack_steam.wav` | 0.56 | no | 0.3 | procedural | Steam special: soft kettle-like airy hiss with a little whistle chirp. |
| `attack_magma` |  | `sfx/attack_magma.wav` | 0.57 | no | 0.48 | procedural | Magma special: thick bubbling "blorp-blorp" with a low warm whoosh. |
| `attack_swamp` |  | `sfx/attack_swamp.wav` | 0.56 | no | 0.52 | procedural | Swamp special: squelchy cute "splorch" and a frog-like "boing". |
| `attack_ice` |  | `sfx/attack_ice.wav` | 0.98 | no | 0.43 | procedural + VCSL (CC0) | Ice special: crystalline crackle-freeze, high glass tings tumbling down plus a frosty swish. |
| `attack_lightning` |  | `sfx/attack_lightning.wav` | 0.52 | no | 0.22 | procedural + VCSL (CC0) | Lightning special: zappy but soft toy "zip-zip-zip" (band-limited square arpeggio sweeps, low-passed), no noise crack. |
| `attack_plant` |  | `sfx/attack_plant.wav` | 0.71 | no | 0.46 | procedural | Plant special: leafy rustle and a vine "pop-pop-pop" of rising plucks. |
| `attack_metal` |  | `sfx/attack_metal.wav` | 0.85 | no | 0.59 | procedural + VCSL (CC0) | Metal special: gentle tuned anvil-bell "klong" (inharmonic bell on C5) and a light clink. |
| `attack_air` |  | `sfx/attack_air.wav` | 0.68 | no | 0.47 | procedural | Air special: breezy whoosh with a soft flute-like tail (sine with breath and vibrato, G6). |
| `attack_crystal` |  | `sfx/attack_crystal.wav` | 1.14 | no | 0.52 | procedural + VCSL (CC0) | Crystal special: prism shimmer of stacked glass bells and glockenspiel in fifths (C5 G5 C6 G6 C7) rolled quickly. |
| `attack_sound` |  | `sfx/attack_sound.wav` | 1.13 | no | 0.63 | procedural + VCSL (CC0) | Sound special ("Stunning Roar"): cute little formant-swept roar and three expanding hand-chime rings (C, E, G). |
| `attack_light` (post-launch) |  | `sfx/attack_light.wav` | 1.37 | no | 0.5 | procedural + VCSL (CC0) | Light special (post-launch element): warm choir-like pad swell with a pair of bright bells. |
| `attack_shadow` (post-launch) |  | `sfx/attack_shadow.wav` | 0.80 | no | 0.61 | procedural | Shadow special (post-launch element): soft reversed "whum" swell, cute-spooky not scary. |
| `special_fire` |  | `sfx/special_fire.wav` | 1.45 | no | 0.59 | procedural + VCSL (CC0) | Fire special burst: quick inhale whoosh, a big "FWOOM" (low thump, warm brass-like swell on C, ember crackle) and a sparkle shower on top. Bigger and warmer than attack_fire. |
| `special_water` |  | `sfx/special_water.wav` | 1.50 | no | 0.72 | procedural + VCSL (CC0) | Water special burst: rising bubble-run, a big "sploosh" wave crash (soft noise swell, round thump) and a vibraphone + harp splash arpeggio with a glittering droplet tail. Bigger and more musical than attack_water. |
| `special_earth` |  | `sfx/special_earth.wav` | 1.24 | no | 0.64 | procedural + VCSL (CC0) | Earth special burst: two heavy round stomps ("thoom-THOOM"), a low rumble, a tumble of congas and pebble woodblock taps, and a woody marimba chord. Bigger than attack_earth. |
| `special_ice` |  | `sfx/special_ice.wav` | 1.45 | no | 0.92 | procedural + VCSL (CC0) | Ice special burst: a quick glass-shard rush up, a big freezing "KRING" (stacked glass bells and glockenspiel, frosty crackle) and a tinkling shatter tail falling down. Bigger and sparklier than attack_ice. |
| `special_lightning` |  | `sfx/special_lightning.wav` | 1.15 | no | 0.69 | procedural + VCSL (CC0) | Lightning special burst: a fast rising "zip-zip-zip-zip" charge, a big toy "ZAP" (descending buzzy saw sweep, round thump, soft crackle pulses) and bright glockenspiel sparks. Bigger and louder than attack_lightning, still no harsh noise crack. |
| `special_plant` |  | `sfx/special_plant.wav` | 1.40 | no | 0.78 | procedural + VCSL (CC0) | Plant special burst: a growing vine rustle with rising plucks, then a big blooming "POP" (round thump, woody pops, marimba chord, soft flute-like petal swell) and a leafy sparkle. Bigger and fuller than attack_plant. |
| `special_metal` |  | `sfx/special_metal.wav` | 1.40 | no | 0.88 | procedural + VCSL (CC0) | Metal special burst: a double forge "klang-KLONG" (two tuned anvil bells a fifth apart, big thump, bright clink) over a ringing shimmer tail. Bigger and heavier than attack_metal. |
| `special_air` |  | `sfx/special_air.wav` | 1.45 | no | 0.54 | procedural + VCSL (CC0) | Air special burst: a swirling rising gust, a big airy "WHOOOSH" burst (tremolo wind, round puff of low air) and a flute-like G-C-D trill with chime sparkles. Bigger and swirlier than attack_air. |
| `special_crystal` |  | `sfx/special_crystal.wav` | 1.60 | no | 0.73 | procedural + VCSL (CC0) | Crystal special burst: a rolling prism arpeggio of glass bells and glockenspiel, then a big bright "TCHING" chord bloom with a glassy low swell and facet sparkles. Bigger and richer than attack_crystal. |
| `special_sound` |  | `sfx/special_sound.wav` | 1.50 | no | 0.78 | procedural + VCSL (CC0) | Sound special burst ("Stunning Roar" big version): a cute formant roar, three expanding "boom" pulses (round low thumps) ringing outward with hand chimes in C-E-G-C. Bigger and bassier than attack_sound. |

## sfx_boss

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `boss_telegraph` |  | `sfx/boss_telegraph.wav` | 1.50 | no | 0.52 | procedural + VCSL (CC0) | Boss wind-up warning (1.5 s, matches the orange telegraph glow): rising 3-pulse "bwop-bwop-BWOP" with soft ticks; the swell ends exactly at the end of the file, which is the impact moment. Start it when the wind-up starts. |
| `boss_telegraph_long` |  | `sfx/boss_telegraph_long.wav` | 2.00 | no | 0.57 | procedural + VCSL (CC0) | Same warning stretched to 2.0 s for the longer wind-ups (e.g. 2 s Shard Shower style telegraphs). |
| `boss_phase_change` |  | `sfx/boss_phase_change.wav` | 1.67 | no | 0.79 | procedural + VCSL (CC0) | World boss rage at half HP (calls two adds): cute-grumpy "hrrmph" roar, a soft big drum hit and a bell cluster. |
| `boss_roar` |  | `sfx/boss_roar.wav` | 1.34 | no | 0.64 | procedural | Boss defeated moment: short cute roar to play right before the victory stinger. |
| `boss_egg_drop` |  | `sfx/boss_egg_drop.wav` | 1.84 | no | 0.73 | procedural + VCSL (CC0) | World boss drops its boss egg: heavy-but-soft "thunk", a wobbling boing, then a special chime shimmer (distinct from the rare sweeps). |

## sfx_world

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `world_event_w1` |  | `sfx/world_event_w1.wav` | 0.67 | no | 0.46 | procedural | W1 Ember Vents banner: a soft volcanic "puff" with low bubbling. |
| `world_event_w2` |  | `sfx/world_event_w2.wav` | 1.47 | no | 0.46 | procedural + VCSL (CC0) | W2 Tide Cycle change: a clear harbour-bell tone (hand chime C6 with a glockenspiel octave). |
| `world_event_w3` |  | `sfx/world_event_w3.wav` | 0.97 | no | 0.32 | procedural + VCSL (CC0) | W3 Rumble Tremors banner: gentle low rumble with a few pebble taps (felt more than heard on phone speakers). |

## sfx_equipment

| id | engine cue | files | duration (s) | loop | volume | source | description |
|---|---|---|---|---|---|---|---|
| `equip_merge` |  | `sfx/equip_merge_a.wav`<br>`sfx/equip_merge_b.wav`<br>`sfx/equip_merge_c.wav` | 1.20 | no | 0.7 | procedural + VCSL (CC0) | Equipment merge (forge): two crisp metallic hammer "clink-clink" taps, a rising shimmer swell and a bright magical "ching" as the merged piece appears. 3 variants (pitch and timing). |
| `equip_snap` |  | `sfx/equip_snap_a.wav`<br>`sfx/equip_snap_b.wav` | 0.15–0.16 | no | 0.38 | procedural + VCSL (CC0) | Equip: crisp tactile leather-and-buckle "snk-clk": a short leather slap, a tiny metal click and a soft wooden thump. 2 variants. |

## Licence

All assets: original work, (c) 2026 Frank Conti, self-generated with the scripts in `tools/`. Assets marked "VCSL" also contain CC0-1.0 samples from https://github.com/sgossner/VCSL at commit `c1ea7bcc3c7309650ab0da9d15c9cd1fbc4a4c7e`; per-file source URLs and SHA-256 are in manifest.json.

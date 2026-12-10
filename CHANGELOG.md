# Development history

## 2026-12-10

### Electronic Liberation Front sentinel dash

- Made heavy sentinel dashes launch Sisyphus backward and count as a hit. A dash can knock him off a ledge.
- Made ordinary contact with a heavy sentinel cost one heart and updated the prologue hint.

### Electronic Liberation Front soundtrack

- Added distinct background music for the title screen, The Blue Fire prologue, Athens Uprising, Piraeus Breakwater, and Tartarus Descent.
- Lowered the music during cinematics and pauses, and connected it to the existing sound toggle.
- Kept the soundtrack in the standalone HTML so it plays offline.

## 2026-12-08

### Current build on GitHub

- Added the standalone Sisyphus Electronic Liberation Front build to the repository and linked it from the README.

### Repository title and story

- Updated the README to use the Sisyphus Electronic Liberation Front title and tell the story of S.E.L.F., the stolen exoskeleton, and the three factions.

### Electronic Liberation Front slam lesson tuning

- Required players to jump from the lesson platform before using the midair slam.
- Widened the marked landing zone so a wider range of slam timings opens the gate.

### Electronic Liberation Front required maneuvers

- Grouped hoplites, turrets, and heavy sentinels in the ground patrol before the two maneuver lessons.
- Added a required jump-boost onto a marked platform and introduced the drone during the approach.
- Added a separate gate that opens only after an air slam from the platform onto the marked landing zone.

### Electronic Liberation Front prologue

- Added The Blue Fire, a playable S.E.L.F. infiltration of Aurelian Private Security with a story briefing and in-level lessons for movement, combat, and enemy attacks.
- Introduced Ataraxia Conglomerate, Aurelian Private Security, and the Academy of Forms as the factions behind the three main courses.
- Ended the prologue with the stolen exoskeleton's blue furnace ignition and a direct transition to Athens Uprising.

### Electronic Liberation Front opening cinematic

- Added an opening that starts in black, lights a blue spark, and pulls back twice to reveal the exoskeleton and title menu.
- Added an ignition whoosh, a skip control, and support for reduced motion. Browsers that require a gesture can play the whoosh through an intro button.

### Electronic Liberation Front death counter

- Renamed the player-facing reset count to deaths on the HUD, results, and records.

### Electronic Liberation Front time scoring curve

- Extended time scoring to two minutes across all three courses. Runs at or beyond two minutes receive zero time points.
- Set 60 seconds to 30 time points, 20 seconds to 60, and 18 seconds to 61. An exponential bonus makes the remaining points harder to earn.

### Electronic Liberation Front C and B grades

- Lowered C to 25 points and B to 43, so a slower clear can still earn B with enough salvage.

### Electronic Liberation Front grade balance

- Reweighted grades to 65 points for time, 23 for salvage, 7 for resets, and 5 for hits. Relaxed the course time targets.
- Made B achievable through speed alone. A requires salvage from combat, and S and SS also require cleaner runs.
- Added results-screen notes explaining the requirements for higher grades.

### Electronic Liberation Front run ratings

- Added D, C, B, A, S, and SS grades based on course time, salvage collected, resets, and hits taken.
- Showed the score and four-part breakdown on the results screen and added grades to saved run records.
- Kept earlier time records available. Runs saved before hit and salvage tracking display without a grade.

### Electronic Liberation Front chest furnace and salvage

- Added a blue flame furnace to the exoskeleton's chest. The flame dims with each lost heart.
- Made defeated robots shatter into collectible fragments that bounce and slide downhill.
- Added a salvage counter to the HUD and results. It counts the robot pieces collected this run and survives checkpoint retries.

### Electronic Liberation Front suit damage and drone lasers

- Added three blue flame hearts. Hoplites and turret shots cost one heart, with a brief recovery window. The heavy two-hit sentinel and drones remain lethal on contact.
- Made hits break off suit plates. On defeat, the suit crumbles into parts that bounce and roll downhill before the checkpoint respawn.
- Replaced drone projectiles with a lethal violet laser. A dashed aiming line warns the player, and terrain blocks the beam.
- Verified the damage rules and completed ground and sky runs across all three courses.

### Electronic Liberation Front ground and sky routes

- Redesigned all three courses with two routes. The lower hills offer shorter gaps and more ground combat, while the upper platforms reward tighter jumps with faster runs.
- Put hoplites, sentinels, and minotaurs on the slopes and scattered harpy drones and spike strips through the sky route.
- Tuned rocket boosts to recover sooner and carry more speed on the upper route. Kept downhill sliding and rocket rams on the slopes.
- Cleared both routes on all three courses in automated playtests with hazards active.

### Electronic Liberation Front uphill courses

- Rebuilt all three courses so successive hills gain elevation and the camera follows the climb.
- Raised the horizontal floating platforms to give players room to run beneath them and approach them with a jump and rocket boost.
- Completed all three courses in automated playtests with enemies and traps active.

### Electronic Liberation Front terrain tuning

- Steepened ground ramps and increased downhill acceleration so releasing movement causes a more noticeable slide.
- Leveled floating platforms so players can stop on them.
- Verified rocket boosts from slanted ground in the browser and completed all three courses in automated playtests with hazards active.

### MAJOR UPDATE: Electronic Liberation Front

- Made rocket boosts damage enemies on contact, turning a launch into a body slam.
- Added saved run times and results for speedrunning.
- Added two three-stage courses, a level-select screen, and separate leaderboards for each course.
- Added customizable key bindings.
- Fixed a bug where binding Brake to Caps Lock could prevent movement.



## 2026-12-01

### UI overhaul

- Stylistic changes & making POV wider

## 2026-11-24

### Lethal combat and traps

- Added fixed spikes and timed arc traps with an amber warning before activation.
- Made every enemy attack lethal and every sledgehammer hit kill its target. Preserved the ability to swat incoming projectiles.
- Replaced armor with a session death counter and added a cause of death to the retry screen.

### Unbroken slopes and rocket jumps

- Removed flat landings and opened the lower edge of the first terrace, so every terrace can send an idle player sliding into a fall.
- Replaced sustained midair thrust with a single forward and upward rocket launch from the ground. Updated the controls, rocket status, and launch effects.

### Terrain, momentum, and audio

- Reshaped the uphill terraces with steep ramps, flat landings, and gaps of different widths. Added Roman arcades and neon conduits between temples.
- Added acceleration, coasting, and downhill sliding. Horizontal momentum carries through jumps.
- Added a looping synth score and sound effects for movement, combat, and milestones, with a mute control for both.

### Project documentation

- Added a README with launch instructions, controls, gameplay, and a source overview.
- Added this changelog and recorded the workflow for documenting, committing, and pushing future game updates.

### Initial playable level

- Built eight uphill terraces and seven gaps in a cyberpunk Greco-Roman setting.
- Gave Sisyphus an exoskeleton, a rechargeable rocket booster, and a sledgehammer.
- Added melee guards, projectile turrets, and flying drones.
- Added a midpoint checkpoint, armor and boost indicators, a summit finish, and keyboard and touch controls.
- Pushed the initial game to GitHub in commit [`e94ca70`](https://github.com/AndyZhou3042/Sisyphus-Ascent/commit/e94ca706ac1a757af2570a90a820162751591dfe).

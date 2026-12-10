# Sisyphus Electronic Liberation Front

A 2D cyberpunk platformer about choosing what to fight for when the people in power insist your place in the world has already been decided.

## Story

In the grim future, corporations have turned the schools of classical philosophy into systems of rule. **Ataraxia Conglomerate** promises an Epicurean life free from fear and pain, then puts that peace behind a paywall. **Aurelian Private Security** twists Stoic self-discipline into obedience enforced by contract. The **Academy of Forms** uses Plato’s ideal state and Aristotle’s hierarchies to assign citizens a station for life.

You’re a member of the **Sisyphus Electronic Liberation Front**, or **S.E.L.F.** Its name honors the figure who keeps pushing the boulder uphill. The corporations call the climb futile. You climb because the choice is yours.

In **The Blue Fire**, S.E.L.F. sends you into Aurelian’s test range. Learn the controls on a training rig, get past the patrols, and steal the prototype exoskeleton from the furnace vault. When the blue fire catches in its chest, you have what you need to take the fight uphill.

| Mission | Target |
| --- | --- |
| **Athens Uprising** | Ataraxia’s headquarters rises over the Neon Agora, where even a quiet life comes at a price. |
| **Piraeus Breakwater** | Aurelian holds the harbor behind a blockade and controls who gets through. |
| **Tartarus Descent** | The Academy of Forms keeps its records deep in Tartarus. The climb through its vaults takes you to the source of its power. |

On the lower slopes, you fight through ground patrols. On the upper route, you risk tighter jumps and drone fire for a faster time. Every time you lose your footing, the hill reminds you how easily progress can slide away.

## Play the current build

Download [Sisyphus ver3 - Downhill.html](Sisyphus%20ver3%20-%20Downhill.html) from GitHub and open it in a browser. The game is self-contained and runs without an installation or build step. Choose **Play prologue** to start the story or **Select level** to jump into a course.

The title screen, prologue, and main courses each have their own soundtrack. Music can begin after your first click or key press. Use the **Sound** button to mute or unmute.

## Play the original prototype

Open `index.html` in a browser and select **Begin ascent**. The game runs locally with no installation or build step.

| Action | Keyboard |
| --- | --- |
| Move | A / D or Left / Right |
| Jump | Space |
| Rocket jump | Tap Shift while grounded |
| Swing the sledgehammer | J |
| Restart from the beginning | R |
| Pause or resume | Esc |
| Mute or unmute music and effects | M or the audio button |

Touch controls appear on devices with a touch pointer.

Build up speed before jumping. Every terrace slopes downhill behind you, so releasing the controls makes Sisyphus coast, then slide off the lower edge. Tap Shift on the ground for a single forward and upward rocket launch. Running before launching carries you farther. Use Space for a shorter jump. Music starts when you select **Begin ascent**.

A melee strike, turret shot, or drone collision kills Sisyphus instantly. A single sledgehammer swing destroys any enemy in reach and can knock out incoming shots. Jump over fixed spikes. Timed arc traps glow amber before turning lethal pink. Cross during the safe interval or jump over the entire field.

The HUD tracks deaths for the current page session. Select **Try again** or press Enter after dying to respawn at the foot of the ruins or at the midpoint checkpoint, once reached. Reach the summit gate to finish the level.

## Development

- `index.html` contains the game canvas, menus, HUD, and controls.
- `style.css` styles the interface and touch controls.
- `game.js` defines the level, physics, enemies, combat, and canvas rendering.
- `audio.js` synthesizes the music and sound effects using the Web Audio API.

Run `node --check game.js` and `node --check audio.js` for syntax checks if Node.js is installed. Open the game in a browser to verify gameplay changes.

See [CHANGELOG.md](CHANGELOG.md) for the development history.

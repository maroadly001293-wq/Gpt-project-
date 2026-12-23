# THE LAST FREQUENCY

**A complete, self-contained atmospheric exploration game.**

The station has been silent for eleven years. Tonight, something answered.

You play as Elias, returning to an abandoned coastal radio station during a storm. Restore its backup power, uncover the station's last records, tune a shortwave receiver, activate the rooftop beacon, and decide whether to leave the light on.

## Play

Open `index.html` in a modern browser, or enable GitHub Pages for this repository (Deploy from branch: `main`, folder: `/ (root)`).

No build step, server, framework, or external game engine is required.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | WASD / Arrow keys | Direction pad |
| Interact | E | INTERACT button |
| Pause / resume | Escape | Pause button |
| Field-note reminder | Tab | Notes panel |

## Story route

1. Find the backup generator in the west wing.
2. Read the station records and access the archive terminal.
3. Tune the receiver to **88.4 MHz**.
4. Reach the rooftop and activate the beacon.
5. Return to the front door.

There are five optional field notes. Finding all five unlocks the fuller ending.

## Project structure

- `index.html` — screens, HUD, dialogue, and controls.
- `styles.css` — responsive visual interface.
- `game.js` — world, movement, collision, interactions, puzzles, dialogue, and endings.

## Technical notes

- Canvas-based top-down world.
- Responsive layout with touch controls.
- No third-party runtime dependencies.
- No accounts, tracking, or network requests are used by the game.
- Progress is kept in the current play session; restarting begins a fresh story.

## Credits

Designed and developed as an original independent game project.

**THE LAST FREQUENCY**  
*The quiet is never empty.*

# SPACE ATTACK

A browser-based retro space shooter inspired by the Commodore 64 era.

## How to Play

Open `index.html` directly in any modern browser — no server or build step required.

| Key | Action |
|---|---|
| `Arrow Left / Right` | Move ship horizontally |
| `Arrow Up / Down` | Move ship vertically (lower half of screen) |
| `Space` | Fire |

## Game Rules

- You have **3 lives** (shown as hearts in the bottom-left)
- Each wave starts with enemies flying into a formation, hovering briefly, then breaking off to chase you
- Clear all enemies to advance to the next wave — you earn a wave-clear bonus
- Enemies get faster and more numerous each wave
- When only a few enemies remain they speed up — finish them quickly
- Your score and high score are shown at the top; high score persists for the session

## Scoring

| Event | Points |
|---|---|
| Shoot an enemy | 100 × wave number |
| Clear a wave | 500 × wave number |

## Technical Notes

- Single self-contained HTML file, no dependencies
- Rendered on an HTML5 Canvas (480 × 560 px) at 3× pixel scale for that chunky C64 look
- C64-inspired color palette: cyan, green, yellow, pink on near-black
- 60 fps game loop via `requestAnimationFrame`
- Pixel-art sprites drawn with `fillRect` — no image assets needed

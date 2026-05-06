# Game Plan — SPACE ATTACK

## Background

Built as a nostalgia project for a C64 kid who wanted a simple browser game with:
- A sprite to move around with cursor keys
- Enemies that chase the player
- Shooting mechanics

## Design Decisions

Captured via Q&A before implementation:

| Topic | Decision | Reason |
|---|---|---|
| Visual style | C64 Retro Space | Authentic feel — black bg, limited palette, chunky pixels |
| Shooting | Spacebar, fires upward | Simple and classic |
| Lives / progression | 3 lives, endless waves | Arcade feel with escalating challenge |
| Enemy behaviour | Formation entry, then chase | Gives strategic breathing room before the chase begins |

## Architecture

Single file: `index.html` with embedded CSS and JavaScript.

No build tools, no dependencies, no assets. Opens directly in a browser.

```
index.html
├── <style>        canvas centering, pixel-rendering hints
└── <script>
    ├── Constants   canvas size (480×560), pixel scale (S=3), C64 palette
    ├── Sprites     7×7 pixel maps for player, enemy-A, enemy-B (drawn with fillRect)
    ├── Stars       scrolling starfield (110 particles)
    ├── Input       keydown/keyup → keys{} map
    ├── startGame() reset all state, call spawnWave()
    ├── spawnWave() create enemy grid, set waveBanner
    ├── explode()   spawn particle burst on hit
    ├── update()    game logic, called every frame
    │   ├── stars + particles tick
    │   ├── player movement (arrow keys, capped to lower screen)
    │   ├── bullet firing (Space, 10-frame cooldown)
    │   ├── enemy AI  enter → formation → chase
    │   ├── bullet×enemy collision → score + explode
    │   ├── enemy×player collision → lose life / game over
    │   └── wave-clear check
    ├── render()    draw everything to canvas
    │   ├── background + starfield
    │   ├── particles (alpha-faded)
    │   ├── enemies, bullets, player sprite
    │   ├── HUD (score, hi-score, lives, wave)
    │   ├── wave banner (fade in/out)
    │   └── game-over overlay
    └── renderTitle()  animated title screen with demo enemies
```

## Enemy AI Phases

```
[enter]  — fly from off-screen top to formation position
   ↓
[formation] — hover in place with sinusoidal wobble, countdown timer
   ↓
[chase]  — head directly toward player; speed scales with wave
              and increases when fewer enemies remain
```

## Difficulty Scaling

| Parameter | Formula |
|---|---|
| Enemy count | cols = min(4 + wave, 9) × rows = min(1 + wave÷2, 5) |
| Base speed | 0.5 + wave × 0.18 |
| Entry speed | base + 1.2 |
| Chase urgency | ×(1 + max(0, 20 − remaining) × 0.04) |
| Wave-clear bonus | 500 × wave |

## Change Log

| Date | Change |
|---|---|
| 2026-05-06 | Initial implementation |
| 2026-05-06 | Slowed enemy entry and base speed on early waves (baseSpd 0.9→0.5, entry bonus 2.5→1.2) |
| 2026-05-07 | Added retro sound effects via Web Audio API — shoot, explosion, player hit, wave-clear arpeggio, game-over dirge. All synthesised (square waves + noise), no audio files. |

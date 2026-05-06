# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Game

Open `index.html` directly in any modern browser — no build step, no server, no dependencies.

## Architecture

Single self-contained file: `index.html` with embedded CSS and JavaScript. No external assets.

**Canvas:** 480×560 px, rendered at pixel scale `S=3` (each logical pixel = 3×3 canvas pixels) for a chunky C64 look. `image-rendering: pixelated` keeps it crisp.

**Game loop:** `requestAnimationFrame` drives a single `loop()` that calls `update()` then `render()` every frame at 60 fps.

**State machine:** `state` is one of `'title'`, `'playing'`, or `'gameover'`. State transitions happen in `update()` and key handlers.

**Sprites:** 7×7 pixel maps (arrays of 0/1) drawn with `fillRect` via `drawSprite()`. Three sprites: `SPR_PLAYER`, `SPR_ENEMY_A` (round alien), `SPR_ENEMY_B` (crab alien).

**Enemy AI phases:** `enter` (fly to formation position) → `formation` (sinusoidal wobble, countdown timer) → `chase` (head directly at player). Speed scales with wave number and increases as enemy count drops below 20.

**Audio:** All sounds synthesised via Web Audio API — square wave oscillators for tones, white noise through a bandpass filter for explosions. `AudioContext` is lazy-initialised on first sound (`ac()`) to comply with browser autoplay policy. No audio files.

**Difficulty scaling per wave:**
- Enemy grid: `cols = min(4+wave, 9)`, `rows = min(1+floor(wave/2), 5)`
- Base speed: `0.5 + wave × 0.18`; entry speed: base + 1.2
- Chase urgency multiplier: `1 + max(0, 20−remaining) × 0.04`
- Wave-clear bonus: `500 × wave`; kill score: `100 × wave`

**Key globals:** `state`, `score`, `hiScore`, `wave`, `player`, `bullets`, `enemies`, `particles`, `waveBanner`, `shootTimer`, `stars`.

## PLAN.md

`PLAN.md` tracks design decisions and a running change log. Add an entry there whenever a meaningful change is made to gameplay, mechanics, or architecture.

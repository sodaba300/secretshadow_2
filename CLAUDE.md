# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Secret Shadow** is a Phaser 4-based HTML5 educational game for speech recognition-based English word learning. Players hear/see visual clues, speak the target word, and a correct answer triggers a multi-stage celebration animation sequence (silhouette reveal → fireworks → coins → success screen).

## Commands

```bash
npm run dev      # Dev server at http://localhost:5173
npm run build    # Build to docs/ (for GitHub Pages)
npm run preview  # Preview build at http://localhost:4173
```

No lint or test commands are configured.

## Architecture

### Entry Points

- `index.html` — loads `src/main.js` as ES module into `#app`
- `src/main.js` — calls `initScaling()` then `initGame()` which creates the Phaser game
- `src/pages/game.js` — single `MainScene` class (~3400 lines); all game logic lives here
- `src/utils/scaling.js` — responsive scaling via CSS transform on `#game-container` (1280×800 → viewport)

### Data & Assets

- `public/data/word.json` — question dataset (words, image paths, hint audio/text)
- `public/asset/` — sprites (`.webp`), audio (`.mp3`), sprite atlases (`coin.json/.png`, `micActive.json/.webp`)
- Build output goes to `docs/` (not `dist/`), configured in `vite.config.js`

### Game Flow

1. Preload assets → `create()` sets up UI, score display, hint panels
2. Load a word from `word.json` and display cloud-obscured images
3. Web Speech API records the player's spoken answer
4. Correct answer: cloud dissolve → silhouette→color reveal → fireworks → coin rain → success screen
5. Advance to next word or retry

### Key Design Decisions

- **Monolithic scene**: All state, animations, audio, and UI are managed inside `MainScene`. Do not split this into multiple Phaser scenes without careful state migration.
- **250+ constants at the top of `game.js`**: All timings (ms), positions (x/y), depth layers, colors, physics params, and asset paths are defined as named constants. Always update constants rather than hardcoding values inline.
- **Scaling is DOM-level**: `scaling.js` applies a CSS `transform: scale(...)` to the game container — Phaser's own scale manager is not used for responsive behavior. This affects how coordinates map to screen pixels.
- **Vite chunk size**: The Phaser 4 bundle exceeds 1500 KB; `vite.config.js` raises the warning threshold. This is expected.

### Tech Stack

| Layer | Technology |
|---|---|
| Build | Vite 8.0.12 |
| Game engine | Phaser 4.1.0 |
| Language | JavaScript (ES6 modules) |
| Voice input | Web Speech API (browser native) |
| Physics | Phaser Arcade Physics |
| Fonts | Orbitron via `@fontsource/orbitron` |
| Deploy | GitHub Pages (`docs/` directory) |

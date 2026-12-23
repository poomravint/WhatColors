# Whatcolors

A responsive, offline-first web edition of the color-guessing party board game inspired by *Hues and Cues*, built as a standalone app for PC, tablet, and mobile devices with no backend or real-time networking required.

**Repository & Demo:** https://github.com/poomravint/WhatColors

## Features

- **Pass-and-Play Ready:** Play around a single screen on mobile, tablet, or desktop using touch and pointer controls with safe-area support.
- **480-Swatch Color Board:** Interactive color grid with tap-to-place and drag-to-adjust support for inspecting shades before locking in guesses.
- **Cue Giver Privacy Gate:** Secret target reveal and 4-swatch cue card inspiration so other players do not accidentally spot the target cell.
- **Two-Stage Cue Loop:** Supports 1-word and 2-word clue rounds, dual player markers, automatic scoring zones, round logs, and optional Web Audio API sound effects.
- **Local Persistence:** Automatically saves players, scores, round history, and current turn state in `localStorage`.

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/poomravint/WhatColors.git](https://github.com/poomravint/WhatColors.git)
   cd WhatColors

# Royal Chess Arena

Premium browser-based 3D chess: single-player vs Stockfish, local two-player, and online private rooms.
Free tools only. See `docs/PROGRESS.md` for status.

## Requirements
- Node.js 20 or newer (https://nodejs.org, LTS version)
- Git

## Setup
```bash
npm install
npm test
```
Expected: all tests pass. If anything fails, see `docs/PROGRESS.md` ("Broken / needs verification").

## Layout
- `packages/core`: pure TypeScript chess logic shared by browser and server (rules, clock, events). No UI code.
- `apps/web`: the 3D game (added in Phase 2).
- `apps/server`: online rooms (added in Phase 8).
- `docs/`: progress log, decisions, asset licences.

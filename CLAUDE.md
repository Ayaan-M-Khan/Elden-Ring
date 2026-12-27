# Elden Ring Turn-Based Game and Ashveil

Two separate games: a Python terminal RPG in the root, and Ashveil, a React browser RPG in `web/`. They share no code.

## Commands

Run from the root unless noted. These worked when this file was written, except where it says "not run" or "fails".

| What | Command | Notes |
|---|---|---|
| Terminal game | `python main.py` | Standard library only. Reached its first question; not played through |
| Web: install | `cd web && npm ci` |  |
| Web: run | `npm run dev` | In `web/` |
| Web: build | `npm run build` | In `web/` |

## Where things are

| Path | What it is |
|---|---|
| `main.py` | Player, combat, saving and the story loop |
| `storyline.py` | Enemies, areas, story text and shop |
| `EROldSave.py` | An old version, not used |
| `web/src/game/engine.js` | Ashveil's combat and progress rules |
| `web/src/data/` | Ashveil's classes, enemies, areas and shop. Change balance here |
| `web/src/components/` | One file per screen |

## Rules

- Ashveil is set in an original world. Don't bring Elden Ring names or art into `web/`.
- There are no automated tests. After a change, run it and try the part you changed.
- `VERSION` belongs to the terminal game and `web/package.json` to Ashveil.

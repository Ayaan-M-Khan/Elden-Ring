# Elden Ring Turn-Based Game

A turn-based RPG in two versions.

## Python terminal game

Run it with Python 3:

```sh
python main.py
```

You create a character from 8 classes, then fight minions and bosses area by area. You earn runes, shop for gear, and choose one of two endings. Progress saves to `save.txt` after every shop visit.

- `main.py`: the player, combat, saving and the main story loop.
- `storyline.py`: enemies, areas, story text and the shop.
- `EROldSave.py`: an older copy of the game.

## Ashveil: the browser version (`web/`)

A React + Vite version with the same systems and an animated UI, set in an original world. See [web/README.md](web/README.md).

```sh
cd web
npm install
npm run dev
```

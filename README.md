# Elden Ring Turn-Based Game

A turn-based RPG in two versions. Choose a class, fight bosses one encounter at a time, and use what you earn to prepare for the next area.

[Source release v0.1.0](https://github.com/Ayaan-M-Khan/Elden-Ring/releases/tag/v0.1.0) · [Terminal version](VERSION) · [Ashveil package](web/package.json)

| Edition | Where it runs | Start here |
| --- | --- | --- |
| Elden Ring Turn-Based Game | Python terminal | `python main.py` |
| Ashveil | Browser | [Web setup and game guide](web/README.md) |

## Python terminal game

From the repository root, run it with Python 3. The terminal game uses the Python standard library.

```sh
python main.py
```

Create a character from eight classes, earn runes, shop for gear, and choose one of two endings. The game creates a local `save.txt` at the first checkpoint. Load it when you restart to continue your run.

- [`main.py`](main.py) contains the player, combat, saving, and the main story loop.
- [`storyline.py`](storyline.py) contains enemies, areas, story text, and the shop.

## Ashveil browser game

Ashveil uses React and Vite and takes the combat and progression systems into an original world. Use Node.js 18 or later.

```sh
cd web
npm ci
npm run dev
```

Open the local URL Vite prints. For controls and production build instructions, see the [Ashveil guide](web/README.md).

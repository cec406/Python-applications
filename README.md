# Python Applications

Small Python utilities and games, ranging from command-line scripts to Tkinter and Pygame interfaces. Start with the **Note Taker** for desktop UI and file persistence, **Crusader Fantasy** for JSON save/load and branching state, or **Harambe Escape** for a Pygame loop and collision handling.

**[Python in the live portfolio](https://grizzlyse.com/projects/#python) · [Games catalog](https://grizzlyse.com/projects/#games) · [Python/SQLite shop reference](https://github.com/cec406/Projects/tree/main/shop-operations)**

## Applications

| Project | What to explore | Entry points |
| --- | --- | --- |
| [Chore Generator](Python%20Apps/chore%20generator/) | Randomly assigns chores to names entered at the console. | [Standard library version](Python%20Apps/chore%20generator/choresNoFig.py); [pyfiglet version](Python%20Apps/chore%20generator/chores.py) |
| [Note Taker](Python%20Apps/Note%20taker/) | Console and Tkinter journaling tools that save plain-text files beside the scripts. | [Console](Python%20Apps/Note%20taker/note_taker.py) (colorama); [GUI](Python%20Apps/Note%20taker/note_taker_gui.py) (Tkinter) |

## Games

| Project | What to explore | Entry points |
| --- | --- | --- |
| [Crusader Fantasy](Python%20Games/Crusader_Fantasy/) | A text adventure with narrative choices, combat, character stats, and JSON save/load routines. | [game.py](Python%20Games/Crusader_Fantasy/game.py) |
| [Hogwarts Adventure](Python%20Games/hogwarts_adventure/) | A text adventure with choices, spells, skills, and combat. | [main.py](Python%20Games/hogwarts_adventure/main.py), [story.py](Python%20Games/hogwarts_adventure/story.py) (colorama) |
| [Harambe Escape](Python%20Games/harambe/) | A Pygame arcade game with collision detection and pixel art drawn in code. | [harambe.py](Python%20Games/harambe/harambe.py) (Pygame) |
| [Titanic Games](Python%20Games/titanicgame/) | Two Pygame iceberg-dodging games: one uses up/down controls and the other uses a spacebar flap. | [titanic.py](Python%20Games/titanicgame/titanic.py); [flappyTitanic.py](Python%20Games/titanicgame/flappyTitanic.py) (Pygame) |

## Getting started

For a standard-library example, run the following from the repository root:

```sh
python "Python Apps/chore generator/choresNoFig.py"
```

For the GUI note taker, use a desktop Python installation with Tkinter available (`python -m tkinter` opens a test window). Python games that use Pygame need that dependency in their environment. From the repository root:

```sh
python "Python Apps/Note taker/note_taker_gui.py"
python "Python Games/Crusader_Fantasy/game.py"
```

Run Pygame samples from their own directories so relative image paths resolve:

```sh
cd "Python Games/titanicgame"
python -m pip install pygame
python titanic.py
```

For a larger Python case study with automated tests, see the [GrizzWorks migration rehearsal](https://github.com/cec406/Projects/tree/main/grizzworks-migration) and [edge readiness kit](https://github.com/cec406/Projects/tree/main/edge-readiness).

## More work

[Engineering portfolio](https://github.com/cec406/Projects) · [Live website and training apps](https://github.com/cec406/grizzlyse) · [Shop applications](https://github.com/cec406/applications) · [Cybersecurity utilities](https://github.com/cec406/Cyber) · [GitHub profile](https://github.com/cec406)

Recruiting inquiries: [cclark@grizzlyse.com](mailto:cclark@grizzlyse.com).

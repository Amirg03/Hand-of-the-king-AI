# Hand of the King AI

A Python adversarial search project for a two-player board game. Play in a Pygame window, play against an agent, or watch two agents compete on the same starting board.

![Win screen artwork included with the project](assets/backgrounds/win_screen.jpg)

## Run a match

From the repository root, with Python 3 installed:

```bash
python -m pip install -r requirements.txt
python main.py --player1 KillerAgent --player2 random_agent --load screenshot
```

The example loads [a saved board](boards/screenshot.json) so you can compare agents from the same position. The random opponent can still choose different moves. Use `python main.py` for two human players or swap either player for `human`. To save a starting board, use `--save my_board` and load it later with `--load my_board`. Use module names without the `.py` extension.

## What the agents decide

The game places character cards on a 6 × 6 board. Players move Varys, collect characters and compete for house banners. The board, the players' cards and the available moves determine what the agent can gain immediately and what it might leave for its opponent.

| Agent | Role |
| --- | --- |
| [`KillerAgent`](KillerAgent.py) | Minimax with alpha–beta pruning and a heuristic evaluation of the game state |
| [`DooghAI_agent`](DooghAI_agent.py) and [`DooghAI_agent1`](DooghAI_agent1.py) | Two experimental minimax implementations with separate evaluation code |
| [`random_agent`](random_agent.py) | Baseline that chooses a legal move at random |

The search simulates candidate moves and the opponent's responses. At the depth limit, it evaluates the resulting positions. Alpha–beta pruning skips branches that cannot affect the search decision under the current bounds.

## Source map

- [`main.py`](main.py): match loop, legal moves, scoring, and saved boards.
- [`utils/classes.py`](utils/classes.py): cards and players.
- [`utils/pygraphics.py`](utils/pygraphics.py): Pygame board rendering and human input.

To add an agent, expose `get_move(cards, player1, player2)` from a Python module at the repository root. Return the board position of a legal target for Varys and pass the module name to `--player1` or `--player2`.

## Credits

Thanks to [AmirHossein Yaghtin](https://github.com/AmirHosseinYaghtin) for the [fork README and its visual introduction](https://github.com/AmirHosseinYaghtin/hand-of-the-king-AI#readme), which informed this guide. Game of Thrones: Hand of the King is the game this project studies. The artwork above is the win screen already included in this repository.

# Hand of the King AI

**Move Varys, win house banners, and see how far an AI can plan ahead.** This Python and Pygame project models the core rules of the *Game of Thrones: Hand of the King* board game as a two-player search problem. Play locally, challenge an AI, or compare agents on the same starting board.

![Hand of the King project screenshot showing the 6 by 6 board, Varys in the bottom-left corner, and six companion cards on the right](https://github.com/user-attachments/assets/b08ecac6-25f7-4c81-821c-c2842ecf5f32)

*The project preview shows the character grid on the left and the companion card concept on the right. The version in this repository runs the core board and banner rules.*

## Run a match

From the repository root, with Python 3 installed:

```bash
python -m pip install -r requirements.txt
python main.py --player1 KillerAgent --player2 random_agent --load screenshot
```

The example loads [a saved board](boards/screenshot.json) so you can compare agents from the same position. The random opponent can still choose different moves. Use `python main.py` for two human players or swap either player for `human`. To save a starting board, use `--save my_board` and load it later with `--load my_board`. Use module names without the `.py` extension.

## How a turn works

1. **Choose a target.** Move Varys to a character in his current row or column.
2. **Collect cards.** Take the target and any characters from the same house that Varys passes along the way.
3. **Update banners.** A house banner follows the player with more collected cards from that house. The last capture breaks a tie within that house. The player who finishes with more banners wins, with a tie resolved by the highest-ranked banner held.

Each move also changes where the opponent can move next. An immediate gain can open a stronger reply, which is the trade-off the search agents evaluate.

## How the AI chooses a move

| Agent | Role |
| --- | --- |
| [`KillerAgent`](KillerAgent.py) | Minimax with alpha–beta pruning and a heuristic evaluation of the game state |
| [`DooghAI_agent`](DooghAI_agent.py) and [`DooghAI_agent1`](DooghAI_agent1.py) | Two experimental minimax implementations with separate evaluation code |
| [`random_agent`](random_agent.py) | Baseline that chooses a legal move at random |

The search starts with the board and the two players' states. It simulates candidate moves and opponent replies, then scores the resulting positions at the depth limit. Alpha–beta pruning skips branches that cannot change the decision. The selected move is returned as a board index from `0` to `35`.

## Companion cards in the project design

We also planned a second stage in which companion cards could change a turn. For example, **Melisandre** could grant an extra turn and **Ramsay Snow** could swap character positions. These actions are illustrated in the project preview. The current match runner and agent interface cover the core game, with a board position as the move.

## Source map

- [`main.py`](main.py): match loop, legal moves, scoring, and saved boards.
- [`utils/classes.py`](utils/classes.py): cards and players.
- [`utils/pygraphics.py`](utils/pygraphics.py): Pygame board rendering and human input.

To add an agent, expose `get_move(cards, player1, player2)` from a Python module at the repository root. Return the board position of a legal target for Varys and pass the module name to `--player1` or `--player2`.

## Project background

Amir Ghaemi and AmirHossein Yaghtin developed the project concept and planned the documentation together. Our goal was to make it easy to run a match, compare agents on the same board, and understand how each agent chooses a move.


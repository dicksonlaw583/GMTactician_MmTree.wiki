# Customizing Tree Evaluation

This library ships with a generic Minimax Tree. To tie it to your game, you must inherit from `MmTree` and make adjustments to it as is applicable.

```
function YourGameMmTree(_state, _maxDepth) : MmTree(_state, _maxDepth) constructor {
    ...
}
```

## Setting the Heuristic

In most cases, you will not be able to evaluate all the way to the end of the game tree, and must stop mid-way. When this happens, you need to specify a static heuristic function `heuristic()` to return a numeric score for the mid-way internal state (`state`), so that the Minimax tree can work with it.

A heuristic function should be relatively fast to evaluate, and return a high value when the game state favours a maximizing player and a low value when the game state favours a minimizing player. You may assume that the internal state is not a finished game state (which would trigger `interpret(playoutResult)` instead of `heuristic()`, see below).

## Setting Interpretation of `PlayoutResult`

The `interpret(playoutResult)` method should return a numeric reward based on the given playout result. Like the heuristic, it should be high when a maximizing player wins, low when a minimizing player wins, and in the middle in case of a tie or indeterminate game. You may assume that the internal state is in a finished game state when this method is called.

## Customizing Steps of the Minimax Cycle

**Note: The built-in defaults should suffice for most simple games. These customizations are optional, but important if you wish to adapt to a wider range of skill levels or implement distinct AI play styles.**

In addition to `heuristic()` and `interpret(playoutResult)`, the evaluation cycle is controlled by these `static methods`, each of which can be either left alone, overridden by a custom implementation, or set to a [prefab](Class-Listings#User-Configurable-Actions-and-Prefabs).

| Method | Return Type | Description |
| --- | --- | --- |
| `expand()` | `Array<Move>` | Return an array of moves to explore from the current internal state (`state`). Default behaviour: Expand all moves returned by `state.getMoves()` in order. |
| `polarity(player)` | Truthy, falsy or `undefined` | Return whether `player` is maximizing (truthy), minimizing (falsy) or randomizing (`undefined`). Default behaviour: Return `player` as-is. |
| `presample()` | `Array<Array<Move,real>>` | Return an array of move-probability array tuples from the current state (`state`). Default behaviour: Run `state.getRandom()` as many times as `settings.presampleN` (defaults to `MM_DEFAULT_PRESAMPLE_N`) and tally them, then normalize the weights according to each outcome's proportion of the tallies. |

**Prefab example:** Override `expand()` with the `expandFrac()` prefab.
```
function WeakenedPlayMmTree(_state, _maxDepth) : MmTree(_state, _maxDepth) constructor {
    static expand = expandFrac;
    settings.expandFrac = 0.5;
}
```

## Example

Using the Tic-Tac-Toe example, a heuristic supporting a one-turn lookahead and a compatible playout interpreter would look like this:
```
function TicTacToeMmTree(_state, _maxDepth) : MmTree(_state, _maxDepth) constructor {
    static heuristic = function() {
        var board = state.board;
        var player = board[9];
        // Rows
        for (var i = 0; i <= 6; i += 3) {
            if (board[i] == -1 && board[i+1] == board[i+2] && board[i+1] == player) return player;
            if (board[i] == player) {
                if (board[i+1] == -1 && board[i] == board[i+2]) return player;
                if (board[i+2] == -1 && board[i] == board[i+1]) return player;
            }
        }
        // Columns
        for (var i = 0; i <= 2; ++i) {
            if (board[i] == -1 && board[i+3] == board[i+6] && board[i+3] == player) return player;
            if (board[i] == player) {
                if (board[i+3] == -1 && board[i] == board[i+6]) return player;
                if (board[i+6] == -1 && board[i] == board[i+3]) return player;
            }
        }
        // Diagonals (middle hole)
        if (board[4] == -1) {
            if (board[0] == player && board[0] == board[8]) return player;
            if (board[2] == player && board[2] == board[6]) return player;
        }
        // Diagonals (corner hole)
        if (board[4] == player) {
            if (board[0] == -1 && board[8] == player) return player;
            if (board[2] == -1 && board[6] == player) return player;
            if (board[6] == -1 && board[2] == player) return player;
            if (board[8] == -1 && board[0] == player) return player;
        }
        // Heuristic tie
        return 0.5;
    };

    static interpret = function(_pr) {
        return _pr[0];
    };
}
```

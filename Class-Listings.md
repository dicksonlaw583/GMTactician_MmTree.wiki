# Class Listings

## `MmTree(state, maxDepth)`

### Basic Properties
| Field | Type | Description |
| --- | --- | --- |
| `maxDepth` | `real` | The maximum depth of the tree. |
| `root` | `Struct.MmNode` | The current root node. |
| `rootMemo` | `Memo` | A checkpoint for the internal state's original layout. |
| `state` | `State` | The internal game state of the tree. |

### Evaluation State
| Field | Type | Description |
| --- | --- | --- |
| `alpha` | `real` | The alpha value of the current node (for alpha-beta pruning) |
| `availableMoves` | `Array<Move>` | Array of moves available from the current state. |
| `beta` | `real` | The beta value of the current node (for alpha-beta pruning) |
| `currentChildNum` | `real` | The index number in `availableMoves` that the current node is evaluating. |
| `currentDepth` | `real` | The current traversal depth. |
| `currentNode` | `Struct.MmNode` | The current node being considered. |
| `isFinal` | `bool` | Whether the internal game state is in a final state. |
| `progressTotal` | `real` | The fraction (0-1) of the current node's children that has been evaluated. |
| `progressWeight` | `real` | The current node's share of the parent node's evaluation progress. |
| `ready` | `bool` | Whether this tree is completely expanded. |
| `stack` | `Array<Struct.MmStackFrame>` | The tree traversal stack. |
| `stackdir` | `bool` | Whether the current traversal is heading downwards (true) or upwards (false). |
| `stackPointer` | `real` | Position of the top of the traversal stack. |

## Evaluation

- `evaluate()`: Evaluate this Minimax Tree up to the preset maximum depth.
- `evaluateInBackground([callback])`: Evaluate this Minimax tree in the background. Return the instance ID of the daemon.
- `evaluateStart()`: Reset the Minimax Tree's evaluation state.
- `evaluateTick()`: Evaluate one tick of the expansion process, and return whether the process is done.
- `getProgress()`: Return the evaluation progress of this tree, from 0 to 1.

## Picking Moves

- `getBestMove()`: Return the move that the Minimax tree thinks is the best (highest score if max is to play, lowest score if min is to play).
- `getBestMoveSequence([n])`: Return an array of up to `n` moves that the Minimax tree believes is optimal for all players. Default: Go as far as the tree has evaluated.
- `getRankedMoves([n])`: Return an array of up to `n` candidate next moves, ranked top-to-bottom by how good the Minimax tree thinks it is. Default: Return all evaluated candidate next moves.
- `getRankedMovesVerbose([n])`: Return a 2D array of up to `n` candidate next moves and associated properties; each row is `[move, score]`. Default: Return information on all evaluated candidate next moves.

## User-Configurable Actions and Prefabs

- `expand()`: Return an array of moves to expand from the current internal state.
    - `expandFrac()`: Expand only `settings.expandFrac` of all moves returned by `state.getMoves()`. `settings.expandFrac` must be greater than 0 (no move expanded) and less than or equal to 1 (all moves expanded). Lower values help accelerate the evaluation, but increase the risk of missing a good move (which may be useful if you want a weaker AI on purpose).
- `heuristic()`: Return a heuristic score of the current internal state. **Should be overridden by developer.**
- `interpret(playoutResult)`: Interpret the given playout result and return a score.
- `polarity(player)`: Return a falsy value if the player is minimizing, a truthy value if the player is maximizing, `undefined` if the player is randomizing.
- `presample()`: Run `state.getRandom()` `settings.presampleN` times, then return an array of move-probability array tuples.

## `MmNode(move, polarity, weight)`

| Field | Type | Description |
| --- | --- | --- |
| `children` | `Array<Struct.MmNode>` | Array of children nodes. |
| `move` | `Move` | The move that this node represents. |
| `polarity` | Truthy, falsy or `undefined` | Whether this is a minimizing node (falsy), maximizing node (truthy) or random node (`undefined`). |
| `value` | `real` | Score value of the node. |
| `weight` | `real` or `undefined` | Represents the probability of landing on this node from the parent in randomizer-controlled nodes. Always `undefined` in player-controlled nodes. |

## `MmStackFrame()`

| Field | Type | Description |
| --- | --- | --- |
| `alpha` | `real` | The alpha value of the current node (for alpha-beta pruning) |
| `beta` | `real` | The beta value of the current node (for alpha-beta pruning) |
| `currentChildNum` | `real` | The index number in `availableMoves` that the current node is evaluating. |
| `currentDepth` | `real` | The current traversal depth. |
| `memo` | `Memo` | State checkpoint to revert to for this node. |
| `moves` | `Array<Move>` | Array of moves available from the current state. |
| `node` | `Struct.MmNode` | The current node being evaluated. |
| `progressTotal` | `real` | The fraction (0-1) of the current node's children that has been evaluated. |
| `progressWeight` | `real` | The current node's share of the parent node's evaluation progress. |

## `__obj_gmtactician_mm_daemon__` (Object)

| Field | Type | Description |
| --- | --- | --- |
| `bestMove` | `Move` or `undefined` | The move that this daemon thinks is the best, if available. |
| `callback` | `function` or `undefined` | A method taking a single `Move` that should be run when evaluation is complete. If defined, self-destruct on completion unless it returns true. |
| `congestionFactor` | `real` | If `fps_real` (native) or `fps` (HTML5) falls below this times `room_speed`, the Minimax Daemon will enter congestion control. |
| `congestionCut` | `real` | The fraction of the current ticks per step rate to cut while in congestion control. Should be strictly between 0 and 1. |
| `progress` | `real` | Evaluation progress in 0-1 range (0=just started, 1=done). |
| `ready` | `bool` | Whether this daemon is done evaluating the tree. |
| `slowStartIncrement` | `real` | The increase in the current ticks per step rate while out of congestion control. |
| `tree` | `Struct.MmTree` | The tree being evaluated. |

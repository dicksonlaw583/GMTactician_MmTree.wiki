# Running Your Tree

Once your tree is set up, you must evaluate it to completion up to your specified depth. After that, you can ask it to return a move or move sequence that it believes is the best.

## Synchronous Mode

Synchronous mode blocks the game while it runs the assigned number of playouts using evaluate.

```
var tree = new YourGameMmTree(state, 5);
tree.evaluate();
show_message("The best moves is: " + string(tree.getBestMove()));
```

This mode is best suited for when you're studying the game programmatically.

## Asynchronous Mode

Asynchronous mode uses idle time between steps to incrementally calculate the tree using `evaluateInBackground`. This method creates and returns the instance ID of the Minimax Daemon, which you can optionally use to track evaluation progress and retrieve the move when it is done.

```
tree = new YourGameMmTree(state, 5);
daemon = tree.evaluateInBackground();
```
```
if (instance_exists(daemon)) {
    draw_healthbar(x, y, x+100, y+16, daemon.progress*100, c_black, c_red, c_green, 0, true, true);
    if (daemon.ready) {
        draw_text(x, y+32, "The best move is: " + string(daemon.bestMove));
    }
}
```

You can also optionally specify a callback method that should run when the Minimax Daemon is done.

```
tree = new YourGameMmTree(state, 5);
tree.evaluateInBackground(function(move) {
    /* Use the calculated move here */
});
```

This mode is best suited for user-facing applications.

## Retrieving the Calculated Move

After evaluation is done, you can use any of these functions to get the Minimax tree's opinion on what move is best.

- `getBestMove()`: Return the move that the Minimax tree thinks is the best (highest score if max is to play, lowest score if min is to play).
- `getBestMoveSequence([n])`: Return an array of up to `n` moves that the Minimax tree believes is optimal for all players. Default: Go as far as the tree has evaluated.
- `getRankedMoves([n])`: Return an array of up to `n` candidate next moves, ranked top-to-bottom by how good the Minimax tree thinks it is. Default: Return all evaluated candidate next moves.
- `getRankedMovesVerbose([n])`: Return a 2D array of up to `n` candidate next moves and associated properties; each row is `[move, score]`. Default: Return information on all evaluated candidate next moves.

Asynchronous mode also allows you to use a callback to automatically get the result of `getBestMove()`.

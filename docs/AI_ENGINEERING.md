# Tic Tac Toe Arena v3.2 — AI Engineering

This document describes the AI in `src/ai/engine.js`, how it uses the shared board rules, how the game state calls it, and what the existing tests establish.

## Decision model

The engine plays as `O` against `X`. It searches the remaining Tic Tac Toe positions with minimax: `O` chooses moves to maximize the score, while simulated `X` moves minimize it. At each turn it evaluates every legal continuation until the game ends, subject to alpha-beta cutoffs.

Terminal positions are scored from `O`’s point of view:

| Outcome | Score |
|---|---:|
| `O` wins | `10 - depth` |
| `X` wins | `depth - 10` |
| Draw | `0` |

Depth starts at 1 after a candidate root move. The depth adjustment makes the engine prefer a faster win and, if it cannot avoid losing, delay the loss. Any win scores above a draw, and a draw scores above a loss.

`winnerOf` checks the eight `WIN_PATTERNS` imported from `rules.js`. Full-board detection uses `isBoardFull` from the same module. `bestMoves` gets legal positions from `emptyCells`. The search does not call the broader `resolveBoard` function; the game state uses that function to resolve actual played moves.

## Alpha-beta pruning

The search keeps two bounds:

- **Alpha** is the best score the maximizing player (`O`) can already guarantee along the current search path. It starts at negative infinity and can only rise.
- **Beta** is the best (lowest) score the minimizing player (`X`) can already guarantee. It starts at positive infinity and can only fall.

When `alpha >= beta`, the remaining siblings cannot change the decision higher in the tree, so the loop stops exploring them. The root evaluates each legal move with fresh infinite bounds. This skips unnecessary positions while preserving the minimax result.

The maximizing branch in the source is:

```js
for (const i of moves) {
    board[i] = AI;
    const score = minimax(board, depth + 1, alpha, beta, false);
    board[i] = "";
    if (score > best) best = score;
    if (best > alpha) alpha = best;
    if (alpha >= beta) break;
}
```

The minimizing branch mirrors this: it tries `HUMAN` moves, retains the smallest score, lowers `beta`, and also stops when `alpha >= beta`. The recursive search mutates a working board one cell at a time and clears that cell after the recursive call. `bestMoves` starts with `board.slice()`, so the caller’s board is not modified by the search.

## Move ordering

Recursive search visits the center, then corners, then edges, in this exact order:

```js
const MOVE_ORDER = [4, 0, 2, 8, 6, 1, 3, 5, 7];
```

`orderedMoves` filters that list to empty cells. Searching promising moves earlier can make alpha-beta cutoffs happen sooner. At the root, `bestMoves` iterates `emptyCells(board)` in ascending cell order; the center/corner/edge ordering applies inside recursive minimax calls.

## Difficulty levels

Each difficulty is a separate `chooseMove` policy in `DIFFICULTIES`. Random choices use the engine’s injectable RNG, which defaults to `Math.random`.

| Level | Actual policy in `engine.js` |
|---|---|
| **Easy** | If `O` has an immediate winning cell, takes it when an RNG check is below `0.5`; otherwise it may block an immediate `X` win when a separate check is below `0.35`; otherwise chooses a random empty cell. Because the fallback can also happen to select a winning or blocking cell, these checks are branch probabilities, not exact observed action rates. |
| **Medium** | Has a `0.15` random-move slip check first. Otherwise: take an immediate win, block an immediate `X` win, take a detected `O` fork, try to occupy a detected `X` fork cell when more than six spaces are empty, take center if available, choose a random corner if possible, or choose any random empty cell. |
| **Hard** | Makes a random move on a `0.2` slip check; otherwise calls `bestMove` and plays a minimax-optimal move. The implementation samples from **all empty cells** on a slip, not specifically the second-best move tier. |
| **Impossible** | Calls `bestMove` on every turn. `bestMove` chooses randomly among all moves tied for the best minimax score, so equal-value choices can vary while remaining optimal. |

The source comment for Hard calls its slip a “second-best tier,” but its implementation uses `randomOf(empty)`. This document follows the code behavior.

`findWinningCell` detects an immediate one-move win or block from `WIN_PATTERNS`. `findForkCell` tries each empty cell and returns the first that creates at least two winning threats by its pattern-counting check. Medium’s fork response is therefore a heuristic, not a full opponent-fork search.

## Game-state integration

`screens.js` creates the controller with `createAiController(difficulty)` and passes it to `startGame` as `aiController`. The controller exposes `getMove(board, player)`. `state.js` stores that controller; after a human move, it changes the current player to `O` and schedules an AI turn.

When the scheduled turn runs, `state.js` passes a copy of the current board and `"O"` to `getMove`. It checks that the returned cell is legal, falls back to the first empty cell if the controller throws, and to a random empty cell if the returned index is invalid. The AI move then goes through the same `attemptMove` path as a human move: state validates and applies it, `resolveBoard` checks for win/draw, and the state machine emits the normal move, turn, and game-over events. The engine itself has no DOM dependency.

The engine’s `createAiController.getMove` currently uses the same personality regardless of its `player` argument. In gameplay, `state.js` calls it for `O`, matching the engine’s fixed `AI = "O"` and `HUMAN = "X"` constants.

## Small decision-tree example

This simplified tree illustrates the scoring preference; its scores are illustrative terminal values, not a particular board position. At an `X` node the engine assumes `X` chooses the lowest score for `O`.

```text
O to move (maximize)
├─ candidate A → X to move (minimize)
│  ├─ X line ends in an O loss at depth 5: 5 - 10 = -5
│  └─ X line ends in an O loss at depth 7: 7 - 10 = -3
│     X selects -5 (the quicker win for X); candidate A scores -5
└─ candidate B → draw: 0

O selects candidate B because 0 > -5.
```

For a winning branch, the preference goes the other way: `10 - 3 = 7` is better for `O` than `10 - 6 = 4`, so the engine takes the faster win.

## Test evidence

### `tests/ai.test.js`

This is the strongest AI-specific suite. I ran it with `node tests/ai.test.js`; it passed **737 assertions with 0 failures**. The suite seeds the AI RNG with Mulberry32 seed `1337` and resets it after the tests.

The exhaustive traversal test starts from an empty board, recursively explores every legal human (`X`) move, and lets the Impossible personality choose one move at each AI (`O`) turn. In this run it reported:

| Measured value | Result |
|---|---:|
| Visited board positions (`sim.games`) | 1,579 |
| AI wins | 367 |
| Draws | 162 |
| Human wins | 0 |

The test asserts zero human wins, at least one AI win, and more than 1,000 counted positions. The source’s counter increments on **every** recursive `play` call, including intermediate positions, although its printed summary calls them “leaf positions.” The table reports them as visited positions to match what the counter actually measures.

The AI randomizes among equal-scoring optimal moves. The test explores every human response under the sampled AI choice at each encountered AI turn; it does **not** branch over every tied AI move combination. Its zero-loss result is strong reproducible test evidence for this seeded run, while the minimax scoring and search are the algorithmic basis for the no-loss strategy.

Other useful checks in the same suite:

- Each difficulty returns a legal opening move.
- Impossible takes immediate wins in three positions and blocks immediate threats in three positions.
- `bestMove` samples all nine equally scoring openings across 90 draws with the seeded RNG.
- `bestMove` takes a specified immediate win and blocks a specified forced threat.
- Medium blocks a one-move threat in at least 20 of 40 seeded samples; Easy is checked to be imperfect in the same sampling setup.
- The controller factory retains its difficulty ID and returns a legal move.

### Supporting rule and integration tests

`tests/rules.test.js` checks all eight win patterns for `X` and `O`, no false wins for sample boards, full-board draw detection, and that a win takes priority on a full board. These tests cover the rule assumptions used by game-state resolution; the AI has its own winner check based on the same `WIN_PATTERNS`.

`tests/integration.test.js` checks the initial game-state shape and validates puzzle boards, but it does not exercise the asynchronous AI-controller turn flow. The controller/move behavior is covered directly in `ai.test.js`; state scheduling and fallback handling are verified here against the implementation in `state.js`.

## Engineering decisions and trade-offs

- **Small, pure search module:** the engine receives a board and returns a cell index. It imports only rule helpers and has no UI or storage dependency.
- **Readable complete search with pruning:** minimax examines legal continuations; alpha-beta pruning avoids branches that cannot affect the result.
- **Early move ordering:** center/corner/edge ordering aims to improve cutoff opportunities. The source describes it as an efficiency improvement but does not include a node-count or timing benchmark.
- **Depth-weighted outcomes:** scores encode faster wins and slower losses without a separate tie-break pass.
- **Distinct personalities:** Easy and Medium use tactical checks and randomized slips; Hard mixes optimal play with a random slip; Impossible always uses the minimax-optimal tier.
- **Varied ties and reproducible tests:** equal-best moves are selected randomly in gameplay. `setAiRng` and `resetAiRng` let tests replace that randomness with a fixed seeded source.
- **Shared state path and safety checks:** AI moves re-enter `attemptMove`, keeping validation, result detection, and event emission consistent with human moves. The state machine also guards against thrown or illegal controller output.

The test suite does not benchmark search speed, quantify node reductions from move ordering, or prove every randomized tie-choice sequence through exhaustive enumeration. No such performance or broader test claim is made here.

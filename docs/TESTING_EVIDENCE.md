# Tic Tac Toe Arena v3.2 — Automated Testing Evidence

## Test run

The package script runs the zero-dependency Node test runner:

```text
npm test
> tic-tac-toe-arena@3.2.0 test
> node tests/main.js
```

Run result: **1,034 assertions passed, 0 failed; exit code 0.** `tests/main.js` imports seven suites in sequence. `tests/run.js` keeps one shared counter, so each suite prints a cumulative total.

| Suite (`tests/`) | Assertions | Purpose |
|---|---:|---|
| `rules.test.js` | 52 | Board helpers, legal-move validation, all win lines, draws, immutable move application |
| `ai.test.js` | 737 | Legal moves, tactical wins/blocks, difficulty behavior, minimax choices, exhaustive human-response traversal |
| `integration.test.js` | 100 | Storage, progression definitions and calculations, initial state, modes and puzzles, daily puzzle selection, adapter contract and no-SDK fallbacks |
| `crazygames-audio.test.js` | 25 | Portal mute behavior, listener lifecycle, adapter isolation in source and existing `dist/` packages |
| `phase1-banner.test.js` | 43 | Result labels/copy and ad-gate ordering, deduplication, failure, timeout, missing platform, reset |
| `phase2-winline-onboarding.test.js` | 64 | Win-line geometry and onboarding persistence/fallback |
| `lifecycle.test.js` | 13 | Mock CrazyGames loading/gameplay lifecycle order and start/stop deduplication |
| **Total** | **1,034** | **All passed** |

## Suite coverage and notable checks

### Rules and game state

`rules.test.js` exercises `src/core/rules.js`: empty-board behavior, empty-cell count, opponent lookup, valid and invalid indices (including negative, out-of-range, fractional, and occupied cells), all eight win patterns for both marks, non-winning sample boards, full-board draw detection, and the rule that a win takes priority over a full-board draw. It also checks that `applyMove` returns a changed copy and throws for an occupied cell.

The state-related checks are narrower. `integration.test.js` checks `createInitialState("classic-ai")` has a nine-cell board, idle phase, X to move, and no result. It does not run a full state-machine match or assert timer, event, turn-switch, or asynchronous AI scheduling behavior.

### AI

`ai.test.js` covers `src/ai/engine.js` and shared rules. It checks every difficulty returns an in-range opening move on an empty board; Impossible takes three prepared immediate wins and blocks three prepared immediate threats; `bestMove` chooses an immediate win and a required block; all nine opening choices are sampled from equal-valued optimal moves across 90 seeded choices; and the controller factory retains its difficulty ID and returns a legal move.

The Impossible traversal starts from the empty board and branches across every legal human X move. At each O turn, the AI personality chooses one move; the traversal does not branch across every equally optimal AI choice. With the suite’s fixed Mulberry32 seed (`1337`), the run reported **1,579 visited positions, 367 AI wins, 162 draws, and 0 human wins**. The counter increments for every recursive position, including intermediate positions; despite the test’s printed phrase “leaf positions,” it is not a leaf-only count. The test asserts zero human wins, at least one AI win, and more than 1,000 counted positions.

The same suite samples Medium blocking an obvious threat 40 times and requires at least 20 blocks; it samples Easy 40 times and verifies it does not block every time. These are checks of the seeded sample and defined behavior, not broad statistical guarantees about every run or position.

### Modes, storage, and progression

`integration.test.js` tests `storage.js` round-trip serialization and recovery for corrupt JSON, schema version mismatch, non-object payloads, and validator rejection. It runs against the suite’s in-memory `localStorage` shim, not a browser profile or real storage device.

Progression checks in `xp.js` cover increasing level thresholds, level calculations around exact and one-short boundaries, progress within a level, XP awards for selected outcomes/difficulties, and theme/mark unlock definitions. `stats.js` checks the achievement catalogue has 12 unique IDs; it does not test a full record-game/update/reset lifecycle.

Mode checks in `modes.js` cover seven definitions, fallback for an unknown mode, puzzle board size and unresolved/legal mark counts, repeatable selection for the same date, and variation across a set of January 2026 dates. They do not play through each mode’s complete runtime rules.

### Platform adapters and build isolation

`integration.test.js` checks the base contract and Web, Poki, and CrazyGames adapters without their SDK globals. It verifies reported identities, lifecycle calls that should not throw, and rewarded-ad fallbacks that report no reward when an SDK is absent. This exercises fallback paths, not live platform SDK behavior.

`crazygames-audio.test.js` uses a mock CrazyGames SDK and WebAudio stub. It checks that platform mute changes do not overwrite saved user sound/volume preferences, that mute/unmute setting callbacks apply, and that `destroy()` unregisters the callback. It also reads source and existing `dist/` adapter files to check for cross-platform references and expected CrazyGames mute wiring. **It does not invoke `build.js` to create fresh builds.**

`lifecycle.test.js` uses another mock SDK to check initialization/loading order, gameplay start/stop pairing, duplicate suppression, and absence of normal-flow `happytime` calls. In Node, the adapter’s midgame-ad path exits early without a DOM; this test explicitly allows that no-op. Its passing result does not verify an ad being served.

### UI regressions

`phase1-banner.test.js` checks result labels and banner copy for wins, draws, timeouts, AI games, and local games. Its ad-gate cases cover no ad while a banner is open, request after dismissal, duplicate clicks, in-flight blocking, SDK rejection, hanging request timeout, missing platform, and gate reset.

`phase2-winline-onboarding.test.js` checks generated geometry for all eight win combinations, horizontal/vertical/diagonal direction, finite endpoints, and symbol-independent geometry. Onboarding checks cover first-launch state, completion, skip, reset, distinct persisted flags, corrupt-save fallback, and three non-empty step definitions.

## What this run establishes—and what it does not

The passing run establishes that these assertions passed under Node.js with the test runner’s browser-global, storage, audio, and SDK stubs. It gives repeatable evidence for the tested pure rules, calculations, selected state/mode definitions, AI positions, UI helper behavior, and adapter fallback/mock behavior.

It does **not** establish that:

- the full game UI renders or behaves correctly in a real browser; these tests do not launch a browser or exercise actual DOM interactions;
- touch, keyboard, layout, visual rendering, or accessibility behavior works on real devices;
- platform SDKs initialize or behave correctly in live Poki or CrazyGames sessions;
- real ads are requested, displayed, completed, or rewarded by a portal;
- fresh Web/Poki/CrazyGames builds succeed as part of `npm test` (the isolation checks inspect existing build outputs, and this run does not call `build.js`);
- every game-mode runtime path, state transition, or AI tie-choice sequence is covered.

The README separately reports headless-Chromium browser QA for DOM/visual behavior and notes that portal behavior has been checked against mocks, with real portal QA still required. Those statements are separate from this `npm test` run; this audit did not rerun browser QA or test a live SDK, device, or ad service.

## Terminal results

The runner reports cumulative totals after each suite. The following is transcribed from the completed run:

```text
— Rules — board basics
— Rules — move validation
— Rules — win detection (all 8 lines, both players)
— Rules — no false wins
— Rules — draw detection
— Rules — applyMove immutability
=== 52 passed, 0 failed ===

— AI — legality
— AI — Impossible takes immediate wins
— AI — Impossible blocks immediate threats
— AI — Impossible never loses (exhaustive, reproducible)
— AI — Medium blocks obvious threats
— AI — Easy is legal and sometimes suboptimal
— AI — bestMove opening optimality
— AI — controller factory
Impossible simulation summary: 1579 leaf positions, AI wins 367, draws 162, human wins 0
=== 789 passed, 0 failed ===

— Storage — round trip
— Storage — corruption handling
— Storage — schema mismatch
— Storage — non-object payloads rejected
— Storage — validator enforcement
— Progression — level curve
— Progression — XP awards
— Progression — unlock definitions
— Achievements — definitions
— Game state — initial state
— Modes — definitions
— Modes — puzzles are legal
— Modes — daily selection is deterministic
— Platform — base adapter contract
— Platform — web adapter (no SDK)
— Platform — poki adapter without SDK present
— Platform — crazygames adapter without SDK present
=== 889 passed, 0 failed ===

— Audio — platform mute layer
— CrazyGames adapter — documented API wiring
— Build isolation — no cross-adapter leakage
=== 914 passed, 0 failed ===

— Results — status labels for every ending
— Results — banner copy
— Ad gate — no ad while banner is open
— Ad gate — request after dismissal
— Ad gate — duplicate clicks cannot double-fire
— Ad gate — in-flight blocking (slow SDK)
— Ad gate — SDK failure never blocks
— Ad gate — timeout on hanging SDK
— Ad gate — missing platform
— Ad gate — reset
=== 957 passed, 0 failed ===

— Win line — geometry for all 8 combos
— Win line — symbol independence
— Onboarding — first-launch flow
— Onboarding — corrupt save falls back to showing
— Onboarding — step definitions
=== 1021 passed, 0 failed ===

— Lifecycle — loading finished
— Lifecycle — gameplay start/stop pairing
— Lifecycle — no happytime spam
— Lifecycle — call order is valid overall
=== 1034 passed, 0 failed ===
```

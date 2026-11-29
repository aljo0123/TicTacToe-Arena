# Tic Tac Toe Arena v3.2 — Gameplay Recording Plan

**Target length:** about 58 seconds  
**Capture:** one continuous gameplay take; trim only at the beginning/end if needed. Do not fabricate or stage footage in editing.

## What the UI offers

The lobby presents the ARENA title and emblem, level/XP progress, a primary Play button, and Modes, Stats, and Settings actions. The Play shortcut launches VS AI using the last-used difficulty (Medium by default). The Modes screen lists:

- Play vs AI — classic match with four difficulties
- Local Multiplayer — two players sharing one device
- Endless Streak — a run that ends on a loss
- Timed Challenge — five seconds per move
- Challenge — tactical puzzles
- Tournament — best of five
- Daily Challenge — daily puzzle

The gameplay screen shows mode and difficulty, X/O player cards and scores, current-turn status, a 3×3 board, and Restart/Home controls. A winning move marks the winning cells and draws an animated SVG line (about 0.45 seconds when reduced motion is off). The results banner is shown after a short 900 ms pause, leaving time to see the line first.

## Shot list

| Time | Length | Action | What should be visible | Transition |
|---|---:|---|---|---|
| 0:00–0:05 | 5 s | Start on the lobby. Hold briefly without moving the pointer over the title. | ARENA mark/title, tagline, progress strip, PLAY and Modes actions. | Begin recording on a steady lobby frame; no animated title transition is needed. |
| 0:05–0:12 | 7 s | Click **Modes**. Let the mode cards appear; point to **Local Multiplayer** and click it. | Seven mode cards and their short descriptions; Local Multiplayer card selected. | Use the real UI navigation. The game screen replaces the mode screen. |
| 0:12–0:16 | 4 s | Pause on the new local match before making a move. | “Local Multiplayer” title, PLAYER X / PLAYER O cards, turn status, scores, empty board. | No edit; use a short natural hold to establish the board. |
| 0:16–0:28 | 12 s | Play four moves at an even pace: **X top-left**, **O center**, **X top-middle**, **O bottom-left**. Pause briefly after each click so the mark pop and turn change register. | Alternating X/O marks, active-player highlight, turn label, accumulating board state. | Keep the take continuous. Briefly move the pointer away after each placement. |
| 0:28–0:31 | 3 s | As Player X, click **top-right** to complete the top row. | X’s winning row; the three winning cells highlight and the animated line draws across them. | Do not cut on the winning click; allow the animation to finish. |
| 0:31–0:36 | 5 s | Hold on the win and results banner. | “Player X Wins!” result and the Rematch / Change Mode / Home actions over the final board. | Allow the UI’s built-in ~900 ms delay to show the win line before the banner. Keep the result visible for a moment. |
| 0:36–0:44 | 8 s | Click **Home** on the result banner, then **Modes**, **Play vs AI**, and **Medium**. | Return through the lobby/mode picker, then the VS AI difficulty choice. | Follow the actual screens; make the navigation brisk but avoid rushed clicks. |
| 0:44–0:54 | 10 s | On the AI board, play one legal X move and wait for O’s response. Play a second legal X move that does not end the game, then wait for the second AI response. | YOU vs AI player cards, “AI Thinking…” turn status, and O’s visible response after each human move. | Keep each AI reply in the take; wait until O is no longer thinking before the next action. |
| 0:54–0:58 | 4 s | Leave the board untouched for a clean closing view. | Stable mid-game board, score/turn strip, mode and Medium difficulty. | End on this steady gameplay frame; no added logo or fake result card. |

### Local Multiplayer winning sequence

Use these board positions exactly (row-major numbering shown here only for the operator):

```text
X  X  X       X = Player X
O  O  .       O = Player O
.  .  .       . = empty
```

The click order is X at top-left, O at center, X at top-middle, O at bottom-left, and X at top-right. This produces a legal top-row win for X. If a click misses, correct the board before continuing; do not cut together an invented outcome.

## OBS recording settings

- **Canvas/output:** 1920 × 1080 (16:9). Use **60 FPS** if the system can capture smoothly; otherwise use 30 FPS rather than recording dropped frames.
- **Recording format:** MKV is safer if OBS or the system stops unexpectedly; after recording, use OBS **Remux Recordings** to make an MP4. MP4 is also fine if preferred.
- **Capture source:** use **Window Capture** for the Chrome/Edge game window so desktop icons and unrelated windows are excluded. Maximize the game window and use browser full screen (F11) for a clean game viewport. Fit the capture to the 16:9 canvas without stretching. If Window Capture is unavailable, use Display Capture and crop to the game window, checking all desktop edges before recording.
- **Interaction:** keep the game window active while clicking. Put the pointer in unused space between moves; avoid covering the title, marks, score, turn label, or result.
- **Audio:** capture only the game’s own synthesized sound effects if desired. Keep them clear and below clipping. Do not add copyrighted background music; silence is also suitable for a portfolio demo.
- **Privacy/clean frame:** close unrelated tabs and apps, hide bookmarks/personal browser profile details, disable desktop and browser notifications, and ensure no names, messages, or personal information appear.
- **No overlays:** avoid webcam, chat, alerts, desktop clock, and unnecessary OBS overlays. Do not show OBS controls in the captured game area.

## Exact manual recording procedure

1. From the project folder, start the local web server with `python -m http.server 8000`, then open `http://localhost:8000` in Chrome or Edge. Use the browser’s Web build; no install step is required.
2. Before recording, dismiss the first-run tutorial if it appears, return to the lobby, set browser zoom to 100%, and confirm that the game fits the 1920 × 1080 capture area. Close personal tabs and disable notifications. Do not record the setup steps.
3. In OBS, set the video canvas and output to 1920 × 1080, set 60 FPS if capture is stable, choose MKV or MP4, add Window Capture for the game window, and fit it to the canvas without stretching. Make a short test recording and check the board, text, animation, and audio.
4. Start a single take. Follow the timed shots above, playing the stated local sequence and allowing both AI responses to complete. If a major miss or interruption occurs, stop and make a new clean take instead of assembling a false sequence.
5. Stop recording after the final four-second board hold. Review the recording at full size. If recorded as MKV, use OBS **File → Remux Recordings** to create the MP4 deliverable.

## Final quality checklist

- [ ] Duration is 45–60 seconds (target about 58 seconds).
- [ ] Lobby title and mode selection are readable and unobstructed.
- [ ] Local game visibly alternates X and O, then wins with the specified top-row move.
- [ ] Winning cells and the win-line animation are visible before the result banner.
- [ ] Result text and controls are readable and held long enough to register.
- [ ] VS AI segment shows at least one completed AI reply and a stable final board.
- [ ] No clipped UI, stretched image, dropped frames, cursor covering content, or accidental desktop capture.
- [ ] No personal information, notification, unrelated window, or copyrighted music is present.
- [ ] Audio is clean and not clipped, or intentionally omitted.
- [ ] Final file plays through; remuxed MP4 is checked if MKV was used.

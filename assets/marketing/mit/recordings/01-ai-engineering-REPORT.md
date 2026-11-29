# 01 — AI Engineering Recording Report

## Recording

**File:** `01-ai-engineering.mp4`  
**Duration:** 15.038 seconds  
**Resolution:** 1920 × 1080 (16:9)  
**Container / video:** MP4 / H.264 AVC (`avc1.42E01E`)  
**Frame-rate target:** 30 fps  
**Size:** 834,196 bytes  
**Audio:** No audio track

The video is a browser-rendered source walkthrough. The displayed code text is read from `src/ai/engine.js`; the line numbers match that file. It shows no simulated game state, runtime output, or test result. There is no narration or added sound.

## Content and source ranges

| Video time | Source shown | What it explains |
|---|---|---|
| 00:00.0–00:02.5 | `engine.js` lines 1–14 | Engine role, rules import, and AI/Human marks. The source comment describes it as a pure module with no DOM. |
| 00:02.5–00:05.2 | Lines 29–42 | `MOVE_ORDER` and `orderedMoves`: center (4), corners (0, 2, 8, 6), then edges (1, 3, 5, 7), filtering to empty cells. |
| 00:05.2–00:08.9 | Lines 49–68 | Minimax terminal scores and the maximizing AI branch. AI wins score `10 - depth`, Human wins `depth - 10`, and a full-board draw scores `0`. |
| 00:08.9–00:11.8 | Lines 71–80 | The minimizing Human branch, beta update, and the `alpha >= beta` cutoff. |
| 00:11.8–00:15.0 | Lines 96–114 | `bestMoves` tests each legal candidate on a board copy, calls minimax, and retains all moves tied for the best score. The note reflects `bestMove` selecting randomly among those ties. |

The sequence presents the search order, terminal scoring, alternating minimax branches, pruning condition, and candidate selection. Its annotations summarize the shown source; they are not presented as live execution.

## Recording method

The project has no Patchright or Playwright dependency in `package.json`, and no matching automation setup was found in the project files. I used the installed Chromium browser through its local DevTools Protocol and `MediaRecorder` instead. Chromium recorded a full-frame canvas presentation at 1920 × 1080 using an H.264 MP4 recording profile with a 30 fps canvas capture target. Text was taken directly from the AI engine source and rendered with syntax colors and selected-line emphasis. No gameplay code was changed.

## Verification

- Played the exported MP4 from start to end in Chromium. Playback reached `ended` at **15.038 seconds** with a **1920 × 1080** decoded frame size.
- Chromium reported **444 total video frames**, **7 dropped during that playback**, and **0 corrupted frames**. The observed total-frame rate over that playback duration is about **29.5 fps**, close to the 30 fps capture target. The dropped count is from this browser playback session; it is not a count of encoded corruption.
- Confirmed the final scene order and inspected representative frames for code legibility, line highlighting, and slide transitions.
- No media decode error occurred. The recording has no audio track.

The output is a source-code presentation, not a Patchright-driven live code editor session. The snippets and line numbers were checked against the actual source file; the recording does not claim that the AI was executed during capture.

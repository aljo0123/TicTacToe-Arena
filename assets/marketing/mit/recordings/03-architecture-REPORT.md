# 03 — Architecture Recording Report

## Recording

- **File:** `03-architecture.mp4`
- **Duration:** 11.247 seconds
- **Resolution:** 1920 × 1080 (16:9)
- **Container / video codec:** MP4 / H.264 AVC (`avc1.42E01E`)
- **Frame-rate target:** 30 fps
- **File size:** 1,344,228 bytes
- **Audio:** No audio track

The recording displays the existing `docs/architecture.svg` with focus outlines and zoomed crops. The matching `docs/architecture.png` was inspected as well. Both diagram assets measure 1920 × 1240; the SVG parsed as XML with a `0 0 1920 1240` viewBox. Neither architecture file was changed.

## Shot sequence

| Video time | Diagram view | Verified relationship emphasized |
|---|---|---|
| 00:00.0–00:01.3 | Complete diagram | Overall architecture and the diagram’s solid dependency versus dashed runtime-call legend. |
| 00:01.3–00:03.2 | Core crop | `rules.js`, `state.js`, and `modes.js`: game rules, event-emitting state, and mode configuration. |
| 00:03.2–00:05.1 | UI crop | `screens.js`, `board.js`, and UI helpers; state events are consumed by the board for rendering. |
| 00:05.1–00:07.2 | Core/UI integration crop | `screens.js` creates an AI controller and passes it into `startGame`; state requests a move through that controller, whose engine uses shared rules helpers. |
| 00:07.2–00:09.6 | Platform crop | `platform/interface.js` contract, the bridge’s active adapter, and the Web, Poki, and CrazyGames adapters. |
| 00:09.6–00:11.2 | Complete diagram | Closing overview of the system layers and their labeled connections. |

## Accuracy check

The displayed paths were compared with the current source:

- `src/main.js` initializes the screens and board and sets the web adapter in `platform-bridge.js` for the development/web bootstrap.
- `src/core/state.js` imports game rules and emits game, move, turn, and AI-thinking events. `src/ui/board.js` subscribes and updates the rendered board.
- `src/ui/screens.js` imports `createAiController` and injects the controller into `startGame`; `src/ai/engine.js` imports helpers from `src/core/rules.js`.
- `platform/web/web.js`, `platform/poki/poki.js`, and `platform/crazygames/crazygames.js` each build on `platform/interface.js`. `src/ui/platform-bridge.js` supplies the active adapter, and `build.js` selects the adapter for each production target.

These checks support the highlighted core, UI, AI, and platform paths shown in the diagram. No discrepancy was found in those highlighted relationships. The recording is a presentation of the existing diagram, not a newly generated architecture or a code execution capture.

## Playback verification

The exported MP4 played in Chromium from the first frame through the `ended` event at **11.246567 seconds**. Chromium decoded it at **1920 × 1080**, reported H.264 support, and counted **334 total video frames**, **0 dropped**, and **0 corrupted** during playback. That is approximately **29.7 frames/s** over the playback duration, with the capture configured for a 30 fps target. Representative overview and focus frames were inspected for legibility and to confirm the core, UI, AI integration, and three platform adapters are visible.

Chromium local automation was used; OBS was not used. No gameplay source, architecture files, tests, build configuration, or Git history was modified. Nothing was committed or pushed.

# Recording 04 — Live Demo and GitHub

## Deliverables

- `04-live-demo-and-github.mp4` — genuine browser capture of the deployed game and existing public repository.
- This report.

## Captured content

The recording uses the live game at [aljo0123.github.io/TicTacToe-Arena](https://aljo0123.github.io/TicTacToe-Arena/) and the existing public repository at [github.com/aljo0123/TicTacToe-Arena](https://github.com/aljo0123/TicTacToe-Arena). The interaction was performed in Chromium against the rendered page; no game or repository content was fabricated.

| Approx. time | Visible content and action |
|---|---|
| 0:00–0:01 | Deployed v3.2 lobby, ARENA title, and Play / Modes controls. |
| 0:01–0:02 | Actual mode picker, including Local Multiplayer. |
| 0:02–0:03 | Local Multiplayer board; an actual click places X in the top-left cell and the UI advances to Player O’s turn. |
| 0:03–0:04.9 | Brief hold on the live board and move. |
| 0:04.9–0:05.4 | Existing GitHub repository root and its folders, including `platform`, `src`, and `tests`. |
| 0:05.4–0:06.2 | The browser navigates to the existing `src` directory. The last fully rendered repository frame is held during page loading. |
| 0:06.2–0:10.3 | Loaded GitHub `src` listing, with `ai`, `analytics`, `audio`, `core`, `progression`, `storage`, `ui`, and `main.js` visible. |

The brief first-run tutorial was dismissed through its real Skip control before capture. Chromium DevTools captured rendered page frames during the real navigation and move; Chromium MediaRecorder encoded those frames to H.264. The encoder held the latest captured page frame between visible updates, so the output is a 30 fps-targeted video of discrete screen changes rather than a native continuous desktop capture. A temporary browser-only scrollbar style was attempted; no project files or deployed files were changed.

## Export specifications

| Property | Measured result |
|---|---|
| Container | MP4 |
| Video codec | H.264 / AVC (`avc1.42002a`, as reported by Chromium MediaRecorder) |
| Resolution | 1920 × 1080 (16:9) |
| Duration | 10.318 seconds (Chromium video metadata) |
| Frame-rate target | 30 fps canvas capture stream |
| Playback observation | 283 presented frames over 10.318 seconds, approximately 27.4 presented fps in the verification playback |
| File size | 748,141 bytes |
| Audio | No audio track; this was a video-only capture of browser-rendered frames. |

The 30 fps value is the configured capture target. The playback frame count is reported separately because it is the observed browser presentation rate, not an independent container-level frame-rate probe.

## Verification

- Confirmed the deployed game and public GitHub pages loaded in Chromium.
- Confirmed the Local Multiplayer click produced one X mark and changed the turn to Player O before continuing.
- Confirmed the repository root and `src` page content through their rendered DOM and captured frames.
- Loaded the exported MP4 in Chromium and checked 1920 × 1080 video dimensions, H.264 support, and a 10.318-second duration.
- Played the file from the beginning through the browser’s `ended` event; playback reached the media duration and presented 283 video frames.
- Inspected sample frames from the lobby, mode picker, gameplay, repository, and source listing.
- No source code, build configuration, tests, Git history, GitHub settings, or repository contents were changed. Nothing was committed or pushed.

The verification establishes that this local export decodes and plays through in the tested Chromium session. It is not a real-device playback test.


# 02 — Testing Evidence Recording Report

## Test run

- **Command:** `npm test`
- **Package script:** `node tests/main.js`
- **Result:** **1,034 assertions passed, 0 failed**
- **Process exit code:** `0`
- **Suites:** Seven suites imported by `tests/main.js`; their cumulative totals in the captured output finish at `1034 passed, 0 failed`.

I ran `npm test` and saved its actual stdout before producing the video. The recording shows the captured npm script header and test-runner output, including the Rules, AI, storage/progression/modes/platform, audio/build-isolation, results/ad-gate, win-line/onboarding, and lifecycle output. Blank lines were collapsed to fit the readable terminal presentation; the displayed nonblank output text and the final result line are from the captured run. The enlarged end card repeats the exact final runner line, `=== 1034 passed, 0 failed ===`. Exit code 0 was verified from the completed process.

## Video specifications

| Property | Export |
|---|---|
| File | `02-testing-evidence.mp4` |
| Duration | 11.534 seconds |
| Resolution | 1920 × 1080 (16:9) |
| Container / codec | MP4 / H.264 AVC (`avc1.42E01E`) |
| Frame-rate target | 30 fps |
| File size | 817,990 bytes |
| Audio | No audio track |

## Playback verification

The complete exported MP4 played in Chromium from its first frame through the `ended` event at **11.534 seconds**. Chromium decoded it at **1920 × 1080** and reported H.264 support. Playback reported **326 total video frames**, **3 dropped during that playback session**, and **0 corrupted frames** (about **28.3 frames/s observed** over the playback duration; the capture was configured for 30 fps). The final result screen was visually inspected and displays `=== 1034 passed, 0 failed ===` with process exit code 0.

## Capture notes

Chromium's local automation was used; OBS was not used. The project itself contains no Patchright/Playwright dependency in `package.json`. The video is a clean, browser-rendered presentation of the captured output, not a live re-execution of tests during recording. The run succeeded before capture. No gameplay source, tests, build configuration, or Git history was changed; nothing was committed or pushed.

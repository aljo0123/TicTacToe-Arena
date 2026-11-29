# Final MIT Portfolio Video — Edit Report

## Deliverables

- Final video: `TicTacToe-Arena-MIT-Portfolio.mp4`
- This report: `FINAL_PORTFOLIO_VIDEO_EDIT_REPORT.md`

Both files are in `assets/marketing/mit/`.

## Submission duration

MIT Admissions' current Maker Portfolio guidance limits the **total video across the entire portfolio to two minutes** ([official guidance](https://mitadmissions.org/apply/firstyear/portfolios-additional-material/)). This project video is **100.24 seconds (1:40.24)**, leaving 19.76 seconds under that overall cap, assuming no other portfolio videos use that remaining time.

## Edit structure

The five supplied recordings are presented in the requested order. Each source clip is used from its beginning to its end at normal speed. No gameplay or technical demonstration footage was removed. Brief title cards introduce the project and technical sections; transitions between footage and cards are direct cuts.

| Final timeline | Material | Source range |
|---|---|---|
| 00:00.000–00:01.500 | Opening title card: “Tic Tac Toe Arena v3.2” | Editorial card; no source footage |
| 00:01.500–00:48.583 | Gameplay: local match/result, VS AI play, second outcome and lobby | `TicTacToe-Arena-Final-Gameplay.mp4`, 00:00.000–00:47.083 |
| 00:48.583–00:49.383 | “AI ENGINEERING” card | Editorial card |
| 00:49.383–01:04.421 | AI engine source walkthrough | `recordings/01-ai-engineering.mp4`, 00:00.000–00:15.038 |
| 01:04.421–01:05.221 | “TESTING EVIDENCE” card | Editorial card |
| 01:05.221–01:16.755 | Captured `npm test` evidence | `recordings/02-testing-evidence.mp4`, 00:00.000–00:11.534 |
| 01:16.755–01:17.555 | “SOFTWARE ARCHITECTURE” card | Editorial card |
| 01:17.555–01:28.801 | Architecture diagram walkthrough | `recordings/03-architecture.mp4`, 00:00.000–00:11.247 |
| 01:28.801–01:29.601 | “LIVE DEMO & GITHUB” card | Editorial card |
| 01:29.601–01:39.920 | Deployed game and existing repository/source structure | `recordings/04-live-demo-and-github.mp4`, 00:00.000–00:10.318 |

The sum of source video durations is 95.219655 seconds. The opening card and four section cards add 4.7 seconds, for a planned timeline of 99.919655 seconds. Chromium reports a final playback duration of 100.24 seconds; the final frame remains visible through the end of that container duration.

## Source integrity and audio

- All five source recordings were retained unchanged and included in full.
- The title cards are editorial labels. They do not add game screens, code claims, test output, or gameplay.
- The gameplay recording's original game audio content is retained and re-encoded with the video. The source technical recordings have no audio; those sections are silent. No narration, music, or artificial game sounds were added.
- The live-demo/GitHub source report describes its footage as discrete captures of actual Chromium-rendered pages, with the latest captured page held during navigation. That source limitation remains part of the final segment; the edit does not present it as continuous live navigation.

## Export and playback verification

| Property | Verified result |
|---|---|
| Container | MP4 |
| Video codec | H.264 / AVC (`avc1.42c02a`) |
| Audio codec | AAC (`mp4a`), one audio track |
| Frame size | 1920 × 1080, 16:9 |
| Duration | 100.24 seconds (1:40.24) |
| File size | 11,319,916 bytes (about 10.8 MiB) |
| Stored video samples | 2,783 samples, about 27.76 samples/second over the reported duration |
| Chromium playback | Played from start to `ended`; 2,425 frames presented over 100.416 seconds (about 24.15 presented frames/second in this verification session) |
| Visual sampling | 96 one-second samples were checked; all had visible content and none were classified as near-black by the sampling check |
| Audio | Chromium decoded one audio track. Web Audio analysis measured non-zero signal during gameplay (maximum sampled RMS 0.1699); the technical sections were silent in the samples. |

The recorder targeted 30 fps. The observed Chromium presentation rate was lower than that target, and is reported separately from the stored-sample rate. This playback check was performed in local Chromium, not on a separate device.

The initial browser recording container reported only 5.10 seconds despite containing fragments timestamped across the full edit. The MP4 movie/track duration fields were corrected to the verified complete-playback endpoint (100.24 seconds); video and audio sample payloads were not changed by that correction. Chromium then reported the full duration and played the whole file to its end.

## Material reviewed

- `TicTacToe-Arena-Final-Gameplay.mp4` and `FINAL_GAMEPLAY_EDIT_REPORT.md`
- `recordings/01-ai-engineering.mp4` and `01-ai-engineering-REPORT.md`
- `recordings/02-testing-evidence.mp4` and `02-testing-evidence-REPORT.md`
- `recordings/03-architecture.mp4` and `03-architecture-REPORT.md`
- `recordings/04-live-demo-and-github.mp4` and `04-live-demo-and-github-REPORT.md`
- `docs/GAMEPLAY_RECORDING_PLAN.md`

No gameplay code, tests, build configuration, or source recordings were modified. Nothing was committed or pushed.

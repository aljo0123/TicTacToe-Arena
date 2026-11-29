# Final Gameplay Edit Report

## Deliverable

`TicTacToe-Arena-Final-Gameplay.mp4` is an edit of the original browser recording, `Tic Tac Toe Arena Gameplay.mp4`. The edit uses only genuine recorded gameplay and retains the source audio. It contains hard cuts between the selected source ranges; it adds no generated footage, sound effects, music, overlays, or speed changes.

## Selected source footage

| Final order | Source range | Duration | Content retained |
|---|---:|---:|---|
| 1 | 00:00.000–00:13.000 | 13.000 s | Lobby/title, Local Multiplayer match, top-row winning move, animated win line, and results screen. |
| 2 | 00:15.000–00:17.500 | 2.500 s | Mode picker, briefly establishing the transition to another mode. |
| 3 | 00:35.000–00:47.000 | 12.000 s | Difficulty selection and VS AI Medium match, including AI responses and the AI win result. |
| 4 | 01:15.500–01:35.0666 | 19.5666 s | Daily Challenge setup and match, AI response, draw result, and a brief return to the lobby to close. |

The retained source footage totals approximately **47.067 seconds**. The exported MP4 container duration is **47.083 seconds** because of the audio stream's approximately 17 ms AAC duration padding.

## Removed source footage

| Source range removed | Duration | Reason |
|---|---:|---|
| 00:13.000–00:15.000 | 2.000 s | Repeated/idle post-result footage before the mode picker. |
| 00:17.500–00:35.000 | 17.500 s | Repeated menus and waiting before the next useful gameplay section. |
| 00:47.000–01:15.500 | 28.500 s | Repeated lobby/menu material and waiting before the Daily Challenge sequence. |

Total removed: **48.000 seconds** from the 95.067-second source. No source footage after 01:35.0666 was available or removed.

## Export specifications

| Property | Export |
|---|---|
| Container | MP4 |
| Video codec | H.264/AVC (`avc1`) |
| Resolution | 1920 × 1080 (16:9) |
| Frame rate | Approximately 30 fps CFR; 1,412 encoded frames (measured rate approximately 30.0007 fps) |
| Video-track duration | 47.0655 s |
| Container/audio duration | 47.0827 s |
| Audio codec | AAC (`mp4a`), stereo, 48 kHz |
| File size | 105,162,310 bytes (approximately 105.2 MB) |
| Editing | Windows Media Foundation composition with precise trims and direct cuts |

## Playback and audio verification

The complete exported file was played from beginning to end in Chromium. Playback reached the media `ended` state at 47.0827 seconds. The browser reported 1,412 presented frames, 0 corrupted frames, and 6 dropped frames during this verification playback. The dropped-frame count describes that playback session; it does not establish an encoding defect. Nineteen visual samples distributed across the timeline contained no black frames. The sampled footage shows the local win and results, the VS AI Medium match and AI result, the Daily Challenge draw, and the closing lobby.

The original AAC track is present, enabled, and unmuted during playback. Audio analysis measured an overall RMS level of approximately −48.0 dBFS and a peak of approximately −5.1 dBFS, with no samples at digital full scale. The audio is intermittent, as expected for the source recording, and activity occurs during gameplay; the final export adds no music or artificial sounds. Playback completed without a media decode error. The browser verification harness also produced a missing-favicon 404 and a media range-request cancellation when it closed after playback; neither prevented playback to the end.

## Review notes

The edit prioritizes two complete, readable outcomes and a third distinct result: a Local Multiplayer win, a VS AI Medium win, and a Daily Challenge draw. The short mode-picker segment links into the first AI selection, while the later sequence is explicitly the Daily Challenge. Direct cuts keep the match interactions at their recorded speed and remove the longest menu/waiting sections. The final lobby hold provides a clean ending.

The original source recording remains unchanged. No gameplay source code, tests, build configuration, or Git history was modified, and no commit or push was made.

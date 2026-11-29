# Gameplay Video Review — Tic Tac Toe Arena v3.2

**Reviewed recording:** `Tic Tac Toe Arena Gameplay.mp4`  
**Location:** `assets/marketing/mit/`  
**Newest file:** This is the only gameplay video currently in the directory.  
**Review method:** Full 95.07-second Chromium playback at normal speed, plus decoded frame samples at 0.5-second intervals and timeline contact sheets sampled every 2.5 seconds. The original MP4 was not modified.

## Technical quality

| Property | Result |
|---|---|
| Container | MP4 |
| Duration | 95.0666 seconds (1:35.07) |
| Video | H.264/AVC (`avc1`), constant 30 fps, 2,852 frames |
| Frame size | 1914 × 1078 pixels |
| Aspect ratio | 1.7755:1, very close to 16:9 |
| Audio | AAC (`mp4a`), stereo, 48 kHz |
| File size | 104,183,036 bytes (about 104.2 MB) |
| Approximate total bitrate | 8.77 Mb/s |

The frame table has a consistent 1/30-second duration per frame. Chromium decoded the full file with no corrupted frames and reported 5 dropped frames during review playback (about 0.18%); that is a playback measurement and does not show that the recording itself dropped frames. At half-second visual samples, I found no black frames. Several consecutive samples show the same board or menu because the recording holds on those screens; these appear to be long waits, not decode freezes.

The H.264 image is clean and readable without obvious blocking or smearing. The game remains centered and unobstructed, though it occupies a relatively small part of the wide frame, leaving substantial dark space around it. The capture is close to 1080p/16:9 but is not exactly 1920 × 1080.

## Full timeline review

| Time | What appears | Review |
|---|---|---|
| 0:00–0:03 | Lobby/title, then Local Multiplayer starts | Clean opening with the ARENA title visible. The lobby is held only briefly. |
| 0:03–0:13 | First Local Multiplayer match | Alternating marks appear; X completes a top-row win. The winning line and results banner are visible. This is the clearest demonstration segment. |
| 0:13–0:17 | Mode picker | A useful transition, but it remains on screen for several seconds without much new information. |
| 0:17–0:31 | Another Local Multiplayer match | The match begins, then the same partial board remains for long stretches. The recording leaves this match without showing a result, which makes the sequence feel unfinished. |
| 0:31–0:37 | Menu and match navigation | The recording returns through selection/lobby screens before starting another game. This transition takes longer than needed. |
| 0:37–0:47 | VS AI match | The AI makes replies and wins. The board and AI win state are visible, giving a useful glimpse of an AI outcome. The short segment shows legal responses, but is too brief to establish the AI’s strategic strength by itself. |
| 0:47–0:55 | Mode picker | The picker is held for about eight seconds, with little visible interaction. This is unnecessary waiting. |
| 0:55–1:03 | Local Multiplayer match | A second short win sequence reaches the winning state and results banner. It is genuine and legible, but repeats material already shown in the opening match. |
| 1:03–1:11 | New game and difficulty/mode navigation | Another setup sequence interrupts the pace before the final match. The choices are not held long enough to add much explanation. |
| 1:11–1:23 | VS AI match ending in a draw | The AI responds through a full board and the draw result appears. This demonstrates more sustained play and a second outcome. |
| 1:23–1:35 | Lobby/end hold | The lobby stays on screen for roughly twelve seconds. There is no distinct closing card or final callout; the hold feels accidental. |

The cursor and board interactions are visible and the matches progress through real game states. There are no obvious fabricated screens or fake transitions. The main naturalness issue is pacing: several menus are revisited, one local match is abandoned, and long idle holds make the sequence feel like an unedited session rather than a planned demonstration.

## Audio review

The MP4 contains a real stereo audio stream, and Chromium’s audio analysis detected varying signal rather than a silent track. Signal rises around gameplay windows and becomes quiet during the long lobby/selection holds. The full-clip RMS was about **−47.6 dBFS**; the measured peak was **0.56 full scale (about −5.0 dBFS)**. No samples reached clipping. The sound is intermittent, consistent with effects rather than a continuous music bed. There is no sustained background music evident in the measured signal.

The peaks broadly line up with moves and game outcomes; I did not observe an obvious timing offset. The average level is low because much of the 95-second clip is quiet, so effects may sound subdued on laptop speakers. There is no measurable clipping or harsh level spike. Individual click, move, and win tones cannot be reliably identified from level measurements alone, but the recording does contain synchronized gameplay-related sound bursts.

## MIT Maker Portfolio assessment

| Category | Rating | Reason |
|---|---:|---|
| Visual quality | 7/10 | Cohesive, polished dark UI; clear board and outcomes. The game is small within the frame and output dimensions miss exact 1080p by a few pixels. |
| Gameplay demonstration | 6/10 | Shows Local Multiplayer, AI responses, wins, an AI win, and a draw. Repeated and abandoned matches dilute the demonstration. |
| Audio quality | 6/10 | Real, unclipped effect-like audio is present and broadly synchronized, but quiet sections dominate and effects could be stronger. |
| Editing and pacing | 3/10 | 95 seconds, repeated pickers, extended idle boards, an unfinished match, and a long lobby ending. |
| Overall portfolio suitability | 5/10 | Credible evidence of a working game, but not yet a concise, polished portfolio clip. |

**Is 95 seconds appropriate?** It is longer than needed for this demonstration. A 45–60-second cut or a cleaner new take would communicate the same features more effectively.

## Editing recommendations

If editing this take, retain the opening lobby and first Local Multiplayer win at **0:00–0:13**, the AI win sequence around **0:37–0:47**, and one sustained AI segment with the draw around **1:11–1:23**. Use short cuts between these sections and keep enough time to see at least one AI reply and each result. The second local win at **0:55–1:03** is optional because the first local win already shows the winning-line animation and result.

Remove or sharply shorten:

- The unfinished second Local Multiplayer attempt at **0:17–0:31**.
- Repeated mode/lobby holds around **0:13–0:17**, **0:31–0:37**, and **0:47–0:55**.
- The extra setup at **1:03–1:11**, unless it is needed to make the AI mode clear.
- The final lobby hold from **1:23–1:35**; finish after the draw result or use a brief clean closing frame.

A fresh take is preferable if editing is not part of the portfolio workflow. Aim for the planned 55–60 seconds, show one complete Local Multiplayer top-row win, then one coherent VS AI match with several replies and a result, and finish shortly after the result. Capture at exactly 1920 × 1080 if possible and frame the game larger while keeping the full board and controls visible.

## Final verdict

**Record again or make a deliberate 45–60-second edit before submission.** Keep this file as a genuine backup/reference recording; it demonstrates the real game and its variety, but the current 1:35 version has avoidable repetition and long pauses. In its current form, it is not ready to combine as the polished gameplay section alongside the AI engineering, testing, and architecture evidence. A concise replacement would fit those sections much better.

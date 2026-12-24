---
name: tv-qa-video
description: Video step of /tv-qa. Records and narrates the QA run video for a pull request from a finished QA run - only the scenarios that are not a clear pass (failed, unsure or unclear, passed in part, blocked, not run), never the passing ones or the whole run. Returns the narrated mp4, or says there is nothing to record. Also use on its own when the user asks for "a video of the QA failures" or "re-record the QA video" for a run that already has a run report.
---

# Record the QA run video

The QA run video shows a person the things they must look at, so they can judge
each problem. That is only what is not a clear pass. A scenario that clearly
passed is a line in the run report, not footage.

This skill does not record or narrate by itself. It calls `tv-record-video`, then
`tv-narrate-video`, and says which scenarios they film and how to talk about them.

## Input

- The run folder (`$RUN_DIR`) and the run report (`${RUN_DIR}__report.md`, from
  `tv-qa-run-report`) with a status for every scenario.
- The QA doc, for the numbers, titles and steps.
- The mode, from the user's words.

## The mode

| The user said | Mode | Films |
|---|---|---|
| nothing about the video (the default) | `failures` | every `FAIL`, `PARTIAL`, `UNSURE` and `NOT RUN` scenario |
| "no video" | `none` | nothing |

`FAIL` is failed, `PARTIAL` is passed in part, `UNSURE` is unsure or unclear, and
`NOT RUN` is blocked or not run. None of them is a clear pass. A `PASS` scenario
is never filmed.

**There is no full video.** When the user asks for one ("/tv-qa all", "full
video", "record all scenarios"), use mode `failures` and say why in one line: the
video is for judging problems, and the run report lists the passes.

**When every scenario is `PASS`, record nothing.** Do not make a video that says
"everything passed". Return "no video: nothing to show", and the caller posts the
result without one.

## 1. Pick the scenarios

Read the statuses from the run report, not from memory. Write the list of
scenarios to film, in the QA doc's order, with each one's variant. That is a
short list; that is the point.

## 2. Record them

Run `tv-record-video` with that list. Its rules all hold (dark mode, 1920x1080,
film only what is tested, prove every segment), with these additions:

- **Keep the doc's numbers.** A filmed scenario keeps its number and title on its
  card (`2.3`, not `1`). Gaps in the numbering are expected.
- **An opening card** says what the video holds: "Only the scenarios that are not
  a clear pass: 2 fail, 1 unsure. 14 others passed; the run report lists them."
- **Each scenario card** carries its status, for `UNSURE` the question, and for
  `NOT RUN` the reason: "2.3 Due date in the past, FAIL" or "4.1 Blank due date,
  UNSURE: is '—' meant?".
- **Show `NOT RUN` scenarios too.** When a screen shows what blocks the scenario,
  film that screen. When none does, the card with the reason is enough. Do not
  change data or code to get past the block.
- **Film the failure itself.** Start at the closest page, do the steps, and hold
  on the wrong result long enough to read it. Highlight the wrong value or the
  missing message when the recorder can.
- **The QA is already done.** The run report holds the results, from the
  off-camera run. The camera pass only shows them again. When a `FAIL` does not
  happen again on camera, keep the clip, do not change the status on your own,
  and add "did not happen again on camera" to that scenario's `note` in the run
  report. Say it in the narration too.

## 3. Narrate

Run `tv-narrate-video` on the run folder. Each scenario says, in plain words:
what the doc expects, what the app did, and the verdict. "The
doc says the button is greyed out. Here it can still be clicked. This is a fail."
For `UNSURE`, say what looked odd and the question a person must answer. For
`NOT RUN`, say why it did not run. Every verdict must match the run report.

The one-voice check still holds: `tv-narrate-solo --run "$RUN_DIR"` must report
zero overlaps, and the narrated file has exactly one audio track:

```bash
ffprobe -v error -select_streams a -show_entries stream=index -of csv=p=0 "${RUN_DIR}__narrated.mp4" | wc -l   # 1
```

## 4. Size

GitHub refuses videos over its limit (10 MB on free plans, 100 MB on paid ones).
Over the limit, encode a smaller copy and hand that one over:

```bash
ffmpeg -nostdin -y -i "${RUN_DIR}__narrated.mp4" -vf scale=1280:-2 -c:v libx264 -crf 32 -preset slow -c:a aac -b:a 64k "${RUN_DIR}__narrated_pr.mp4"
```

## Output

Return one of:

- the path of the narrated mp4 (or its smaller copy), the mode, and the filmed
  scenario numbers;
- "no video: nothing to show" (every scenario passed);
- "no video: the user said no video".

When run on its own (not from `/tv-qa`), upload the video and the run report to
Docflock first, as `/tv-qa` step 6 says, then post the result with
`tv-qa-run-comment`, as `/tv-qa` step 7 says. A video posted on GitHub but not on
Docflock is not done.

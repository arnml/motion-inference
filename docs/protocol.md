# Pilot protocol

**Draft v1.** Freeze the class definitions, split and scoring rule before viewing test results. The two studies have independent scores. Begin with one volunteer testing their own movements.

## 0. Test the inverse problem in simulation

Generate simple 2D pencil motions with known endpoints. Compare a fixed orientation with a rotating pencil. Construct two different tip paths that produce the same visible endpoint by changing orientation. Use that pair to demonstrate ambiguity even with a perfect tracker.

Compare full visibility and masked observations on the same examples. Report median tip error relative to pencil length and show both plausible paths. Keep this separate from human accuracy. A synthetic win only validates the measurement procedure.

## 1. Collect a small, balanced pilot

| Study | Four prompts | What the model may see | Independent reference |
| --- | --- | --- | --- |
| Pencil | Circle, triangle, square, zigzag | Exposed pencil end with tip and page obscured | A photo of each finished shape for class verification |
| Phone | Swipe up, down, left, right | Back of the device and visible hand movement | Direction verified separately on a blank drawing canvas |

Use two sessions on different days per study, five repetitions per class per session. That gives 20 trials per session, 40 per study and 80 total. One participant supports a within-person feasibility claim only. The planner produces five shuffled blocks of four for each session. Keep each block and recording order hidden from the model.

- Use an ordinary camera on a stable support. Start with a short visibility check. Keep framing and lighting consistent across classes.
- Use identical clip lengths, a neutral starting pose and silent prompts outside the frame. Exclude audio, labels, reflections, displays and papers from the model input. Avoid real messages or accounts.
- Name clips by opaque trial ID. Store the prompt lists, answer key, reference observations and clips privately. Verify each action against the reference before analysis. Log invalid trials and their reasons. Repeat recording mistakes before scoring and retain an exclusion count.
- A finished shape verifies the class only. Measuring a real trajectory would require a synchronized reference view or digitizer.
- Use session A for development. Seal session B until the design is frozen. Never split adjacent frames of the same trial between sets.

## 2. Compare models against simple explanations

1. Score uniform guessing and a constant class. Both have 25% expected accuracy on this balanced test.
2. Check whether a still image of the starting pose or the clip duration predicts the answer. Investigate any advantage before interpreting motion scores.
3. Compare a simple motion baseline with a point tracker on exactly the same held-out trials. Keep model selection on A. Avoid fitting a large network to 20 clips.
4. Hide the moving region as a negative control. If the score stays high, check background cues, filenames and trial order.
5. For the phone, compare using known dimensions with ignoring them on matched observations. For the pencil, compare rigid translation with rotation. Treat these as exploratory comparisons.

## 3. Decide what can be claimed

Report correct / attempted, accuracy, a 95% interval, per-class confusion and exclusions per study. Count abstentions as misses and report coverage separately. A single trial changes a 20-trial score by five percentage points. Compare with shuffled labels within each balanced block. Do not pool the studies.

Advance only if the motion result exceeds the simple controls and survives a fresh recording session with a frozen method. If the controls also work, redesign the capture. If the results are inconclusive, report them. Use entirely new participants before making claims about other people.

## Compute plan

| Stage | Runtime | Output to retain privately |
| --- | --- | --- |
| 00 — Trial planning | Hosted CPU | Orders, key, seed |
| 01 — Synthetic geometry | Hosted CPU | Configuration and error plots |
| 02 — Measurement noise | Hosted CPU | RMS and P95 tables |
| 03 — Perspective | Hosted CPU | Angle and depth comparisons |
| 04 — Real phone corner tracking | Hosted CPU | Classical baseline and exclusions |
| 05 — Pretrained comparison | Hosted CPU | Paired errors and threshold counts |

Stages 00 through 05 are implemented. The [dataset comparison](phone.md) tests tracking only. The four-choice pilots above remain unrun. There are no scheduled cloud jobs. Export outputs after each stage. Publish only reviewed aggregate results and examples cleared for publication.

# Motion inference

How much of a movement can a camera recover when the contact point is hidden?

[Open the pilot planner in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/00_pilot.ipynb) · [Study protocol](docs/protocol.md) · [Evidence and datasets](docs/evidence.md)

**Status** — Synthetic geometry, phone tracking and a real pen sweep complete. The four-shape drawing pilot needs original recordings.

## Experiment 06 · Pen motion

[Results and pencil recording guide](docs/pen.md) · [Run in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/06_pen.ipynb)

## Experiments 04 and 05 · Real phone video

[Results, exclusions and data credit](docs/phone.md) · [Run in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/04_05_phone.ipynb)

![Masked phone corner benchmark](docs/phone.svg)

## Planned human pilots

| Study | Camera input | Question |
| --- | --- | --- |
| Pencil | The exposed end of a pencil, with the paper and tip hidden | Can we distinguish a circle, triangle, square and zigzag? |
| Phone | The back of a phone and the visible parts of the hands | Can we distinguish four swipe directions on a blank canvas? |

These are separate four-choice tests. Success would show evidence of movement in the view we tested. It would leave handwriting transcription and message recovery unproven.

## Experiment 03 · Camera angle and depth

[Results and explanation](docs/perspective.md) · [Run in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/03_perspective.ipynb)

![Calibrated tip error](docs/perspective.svg)

## Experiment 02 · Measurement noise

[Results and explanation](docs/noise.md) · [Run in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/02_noise.ipynb)

![Tip error by noise and spacing](docs/noise.svg)

## Start in Colab

1. Open the pilot planner using a hosted CPU runtime. The planner uses only the Python standard library. It does not read a camera, mount storage, or install packages.
2. Run the cells to generate two randomized recording orders per study and a separate private answer key. Save the files before disconnecting if you intend to use them.
3. Read the [protocol](docs/protocol.md) before recording. Keep recordings and keys outside this repository. Use only your own staged gestures or those of people who agree to participate.

The first synthetic benchmark ran on a hosted Colab CPU. Further comparisons can use a hosted GPU if needed. Colab [limits runtime lifetime and resource availability](https://research.google.com/colaboratory/faq.html). Each future experiment should record its seed, revision, split and metrics so a disconnected runtime never becomes the only copy of a result.

## Why separate the studies?

A pencil is rigid, but rotation can move the exposed end even when its tip stays still. A phone can hide several joints entirely. A good-looking reconstruction could be wrong in either case. We plan to check movement against a separate reference and report uncertainty.

## Experiment 01 · One point leaves the angle unknown

[Run on Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/01_geometry.ipynb) · [Notebook at the tested revision](https://github.com/arnml/motion-inference/blob/f4fdc67/notebooks/01_geometry.ipynb)

![The same circular tail motion fits two distinct tip paths](docs/paths.svg)

Colab results across 720 equally spaced samples of one deterministic cycle. Values are percentages of pencil length.

| Measurement | Median | Peak |
| --- | ---: | ---: |
| Fixed direction error on fixed motion | 0.000 | 0.000 |
| Fixed direction error on either rotating path | 21.173 | 29.888 |
| Error with a second visible point on path A | 0.000 | 0.000 |
| Distance between possible tips | 42.109 | 59.104 |
| Lower bound on worst-case error for this pair | 21.054 | 29.552 |

At peak separation the two directions are +0.3 and −0.3 radians. Their horizontal components agree and the vertical components differ by twice sin(0.3). Any single estimate must miss at least one tip by half that distance or more. A second exact point resolves direction in the plane. These are synthetic distances for chosen angles, with no perspective or noise.

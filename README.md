# Motion inference

How much of a movement can a camera recover when the contact point is hidden?

[Open the pilot planner in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/00_pilot.ipynb) · [Study protocol](docs/protocol.md) · [Evidence and datasets](docs/evidence.md)

**Status** — Study design and recording planner. No experimental results yet.

| Study | Camera input | Question |
| --- | --- | --- |
| Pencil | The exposed end of a pencil, with the paper and tip hidden | Can we distinguish a circle, triangle, square and zigzag? |
| Phone | The back of a phone and the visible parts of the hands | Can we distinguish four swipe directions on a blank canvas? |

These are separate four-choice tests. Success would show evidence of movement in the view we tested. It would leave handwriting transcription and message recovery unproven.

## Start in Colab

1. Open the notebook above using a hosted CPU runtime. The planner uses only the Python standard library. It does not read a camera, mount storage, or install packages.
2. Run the cells to generate two randomized recording orders per study and a separate private answer key. Save the files before disconnecting if you intend to use them.
3. Read the [protocol](docs/protocol.md) before recording. Keep recordings and keys outside this repository. Use only your own staged gestures or those of people who agree to participate.

The planned first benchmark is synthetic and CPU-only. Further comparisons can use a hosted GPU if needed. Colab [limits runtime lifetime and resource availability](https://research.google.com/colaboratory/faq.html). Each future experiment should record its seed, revision, split and metrics so a disconnected runtime never becomes the only copy of a result.

## Why separate the studies?

A pencil is rigid, but rotation can move the exposed end even when its tip stays still. A phone can hide several joints entirely. A good-looking reconstruction could be wrong in either case. We plan to check movement against a separate reference and report uncertainty.

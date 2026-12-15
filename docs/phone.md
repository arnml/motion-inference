# 04 + 05 · Real phone video

[Run the benchmark on Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/04_05_phone.ipynb) · [Source notebook](../notebooks/04_05_phone.ipynb)

![Predictions within ten pixels](phone.svg)

## What the model saw

The starting location of each corner was known. We hid corner four in both images with the same gray disk, radius 96 original pixels, fixed at its initial location. The tracker had to estimate where the corner moved ten frames later. It received a fresh initialization for each pair.

The [CTU phone sequence](https://cmp.felk.cvut.cz/cmp/demos/Tracking/linTrack/data/index.html) has 2,300 matched images and manually annotated corners. We sampled 48 evenly spaced pairs. The first pass encountered empty patches near image boundaries. We then required in-frame annotations on both images, clearance around the initial mask for the other three starting corners, and a final target inside the disk. **30 pairs qualified, 18 were excluded.** Filtering on final visibility can favor smaller movements.

## Results on a hosted Colab CPU

Distances are in original 640 × 480 image pixels. P95 is the 95th percentile. RMS gives larger misses extra weight.

| Estimate | Median | P95 | RMS | Within 10 px |
| --- | ---: | ---: | ---: | ---: |
| Keep initial location | 30.93 | 73.10 | 42.77 | 6/30 |
| 04 · OpenCV DIS | 8.24 | 56.79 | 21.07 | 19/30 |
| 05 · RAFT Small | 4.53 | 11.08 | 6.25 | 27/30 |
| Reference using three later annotations | 3.37 | 11.89 | 5.95 | 26/30 |

Both trackers estimated motion near the other three corners on the same 256 × 192 inputs. A shared affine transformation transferred those movements to the masked corner. [RAFT Small](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.optical_flow.raft_small.html) used pretrained C_T_V2 weights and beat DIS on 22 of 30 pairs. No model was trained on the sequence during this run.

The reference uses extra information. It can still miss because an affine transform only approximates perspective and annotations have uncertainty. Its score is not a strict upper bound.

## Limits

This is a short-term localization test on one video with an artificial mask. It does not test long-term drift, finger tracking, gesture classification, handwriting or text recovery. No individual trial should be treated as an independent participant. The planned human pilots remain separate.

Data credit: K. Zimmermann, J. Matas and T. Svoboda, *Tracking by an Optimal Sequence of Linear Predictors*, IEEE Transactions on Pattern Analysis and Machine Intelligence 31(4), 2009. The notebook fetches the original frames from CTU. No source footage is redistributed.

# 02 · Measuring a hidden tip with noisy points

[Run in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/02_noise.ipynb) · [Tested notebook](https://github.com/arnml/motion-inference/blob/1a433f1/notebooks/02_noise.ipynb)

![RMS error by noise and point spacing](noise.svg)

Read across each row to increase the spacing between dots. Read down to increase measurement noise. RMS is the square root of the average squared distance to the true tip. Large misses count more heavily.

At 1 px noise, moving from 20 to 80 px spacing reduced RMS error from 13.50 to 3.08 px. A small vertical displacement tilts a short line more than a long one. Extending that line to the tip magnifies the tilt.

## How large are the misses?

95% of estimates fell within these distances in pixels. Column headings give point spacing in pixels.

| Noise | 10 | 20 | 40 | 80 | 160 |
| --- | --- | --- | --- | --- | --- |
| 0 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 0.25 | 13.54 | 6.61 | 3.15 | 1.46 | 0.70 |
| 0.5 | 27.15 | 13.22 | 6.31 | 2.91 | 1.41 |
| 1 | 54.78 | 26.49 | 12.63 | 5.82 | 2.82 |
| 2 | 113.35 | 53.50 | 25.29 | 11.66 | 5.64 |
| 4 | 256.07 | 110.72 | 51.06 | 23.37 | 11.30 |

## Reproduce the result

Hosted Colab CPU, seed 2026, 100,000 independent snapshots per setting. The same random draws were reused across settings. Each coordinate of each point has independent Gaussian noise with the indicated standard deviation. The first point anchors the 200 px pencil and also contributes to its direction.

For small noise, let k equal pencil length divided by spacing. The approximate RMS error is σ × √(1 + (1 − k)² + k²). At 40 px spacing and 1 px noise that predicts √42 ≈ 6.48 px. The simulation agreed within 2% across all positive noise levels up to 2.5% of spacing. At 4 px noise and 10 px spacing the approximation predicts 110.42 px, below the observed 123.17 px.

These results assume a known length in a flat image. They exclude perspective, correlated jitter and tracking failures. No real handwriting was used.

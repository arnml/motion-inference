# 03 · Why camera angle matters

[Run in Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/03_perspective.ipynb) · [Tested revision](https://github.com/arnml/motion-inference/blob/766733d/notebooks/03_perspective.ipynb)

![Calibrated tip error](perspective.svg)

A 150 mm rod rotates in a known plane. A camera observes two dots spaced 60 mm apart. The camera aims at the center. Zero degrees means face-on. We compare two estimates using identical observations. Both know the center distance and focal length. Only the calibrated one uses the tilt.

## With 1 px noise per coordinate

All numbers are root mean square tip distances in millimeters on the plane. Smaller is better.

### Assuming a face-on view

| Distance | 0° | 30° | 45° | 60° | 75° |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.3 m | 0.92 | 9.07 | 17.19 | 29.50 | 48.48 |
| 0.6 m | 1.85 | 7.94 | 16.63 | 29.56 | 48.85 |
| 1.2 m | 3.69 | 8.31 | 16.87 | 29.85 | 49.20 |
| 2.4 m | 7.40 | 10.63 | 18.32 | 30.96 | 50.37 |

### Correcting for tilt

| Distance | 0° | 30° | 45° | 60° | 75° |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.3 m | 0.92 | 1.00 | 1.14 | 1.48 | 2.66 |
| 0.6 m | 1.85 | 2.00 | 2.26 | 2.93 | 5.23 |
| 1.2 m | 3.69 | 3.99 | 4.52 | 5.84 | 10.44 |
| 2.4 m | 7.40 | 7.99 | 9.06 | 11.70 | 21.08 |

## With perfect measurements

Assuming a face-on view still produces these errors.

| Distance | 0° | 30° | 45° | 60° | 75° |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.3 m | 0.00 | 9.02 | 17.16 | 29.48 | 48.46 |
| 0.6 m | 0.00 | 7.71 | 16.51 | 29.48 | 48.76 |
| 1.2 m | 0.00 | 7.36 | 16.36 | 29.49 | 48.84 |
| 2.4 m | 0.00 | 7.27 | 16.33 | 29.49 | 48.86 |

Correcting for known tilt gave less than one billionth of a millimeter of numerical error in every clean case.

## Why it happens

Near the center, one horizontal pixel spans roughly D / (f cos θ) millimeters. At 600 mm and a focal length of 1,000 px this is 0.6 mm face-on and 1.2 mm at 60°. This is the scale for one coordinate. The tip estimate combines errors from both dots and both axes.

The camera model includes depth changes across the tilted plane. A point X millimeters sideways has depth D + X sin θ. An unconstrained 3D point can lie anywhere along a camera ray. The known plane supplies the missing constraint here.

Colab CPU, seed 2026, 360 orientations per condition and 100 independent Gaussian noise draws per orientation. Draws are paired across settings. Distance changes while focal length stays fixed. No zoom compensation, lens distortion, calibration error or out-of-plane motion.

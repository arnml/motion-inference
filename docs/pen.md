# 06 · Real pen motion and a pencil recording guide

[Run on Colab](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/06_pen.ipynb) · [Source video and authors](https://github.com/ctsaitsao/smart-eraser)

The Smart Eraser clip by Nathaniel Nyberg and Christopher Tsai contains one nearly vertical pen sweeping sideways across newspaper. A hosted CPU decoded 229 frames at 15 fps. We measured horizontal position at 320 × 240. An estimator received only rows 0–27. The red end in rows 30–59 supplied a separate color reference. The notebook includes approximate manual marks from 30 half-second samples of the same clip.

| Prediction vs manual marks | Mean absolute error | Median | Within 5 px |
| --- | ---: | ---: | ---: |
| Keep initial position | 125.90 px | 124.00 px | 1/30 |
| Center of visible shaft | 2.17 px | 1.00 px | 27/30 |
| Extend estimated shaft angle | 3.89 px | 2.29 px | 19/30 |

The red reference differed from the manual marks by 0.38 px on average. Across all 229 frames the shaft center was within five pixels of that reference 191 times, versus 142 for the angle estimate. The approximate marks, fixed crop and thresholds are specific to this clip. Adjacent frames are correlated. The end moves mostly sideways, so this cannot establish drawing recognition or tip contact accuracy.

## Pencil pilot · two private recordings

![One full frame with separate input and reference areas](pencil.svg)

1. Use a fixed phone in landscape, 1080p at 30 fps or 60 fps in good light. Film from across the desk at a shallow downward angle. Use plain paper, a long pencil with a contrasting eraser and a plain background. Keep the full pencil, hand and page in the original. No physical cover is needed.
2. Test a 10-second clip drawing a circle and triangle. Pause at both extremes. A single horizontal crop should isolate the upper shaft and eraser throughout, with the page, fingers and tip below it. Adjust the camera if needed. Keep the test separate.
3. Use the pencil sheets from the [planner](https://colab.research.google.com/github/arnml/motion-inference/blob/main/notebooks/00_pilot.ipynb). Record 20 trials on each of two days, five per shape per day. Keep the prompt list off camera. Use a fresh blank area in the same spot each time by shifting the paper between trials.
4. Use one continuous recording per day. For each trial hold still one second, draw a single 4–5 cm shape in about three seconds, then hold still one second. Lift the pencil clearly between trials. Leave extra setup time as needed. Do not say the shape. Use a circle, triangle, square or a zigzag with three peaks. Log any mistakes by trial number.
5. Save original files as lapis_A.mp4 and lapis_B.mp4 in the ignored data/pencil/ folder. Keep the original frame rate. No edits, overlays, music or public uploads. Record any alternate file extension in your notes. A second overhead camera is optional for detailed trajectory measurement.
6. Derive a fixed upper strip before scoring. Use only that strip for classification. Keep the full frame private for label checks. Develop on A, freeze the method, then score B once against 25% chance. Report failed trials and controls. A single writer supports only a personal pilot.

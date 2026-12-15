# Evidence and data gaps

## What prior studies establish

- [Huang and Shin, HW-Spy, CCS 2025](https://rtcl.eecs.umich.edu/rtclweb/assets/publications/2025/ccs25-huang.pdf) studied 20 participants writing with pens. The reported 79.5% for unseen writers is for separately written uppercase English letters. It is not a sentence score. We have not verified a public release of their paired videos.
- [Beware, Your Hands Reveal Your Secrets!, CCS 2014](https://doi.org/10.1145/2660267.2660360) examined a constrained numeric task. It provides no benchmark for everyday two-thumb messaging.
- [Yang et al., USENIX Security 2023](https://people.cs.uchicago.edu/~ravenben/publications/pdf/keystroke-usenix23.pdf) explicitly discuss how a handheld phone can block the fingertips. Results for visible keyboards cannot be assumed for a camera facing the back of a phone.

## What we can reuse

| Source | Useful observation | Missing evidence |
| --- | --- | --- |
| [DigiLeTs](https://github.com/CognitiveModeling/DigiLeTs) | Tablet-recorded character trajectories | Simultaneous external pencil footage |
| [Quick, Draw!](https://github.com/googlecreativelab/quickdraw-dataset) | Drawing strokes with timing | How a physical pencil moves in a hand |
| [Aalto, How We Type Mobile](https://userinterfaces.aalto.fi/how-we-type-mobile/) | Finger motion and typing logs | What the opposing camera can see |
| [SHOW3D](https://huggingface.co/datasets/facebook/show3d-dataset) | Calibrated views with 3D hand and object annotations | The exact four gestures in our camera setup. The release is CC BY-NC 4.0 |
| [HOT3D](https://facebookresearch.github.io/hot3d/) | Multi-view egocentric hand-object footage | Our external viewpoint. Separate dataset terms apply |

Start with synthetic examples and original footage. No third-party data is included. Check usage terms before reusing any assets in public material.

## Candidate comparisons

[CoTracker3](https://openaccess.thecvf.com/content/ICCV2025/papers/Karaev_CoTracker3_Simpler_and_Better_Point_Tracking_by_Pseudo-Labelling_Real_Videos_ICCV_2025_paper.pdf) studies point tracking. [WiLoR](https://openaccess.thecvf.com/content/CVPR2025/papers/Potamias_WiLoR_End-to-end_3D_Hand_Localization_and_Reconstruction_in-the-wild_CVPR_2025_paper.pdf) estimates hand geometry. [MagicHOI](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_MagicHOI_Leveraging_3D_Priors_for_Accurate_Hand-object_Reconstruction_from_Short_ICCV_2025_paper.pdf) studies partially visible hands and objects. A plausible hidden pose is a hypothesis to check independently.

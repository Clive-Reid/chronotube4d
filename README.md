# ChronoTube-4D: Ray Localization and Pre-Selection Ranking for Sparse Multi-Camera 3D Detection

**Xiehe Huang, Jian Qin\*, Feng Ding, Donghao Zhang, Shan Tian**  
DeepWay  
\*Corresponding author (`qinjian@deepway.ai`)

- **Paper PDF (Main Paper + Supplementary Material):** [`docs/paper/ChronoTube-4D.pdf`](docs/paper/ChronoTube-4D.pdf)
- **LaTeX Source:** [`docs/paper/`](docs/paper/)

## Overview

A multi-camera detector can localize a vehicle accurately and still discard that estimate in favor of a higher-scoring duplicate along the same viewing ray. **ChronoTube-4D** is an online sparse multi-camera 3D detector and tracker that operates without future sweeps or dense 3D voxel grids:

- **Ray-based query seeding and refinement:** Initializes sparse 3D proposals by combining focal-length-adjusted surface depth with predicted surface-to-center thickness, preserves directed box heading under planar rotations, compensates for per-camera exposure timing, and refines depth in horizontal meters using seven cross-view samples along horizontally normalized rays.
- **Pre-selection competitive ranking and Gaussian visibility:** Compares neighboring candidates across four matching radii before admitting the top 300 query-class pairs, and reorders retained detections with localization quality and sparse 3D Gaussian front-transmittance cues.
- **Track priority and detector-managed identities:** Prioritizes established tracks over nearby proposals, coasts temporarily occluded trajectories, and transfers track IDs across query slots without an external tracker.

## Highlights

- **Controlled fixed-candidate ranking (`nuScenes val`):** Enabling the 0.0234 GMACs neural match score on identical cached 3D boxes raises mAP from `48.76` to `49.86` (`+1.10` mAP, with `+3.86` AP on pedestrians); adding post-hoc tree calibration further reaches `50.99` mAP.
- **Efficiency and scaling:** Single-pass `Raw` inference with YOLO26l at `256x704` reaches `50.48` mAP / `60.47` NDS at `158.3` GMACs per six-camera sweep on `nuScenes val`. With ViT-L trained on the 700 training scenes (without tree calibration), single-pass `Raw` reaches `59.46` mAP / `66.43` NDS on the `nuScenes` test server (`62.83` mAP / `68.08` NDS under the separate 850-scene two-stream protocol).
- **Online tracking and 250 m transfer:** Reaches `60.14` AMOTA on `nuScenes val` using detector-managed IDs without an external tracker, and transfers in single-pass `Raw` mode to `Argoverse 2` (`0-150 m`, `27.6` mAP) and `TruckDrive` (`0-250 m`, `33.29` mAP).

## Code & Pretrained Models

Source code, training/evaluation configurations, and pretrained checkpoints will be released in this repository.

## Citation

```bibtex
@article{huang2026chronotube4d,
  title={ChronoTube-4D: Ray Localization and Pre-Selection Ranking for Sparse Multi-Camera 3D Detection},
  author={Huang, Xiehe and Qin, Jian and Ding, Feng and Zhang, Donghao and Tian, Shan},
  year={2026}
}
```

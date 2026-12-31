# POSE_OneStage_PETR

**PAI-SG Phase 11 `PETR (pose estimation)` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| PETR (pose estimation) | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.978 | 8 / 8 |

## Method

Pose proposals from encoder tokens, pose decoder, joint decoder, set matching. Not the multi-view 3D detector of the same name. Reference: the mean pose placed on the TRUE centre and height of every figure (information the model does not get); minimum = reference + 0.10, fixed before the runs.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Shi et al., End-to-end multi-person pose estimation with transformers, CVPR 2022

## Results

Data: synthetic articulated figures drawn on textured background (no human images); 512 fixed test images with 1-3 figures (128x192).

Value: joint F1: joints within 10 % of the figure height, figures matched one to one, extra figures count as errors.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_petr` | 0.978 | 0.672 | 0.772 | 2.438 -> 0.386 | pass |
| 778 | `pp_petr_s778` | 0.968 | 0.671 | 0.771 | 2.454 -> 0.438 | pass |
| 779 | `pp_petr_s779` | 0.947 | 0.673 | 0.773 | 2.411 -> 0.550 | pass |
| 780 | `pp_petr_s780` | 0.971 | 0.671 | 0.771 | 2.583 -> 0.402 | pass |
| 781 | `pp_petr_s781` | 0.948 | 0.674 | 0.774 | 2.396 -> 0.568 | pass |
| 782 | `pp_petr_s782` | 0.917 | 0.672 | 0.772 | 2.738 -> 0.615 | pass |
| 783 | `pp_petr_s783` | 0.977 | 0.673 | 0.773 | 2.432 -> 0.381 | pass |
| 784 | `pp_petr_s784` | 0.949 | 0.672 | 0.772 | 2.436 -> 0.484 | pass |

All 8 finished seeds: mean 0.957, range 0.917 - 0.978 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 3035477 |
| bs | 16 |
| simple_reference | 0.6718 |
| train_min | 9.9 |
| peak_vram_gb | 1.1 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_petr_model.pth` (12.2 MB), SHA-256 `45952f6b469517a23033e19e1187bcb191f1c7e071b2bced3c402139065aad03`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model petr --name pp_petr
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.

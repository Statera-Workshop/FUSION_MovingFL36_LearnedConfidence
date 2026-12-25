# FUSION_MovingFL36_LearnedConfidence

**Phase 2 item `Learned_Sensor_Confidence` - S-verification (works + converges on simple data) on Moving-FL36 frames with a camera and an occupancy sensor**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| Learned_Sensor_Confidence | M02 state_spatial.sensor_alignment_fusion | supervised | from_scratch | pass | 1.000 mean over 12 seeds (range 1.000 - 1.000) |

## Method

Camera (64 x 64 frame) and occupancy sensor (16 x 16 grid) observe the same scene; per sample each sensor is corrupted with p 0.4 (camera: noise s 0.6 + half the frame erased; occupancy: 30 % cell flips + 1-cell shift). Each sensor branch predicts the 16 x 16 object occupancy and a confidence head regresses log(BCE + 0.01) of its own prediction. Value = the lower of the two AUROCs of the confidence for detecting the corrupted sensor (minimum 0.7). v2 reached the same AUROC but its loss settled inside the first 10 % of a 20-minute budget, so the loss-drop rule failed; v3 uses 3,000 steps so the descent is visible.

Paper: heteroscedastic / learned confidence, e.g. Kendall & Gal, What Uncertainties Do We Need (arXiv:1703.04977)

## Results (Moving-FL36 glyph frames (2,000 train glyphs / 600 test glyphs); 500 test frames)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| w3v3_sensconf | 777 | pass | auroc_corrupt_sensor_min | 1.000 | 0.527 -> 0.273 | 0.03 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s778 | 778 | pass | auroc_corrupt_sensor_min | 1.000 | 0.514 -> 0.277 | 0.03 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s779 | 779 | pass | auroc_corrupt_sensor_min | 1.000 | 0.537 -> 0.271 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s780 | 780 | pass | auroc_corrupt_sensor_min | 1.000 | 0.542 -> 0.275 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s781 | 781 | pass | auroc_corrupt_sensor_min | 1.000 | 0.567 -> 0.277 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s782 | 782 | pass | auroc_corrupt_sensor_min | 1.000 | 0.553 -> 0.281 | 0.03 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s783 | 783 | pass | auroc_corrupt_sensor_min | 1.000 | 0.569 -> 0.278 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s784 | 784 | pass | auroc_corrupt_sensor_min | 1.000 | 0.535 -> 0.274 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s785 | 785 | pass | auroc_corrupt_sensor_min | 1.000 | 0.528 -> 0.277 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s786 | 786 | pass | auroc_corrupt_sensor_min | 1.000 | 0.527 -> 0.269 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s787 | 787 | pass | auroc_corrupt_sensor_min | 1.000 | 0.537 -> 0.277 | 0.02 | steps=3000, peak_vram_gb=0.050 |
| w3v3_sensconf_s788 | 788 | pass | auroc_corrupt_sensor_min | 1.000 | 0.532 -> 0.274 | 0.02 | steps=3000, peak_vram_gb=0.050 |

Reference - v2: time budget (converged inside the first 10 %):

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| w3v2_sensconf | 777 | fail(not_converging) | auroc_corrupt_sensor_min | 1.000 | 0.304 -> 0.249 | 0.33 | steps=41410, peak_vram_gb=0.050 |
| w3v2_sensconf_s778 | 778 | fail(not_converging) | auroc_corrupt_sensor_min | 1.000 | 0.306 -> 0.249 | 0.33 | steps=41950, peak_vram_gb=0.050 |
| w3v2_sensconf_s779 | 779 | fail(not_converging) | auroc_corrupt_sensor_min | 0.997 | 0.301 -> 0.248 | 0.33 | steps=48084, peak_vram_gb=0.050 |
| w3v2_sensconf_s780 | 780 | fail(not_converging) | auroc_corrupt_sensor_min | 1.000 | 0.303 -> 0.249 | 0.33 | steps=47011, peak_vram_gb=0.050 |

Reference - v1: unbounded log-BCE target:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| w3_sensconf | 777 | pass | auroc_corrupt_sensor_min | 1.000 | 0.596 -> 0.381 | 0.33 | steps=47712, peak_vram_gb=0.050 |
| w3_sensconf_s778 | 778 | pass | auroc_corrupt_sensor_min | 1.000 | 0.560 -> 0.366 | 0.33 | steps=45701, peak_vram_gb=0.050 |
| w3_sensconf_s779 | 779 | pass | auroc_corrupt_sensor_min | 1.000 | 0.609 -> 0.366 | 0.33 | steps=44508, peak_vram_gb=0.050 |
| w3_sensconf_s780 | 780 | fail(not_converging) | auroc_corrupt_sensor_min | 0.139 | 0.546 -> 0.917 | 0.33 | steps=48343, peak_vram_gb=0.050 |
| w3_sensconf_s781 | 781 | pass | auroc_corrupt_sensor_min | 1.000 | 0.647 -> 0.348 | 0.33 | steps=44920, peak_vram_gb=0.050 |
| w3_sensconf_s782 | 782 | fail(not_converging) | auroc_corrupt_sensor_min | 1.000 | 0.310 -> 0.249 | 0.33 | steps=41919, peak_vram_gb=0.050 |
| w3_sensconf_s783 | 783 | fail(not_converging) | auroc_corrupt_sensor_min | 1.000 | 0.309 -> 0.251 | 0.33 | steps=41311, peak_vram_gb=0.050 |
| w3_sensconf_s784 | 784 | fail(not_converging) | auroc_corrupt_sensor_min | 1.000 | 0.304 -> 0.249 | 0.33 | steps=47072, peak_vram_gb=0.050 |

## Known failures - challengers welcome

These runs of this repository did not pass the S rule. They are kept as they are: no tuning was done after the failure. The mean in the Status table uses the passing runs only, so read it together with this table. The verdict, the reason and the full logs (`results/<run>/result.json`, `loss.jsonl`) are published so that the failure can be checked.

| run | seed | S verdict | reason / value |
|---|---|---|---|
| w3v2_sensconf | 777 | fail(not_converging) | last10/first10=0.818 > 0.8 |
| w3v2_sensconf_s778 | 778 | fail(not_converging) | last10/first10=0.813 > 0.8 |
| w3v2_sensconf_s779 | 779 | fail(not_converging) | last10/first10=0.825 > 0.8 |
| w3v2_sensconf_s780 | 780 | fail(not_converging) | last10/first10=0.823 > 0.8 |
| w3_sensconf_s780 | 780 | fail(not_converging) | last10/first10=1.681 > 0.8 |
| w3_sensconf_s782 | 782 | fail(not_converging) | last10/first10=0.803 > 0.8 |
| w3_sensconf_s783 | 783 | fail(not_converging) | last10/first10=0.810 > 0.8 |
| w3_sensconf_s784 | 784 | fail(not_converging) | last10/first10=0.819 > 0.8 |

**Looking for challengers.** If you can make this method converge or pass on the same data and budget - a fix, a better setting, a bug report in `code/` - please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files. The S rule above is the bar; a run that meets it will be added to this table with credit.

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| w3v3_sensconf_model.pth | w3v3_sensconf | `f7fbd458cfb2a399e4b9dbafdc24a6dcd0a31c1ce8870e5515999c97e3ee22f3` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code
python p2_w3.py --method sensconf --name w3v3_sensconf --steps 3000
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. The FL36 generator comes from the OD repository cloned above; the other data are named in the Results heading.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.

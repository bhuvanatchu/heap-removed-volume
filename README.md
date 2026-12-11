# Removed-Volume Estimation of Granular Heaps From Two Handheld Videos

Code and results for the article:

> B. Bhuvanavathi, T. Kamaleshwar and G. R. Kanagachidambaresan, "Removed-Volume Estimation of Granular Heaps From Two Handheld Videos by Joint Structure-From-Motion," manuscript under review.

The method takes two handheld smartphone videos of a heap, one **before** and one **after** material is removed, and returns the **percentage of the heap that was removed**. Both videos are reconstructed in **one** structure-from-motion model, so they share one scale and the scale cancels in the ratio. No scale bar, markers or LiDAR are needed.

## Contents

| File | Content |
|---|---|
| `heap_volume_kaggle.ipynb` | **The only file you need.** It contains the method, the established methods M1–M4 and the synthetic scenes, and runs on Kaggle |
| `heap_volume_review_diagnostics.ipynb` | Optional: the same notebook with extra diagnostics added for the review (yard pairs T2–T4 with a heap-centered footprint and a larger heap search radius; common points on lowered surface; ICP fitness and RMSE of M1). Add the yard or the rice datasets. The frozen estimates are unchanged |

**Note on numbering.** The table and figure numbers printed by the notebooks refer to an earlier draft of the article. The notebooks are kept exactly as they were run. In the article, the notebook's "Table 4" (rice, container-count reference) is Table 6, "Table 7, Figure 11" (comparison with established methods) is Table 9 and Fig. 9, "Table 8 rows" (rice accuracy) is part of Table 11, and "Table 9 rows" (chain consistency) is part of Table 12.

The videos, the Kaggle outputs reported in the article and the scripts that rebuild its tables and figures are archived on Zenodo (see **Data** below).

## Quick start: run on any two videos of a heap

1. Put the two videos in one folder with any name, for example `site/before.mp4` and `site/after.mp4`, and upload the folder to Kaggle as a dataset.
2. On Kaggle: **File → Import notebook** → `heap_volume_kaggle.ipynb`.
3. Right-hand panel: Accelerator **None (CPU)**, Internet **On**, **Add Input** → your dataset.
4. **Save Version → Save & Run All (Commit)**. Nothing needs to be changed: the notebook finds the videos itself (`RUN = 'auto'`).
5. After about 20–55 min, download `own_outputs.zip` from the **Output** tab. It contains the removed percentage, the figures (point labels, change map) and the comparison with M1–M4.

Optional: if you know the true removed percentage, write it in section 3, e.g. `OWN_PAIR_TRUTH_PCT = {'site': 20}`, and the error is reported as well.

**Photos instead of videos:** put the photos of each walk around the heap in two sub-folders, `before/` and `after/` (at least 40 photos each, taken in order while walking around the heap), for example `heap70/before/` and `heap70/after/`, or in two folders whose names end in `before` and `after`, for example `heap70before/` and `heap70after/`. The notebook turns each set into a video and runs the same method.

**File names:** one file name should contain `before` (e.g. `before.mp4`, `heap_before.mov`). Numbered files (`trial1.mp4`, `trial2.mp4`, …) also work; then all stages are paired in order. Several folders, each with a before and an after video, are run as separate pairs.

**Quality check:** at the end the notebook prints a verdict for every pair (`OK`, `CHECK` or `UNRELIABLE`, saved in `quality_check.csv`). `UNRELIABLE` means the videos do not meet the capture conditions (e.g. the surroundings changed, too few points are seen in both videos, or the wrong group was selected as the heap); do not use that percentage and re-film the pair.

**For good results:** walk one full circle around the heap at a roughly constant distance, keep the heap in the middle of the picture, keep the surroundings unchanged and nothing touching the heap, and film both videos close in time.

## Reproducing the article

Unzip the article's video files (from Zenodo) and add the folders as Kaggle datasets, keeping their names. With `RUN = 'auto'` the notebook detects which dataset was added; you can also set `RUN` in section 3:

| `RUN =` | What it runs | Dataset folder(s) | Time |
|---|---|---|---|
| `'synthetic'` | 10 rendered scenes with exact volumes, ablations, sensitivity, M1–M4 | none | about 1.5–2 h |
| `'rice'` | rice heap (container-measured removals), 9 pairs, and M1–M4 | `rice_brown` | about 5–7 h |
| `'sand'` | sand in a brick ring, 9 pairs, and M1–M4 | `wet_sand` | about 5–7 h |
| `'field'` | yard heap T2–T4 (loader) and campus heap T1, and M1–M4 | `trlal2`, `trail3`, `trail4` (campus T1: `trial1`, run as own data) | about 3–4 h |
| `'own'` | your own videos | any other folder name | about 20–55 min per pair |

Kaggle allows 12 h per session, so run one dataset per session. The output is `<RUN>_outputs.zip`.

## For reviewers: quick check

1. **8-minute run, no data needed:** on Kaggle, import the notebook, add no data, set `ONLY = ['S4']` in section 3, and click Run All. Scene S4 (20% removed) should give about 20.0%.
2. **Any two videos of a heap:** follow the Quick start above.
3. **Reported results:** the Kaggle outputs of every pair and the scripts that rebuild all tables and figures are in the supplementary material of the submission and on Zenodo.

## Data

The rice, sand and field videos and the reference amount for every stage (`reference_amounts.csv`) are archived on Zenodo: **https://doi.org/10.5281/zenodo.24753068**.

| Series | Folder | Videos | Reference |
|---|---|---|---|
| Rice (indoors) | `rice_brown` | full, 1–5 kg removed | container count (0.25 kg per fill, calibrated by weighing 1 kg) |
| Sand in a brick ring | `wet_sand` | trial1–trial6 (0–5 of 10 buckets removed) | bucket count |
| Yard heap T2, T3, T4 | `trlal2`, `trail3`, `trail4` | before / after (stages A → B → C) | loader front-bucket loads |
| Campus heap T1 | `trial1` | before / after (20 days apart) | visual estimate (cft) |
| Blind field heap (filmed after the method was frozen) | `scale-sand` | before / after (2 of 20 heaped pans removed) | pan count: 10% |

## Requirements

Kaggle CPU session (the notebook installs pycolmap 4.2.1 and Open3D 0.20 itself). To run elsewhere: Python 3.10+, pycolmap 4.2.1, Open3D 0.20, NumPy, SciPy, scikit-learn, OpenCV, pandas, matplotlib.

## License

Code: MIT License. Results and data: CC BY 4.0.

## Citation

If you use this code, please cite the article above (citation details will be added after publication).

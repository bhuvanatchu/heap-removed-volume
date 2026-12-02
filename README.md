# Removed-Volume Estimation of Granular Heaps From Two Handheld Videos

Code and results for the article:

> B. Bhuvanavathi, T. Kamaleshwar and G. R. Kanagachidambaresan, "Removed-Volume Estimation of Granular Heaps From Two Handheld Videos by Joint Structure-From-Motion," submitted to *IEEE Access*.

The method takes two handheld smartphone videos of a heap, one **before** and one **after** material is removed, and returns the **percentage of the heap that was removed**. Both videos are reconstructed in **one** structure-from-motion model, so they share one scale and the scale cancels in the ratio. No scale bar, markers or LiDAR are needed.

## Contents

| File / folder | Content |
|---|---|
| `heap_volume_kaggle.ipynb` | **The only notebook you need.** It contains the method, the established methods M1–M4 and the synthetic scenes, and runs on Kaggle |
| `analysis/` | Scripts that rebuild the tables and figures of the article from the Kaggle outputs |
| `results/kaggle_outputs/` | The outputs of the Kaggle runs reported in the article (synthetic, rice, sand, field) |
| `results/tables/` | The combined tables and statistics used in the article |

The videos are archived separately (see **Data** below).

## Quick start: run on any two videos of a heap

1. Put the two videos in one folder with any name, for example `site/before.mp4` and `site/after.mp4`, and upload the folder to Kaggle as a dataset.
2. On Kaggle: **File → Import notebook** → `heap_volume_kaggle.ipynb`.
3. Right-hand panel: Accelerator **None (CPU)**, Internet **On**, **Add Input** → your dataset.
4. **Save Version → Save & Run All (Commit)**. Nothing needs to be changed: the notebook finds the videos itself (`RUN = 'auto'`).
5. After about 20–55 min, download `own_outputs.zip` from the **Output** tab. It contains the removed percentage, the figures (point labels, change map) and the comparison with M1–M4.

Optional: if you know the true removed percentage, write it in section 3, e.g. `OWN_PAIR_TRUTH_PCT = {'site': 20}`, and the error is reported as well.

**File names:** one file name should contain `before` (e.g. `before.mp4`, `heap_before.mov`). Numbered files (`trial1.mp4`, `trial2.mp4`, …) also work; then all stages are paired in order. Several folders, each with a before and an after video, are run as separate pairs.

**Quality check:** at the end the notebook prints a verdict for every pair (`OK`, `CHECK` or `UNRELIABLE`, saved in `quality_check.csv`). `UNRELIABLE` means the videos do not meet the capture conditions (e.g. the surroundings changed, too few points are seen in both videos, or the wrong group was selected as the heap); do not use that percentage and re-film the pair.

**For good results:** walk one full circle around the heap at a roughly constant distance, keep the heap in the middle of the picture, keep the surroundings unchanged and nothing touching the heap, and film both videos close in time.

## Reproducing the article

Add the article's video folders (from Zenodo) as Kaggle datasets, keeping their names. With `RUN = 'auto'` the notebook detects which dataset was added; you can also set `RUN` in section 3:

| `RUN =` | What it runs | Dataset folder(s) | Time |
|---|---|---|---|
| `'synthetic'` | 10 rendered scenes with exact volumes, ablations, sensitivity, M1–M4 | none | about 1.5–2 h |
| `'rice'` | weighed rice heap, 9 pairs, and M1–M4 | `rice-brown` | about 5–7 h |
| `'sand'` | sand in a brick ring, 9 pairs, and M1–M4 | `wet-sand` | about 5–7 h |
| `'field'` | yard heap T2–T4 (JCB) and campus heap T1, and M1–M4 | `trail2-correct-data`, `d3-trail3`, `trail4-new`, `dataset-sand` | about 3–4 h |
| `'own'` | your own videos | any other folder name | about 20–55 min per pair |

Kaggle allows 12 h per session, so run one dataset per session. The output is `<RUN>_outputs.zip`.

## For reviewers: quick check

1. **No running needed (about 10 s, any computer):** every number in the article is in `results/`. This rebuilds all tables and figures:
   ```bash
   pip install numpy pandas scipy matplotlib
   python analysis/make_tables_figures.py results/kaggle_outputs out
   python analysis/derived_analyses.py out
   python analysis/draw_figure1.py
   ```
2. **8-minute run, no data needed:** on Kaggle, import the notebook, add no data, set `ONLY = ['S4']` in section 3, and click Run All. Scene S4 (20% removed) should give about 20.0%.
3. **Any two videos of a heap:** follow the Quick start above.

## Data

The rice, sand and field videos and the reference amount for every stage (`reference_amounts.csv`) are archived on Zenodo: **[DOI to be added]**.

| Series | Folder | Videos | Reference |
|---|---|---|---|
| Rice (indoors) | `rice-brown` | full, 1–5 kg removed | weighed |
| Sand in a brick ring | `wet-sand` | trial1–trial6 (0–5 of 10 buckets removed) | bucket count |
| Yard heap T2, T3, T4 | `trail2-correct-data`, `d3-trail3`, `trail4-new` | before / after (stages A → B → C) | JCB front-bucket loads |
| Campus heap T1 | `dataset-sand` | before / after (20 days apart) | visual estimate (cft) |

## Requirements

Kaggle CPU session (the notebook installs pycolmap 4.2.1 and Open3D 0.20 itself). To run elsewhere: Python 3.10+, pycolmap 4.2.1, Open3D 0.20, NumPy, SciPy, scikit-learn, OpenCV, pandas, matplotlib.

## License

Code: MIT License (see `LICENSE`). Results and data: CC BY 4.0.

## Citation

If you use this code, please cite the article above (citation details will be added after publication).

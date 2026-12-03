# Dataset: handheld before/after videos of granular heaps

Videos and reference amounts for the article "Removed-Volume Estimation of Granular Heaps From Two Handheld Videos by Joint Structure-From-Motion" (B. Bhuvanavathi, T. Kamaleshwar, G. R. Kanagachidambaresan; submitted to IEEE Access).

DOI: https://doi.org/10.5281/zenodo.24753068

Code: https://github.com/bhuvanatchu/heap-removed-volume

## Files

| File | Content | Reference |
|---|---|---|
| `rice_brown.zip` | weighed rice heap indoors: `full.mov`, `1kg_removed.mov` … `5kg_removed.mov` (10 kg heap) | weighed |
| `wet_sand.zip` | sand in a brick ring: `trial1.mov` … `trial6.mov` (10 buckets; 0–5 removed) | bucket count |
| `trial1.zip` | campus heap at a university construction site: `before.mp4`, `after.mp4` (20 days apart) | visual estimate, about 40 of 200 cft |
| `trlal2.zip` | yard heap, stage A → B: `before.mp4`, `after.mp4` | 1 of 5 JCB front-bucket loads (20%) |
| `trail3.zip` | yard heap, stage B → C: `before.mp4`, `after.mp4` | 1 of 4 loads (25%) |
| `trail4.zip` | yard heap, stage A → C: `before.mp4`, `after.mp4` | 2 of 5 loads (40%) |

`reference_amounts.csv` gives, for every video, the reference amount, the true removed percentage from the first video of the folder, the recording time (UTC), the length, the number of frames and the resolution. All videos were filmed with a handheld smartphone, walking one circle around the heap.

## Using the videos with the notebook

The notebook `heap_volume_kaggle.ipynb` (GitHub link above) runs on Kaggle:

1. Unzip a file and upload the folder to Kaggle as a dataset (keep the folder name).
2. Import the notebook, add the dataset, and click **Run All**. The notebook recognizes `rice_brown`, `wet_sand`, `trlal2`, `trail3` and `trail4` and uses the reference values above. `trial1` (campus heap) is run as your own data; to see its error, set `OWN_PAIR_TRUTH_PCT = {'trial1': 20}` in section 3.

**Any two videos make one pair.** You can also take any two videos of the same heap, for example two stages of the rice series, put them in a new folder and rename them `before.mp4` (or `.mov`) and `after.mp4`. The notebook then treats the folder as one before/after pair and reports the removed percentage. To get the error as well, write the true removed percentage in section 3 of the notebook, e.g. `OWN_PAIR_TRUTH_PCT = {'my-pair': 20}`.

`code_and_data_supplement.zip` holds the Kaggle outputs of every pair reported in the article and the scripts that rebuild its tables and figures.


## License
CC BY 4.0

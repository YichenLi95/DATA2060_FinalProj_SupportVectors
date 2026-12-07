# Concrete Compressive Strength dataset

Creator: I-Cheng Yeh. Host: UCI Machine Learning Repository.
Citation: Yeh, I. (1998) Concrete Compressive Strength [Dataset].
DOI: https://doi.org/10.24432/C5PK67
Dataset page: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
Download: https://archive.ics.uci.edu/static/public/165/data.csv
Accessed: 18 November 2026.
License: Creative Commons Attribution 4.0 International (CC BY 4.0).
License URL: https://creativecommons.org/licenses/by/4.0/

The CSV is an unmodified snapshot downloaded directly from UCI: 1,030 rows,
eight numerical inputs, one continuous target, and no missing cells.
Ingredient quantities are kg/m^3; age is days; target strength is MPa.
SHA-256: 8d4b15b6fc68cd932d745cbd663d5ceae66dd54422e99c1e4865f2936ab7e2af

Processing, in memory only: remove 25 fully duplicated rows; retain 1,005.
Split recipe groups by the first seven ingredient columns, excluding age
and target, with GroupShuffleSplit(test_size=0.2, random_state=42).
This gives 800 training rows (341 groups) and 205 test rows (86 groups).
Fit feature and target scalers on training data only.
See [the final project notebook](../src/final_project.ipynb) for runnable code and results.

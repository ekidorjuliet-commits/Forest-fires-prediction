# Forest-fires-prediction

Predicting how large forest fires are, and which fires are big, using regression and classification.

## Business problem
As a junior data scientist at a forestry company, the goal is to understand what affects fire size, build models that predict burned area and big fires, and recommend ways to reduce damage.

## Dataset
UCI Forest Fires dataset: 517 rows and 13 columns (513 after removing 4 duplicates).
- Location: `X`, `Y`
- Time: `month`, `day`
- Fire indices: `FFMC`, `DMC`, `DC`, `ISI`
- Weather: `temp`, `RH`, `wind`, `rain`
- Target: `area` (burned area)

The data files (`forestfires.csv` and `forestfires.names`) are in the main folder, next to the notebook.

## Method (CRISP-DM)
1. Business Understanding
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Data Preprocessing (log1p target, one-hot encoding, 80/20 split, scaling)
6. Regression Modeling (baseline, temp² term, diagnostics, Ridge and Lasso)
7. Classification (Logistic Regression: big vs small fire)
8. Evaluation and Conclusions

## Key results
- About half of the fires (244 of 513) burned 0 ha, and a few burned hundreds of hectares.
- August and September have most of the fires.
- Features are weak predictors. Regression test R² is about 0.04 to 0.06 for every model.
- Ridge and Lasso did not improve results much.
- Logistic regression (big vs small fire): accuracy about 0.55, F1 about 0.56.

## Recommendations
- Focus preparation on August and September.
- Raise alerts on hot, dry days.
- Do not rely on this model alone to place resources.
- Collect richer data (vegetation, elevation, distance to towns).

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `Project.ipynb` in Jupyter and run all cells.

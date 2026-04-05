# IMDb Top 1000 Regression Analysis

This repository contains a Jupyter notebook project that analyzes the IMDb Top 1000 Movies dataset, builds a simple content-based recommendation system, and trains regression models to predict movie popularity.

The notebook pulls the dataset directly from:
[IMDb Top 1000 CSV](https://raw.githubusercontent.com/krishna-koly/IMDB_TOP_1000/refs/heads/main/imdb_top_1000.csv)

## Project Highlights

- Cleans and prepares the IMDb Top 1000 dataset
- Fixes data types for `Released_Year`, `Runtime`, and `Gross`
- Fills missing values in `Released_Year`, `Meta_score`, `Gross`, and `Certificate`
- Normalizes numeric columns with `StandardScaler` and `MinMaxScaler`
- One-hot encodes categorical features such as `Certificate` and `Primary_Genre`
- Engineers new features:
  - `Movie_Age`
  - `Votes_per_Year`
  - `Revenue_per_Vote`
- Visualizes rating, runtime, genre, revenue, and horror-movie trends
- Builds a content-based movie recommendation system using cosine similarity
- Trains regression models to predict `No_of_Votes`

## Modeling Summary

The regression target is `No_of_Votes`.

Selected predictor features:

- `Runtime`
- `IMDB_Rating`
- `Meta_score`
- `Gross`
- `Movie_Age`

Saved notebook results:

| Model | RMSE | MAE | R2 |
| --- | ---: | ---: | ---: |
| Linear Regression | 0.5881 | 0.4438 | 0.6404 |
| Decision Tree Regressor | 0.5263 | 0.3571 | 0.7120 |
| Random Forest Regressor | 0.5115 | 0.3445 | 0.7279 |
| Averaged Ensemble | 0.4899 | 0.3505 | 0.7505 |

5-fold cross-validation for the Random Forest model produced an average RMSE of `0.5837`.

## Recommendation Example

The notebook also includes a simple similarity-based recommender.  
For `"The Dark Knight"`, the saved output recommends:

- `Star Wars: Episode V - The Empire Strikes Back`
- `Avatar`
- `The Lord of the Rings: The Two Towers`
- `Ford v Ferrari`
- `Mission: Impossible - Fallout`

## Repository Structure

- `machineLearning-study.ipynb`: main notebook with preprocessing, visual analysis, recommendation logic, and regression modeling
- `H1.ipynb`: currently an identical copy of `machineLearning-study.ipynb`
- `.gitignore`: excludes local environment and notebook cache files

## How To Run

1. Create and activate a Python virtual environment.
2. Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open the notebook:

```bash
jupyter notebook
```

4. Run `machineLearning-study.ipynb`.

No local dataset file is required because the notebook downloads the CSV from the linked source.

## Notes

- The notebook outputs are already saved, so the charts and model results are visible directly on GitHub.
- The current analysis uses a manually chosen feature set and basic model tuning, which leaves room for future improvements such as hyperparameter search, more robust validation, and richer feature engineering.

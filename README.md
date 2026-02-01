# Data Wrangling Assignment — F1 Multi-Table Integration & Winner Prediction

This repository contains my **Data Wrangling** assignment where I combine multiple Formula 1 CSV tables into a single analytics-ready dataset, perform cleaning + feature engineering, and build a simple machine learning model to **predict the race winner (win vs not win)**.

> Notebook: `Data Wrangling_Assignment_Shao En_final.ipynb`

---

## ✅ What this project does

### 1) Problem Formulation
- Defined a prediction task using historical F1 race data.
- Target variable: **winner** (1 if `positionOrder == 1`, else 0)

### 2) Data Wrangling on Multiple Tables
Loaded and integrated multiple CSV datasets, including:
- `circuits`, `races`, `results`, `status`
- `drivers`, `constructors`
- `qualifying`
- plus related standings/results tables

Key wrangling techniques used:
- Multi-key joins / merges across tables (e.g., `raceId`, `driverId`, `constructorId`, etc.)
- Creating a **final merged dataset** suitable for modelling
- Ensuring consistency of datatypes and keys (e.g., year casting)

### 3) Data Cleansing & Transformation
- Feature engineering + column selection
- Defined numeric vs categorical columns
- Preprocessing pipeline using **scikit-learn**:
  - Numeric: median imputation + standard scaling
  - Categorical: most-frequent imputation + one-hot encoding
- Built correlation heatmap to check relationships among numeric variables

### 4) Machine Learning Modelling (Baseline)
- Model: **Logistic Regression**
- Train/Test split by time:
  - Train: `year <= 2018`
  - Test: `year == 2019`
- Generated `win_prob` (probability of winning) for each driver entry

### 5) Race Winner Prediction Logic
To predict the winner per race:
- Group by race (`year`, `round`)
- Select the driver with the **highest predicted win probability**
- Compare predicted winner vs actual winner for evaluation

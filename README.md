# Titanic Survival Prediction (Kaggle)

![Titanic](https://upload.wikimedia.org/wikipedia/commons/f/fd/RMS_Titanic_3.jpg)

## 🚢 Project Overview

This repository contains a Titanic survival prediction analysis using classic Kaggle data. The goal is to build a model that predicts which passengers survived the tragedy.

### Key contents

- `train.csv` - Training dataset (includes target `Survived`)
- `test.csv` - Evaluation dataset (no target)
- `gender_submission.csv` - Baseline submission from Kaggle
- `family_submission.csv` - Alternative submission strategy (family-based)
- `submission_random_forest.csv` - Random Forest predictions
- `submission_xgboost_v2.csv` - XGBoost predictions
- `pr15Titanic.ipynb` - Exploratory and modeling workflow
- `titanic_analysis*.ipynb` - Iterative modeling and analysis notebooks

## 🧪 Approach (typical workflow)

1. Exploratory Data Analysis (EDA)
   - Check missing values, distributions, correlations
   - Visualize survival rates by sex, age, class, family, fare, etc.
2. Feature Engineering
   - Create/transform features: `Title`, `FamilySize`, `IsAlone`, `CabinDeck`, etc.
   - Encode categorical variables
   - Fill missing values with smart imputation
3. Model Training
   - Try algorithms: Logistic Regression, Random Forest, XGBoost, etc.
   - Cross-validation + hyperparameter tuning
4. Prediction
   - Generate predictions on `test.csv`
   - Format results: `PassengerId, Survived`
   - Save to submission CSV

## ⭐ Notebooks to run

- `pr15Titanic.ipynb` — a polished single notebook
- `titanic_analysis.ipynb`, `titanic_analysisv2.ipynb`, `titanic_analysisv3.ipynb` — versioned experiments

## ▶ Example command (local)

```bash
# In working directory
python - <<'PY'
import pandas as pd
print(pd.read_csv('train.csv').head())
PY
```

## 🛠️ Requirements

- Python 3.8+ recommended
- pandas
- numpy
- scikit-learn
- xgboost (optional)
- seaborn / matplotlib

## 📁 Recommended README functions

- Add instructions for reproducing best model `submission_xgboost_v2.csv`
- Mention dataset source: Kaggle Titanic competition

## 📌 Notes

- The repository is safe for public GitHub sharing because it is Kaggle educational data.
- Keep any private keys/config separate (not present here).

---

Happy modeling! 🚀

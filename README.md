# NBA-MOV-Prediction-Project
---

# 📘 **NBA Margin of Victory Prediction (Machine Learning Research Project)**

This project explores whether machine learning models can accurately predict the **Margin of Victory (MOV)** of NBA games using **team-level box score statistics**. Unlike traditional win/loss prediction, MOV classification provides deeper insight into game competitiveness and is less commonly researched.

The model predicts each game as one of three categories:

* **Nailbiter:** 1–5 points
* **Close Game:** 6–11 points
* **Blowout:** 12+ points

All code, notebooks, feature engineering steps, model results, and documentation for this research project are included in this repository.

---

# 🏀 **Project Goals**

* Clean and preprocess historical NBA game data
* Engineer meaningful features from team-level statistics
* Build and evaluate multiple machine learning models
* Use cross-validation across multiple seasons
* Test the models on a completely unseen season (2023)
* Analyze which features most strongly influence MOV classification

---

# 📂 **Project Structure**

```
nba_mov_project/
│
├── data/
│   ├── raw/
│   ├── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_cross_validation_experiments.ipynb
│   ├── 04_final_testing_2023.ipynb
│   ├── 05_feature_importance.ipynb
│
├── reports/
│   ├── final_report.pdf / docx
│   ├── interim_report.pdf
│   ├── project_proposal.docx
│
├── figures/
│   ├── feature_importance_rf.png
│   ├── feature_importance_xgb.png
│   ├── confusion_matrix_*.png
│
└── README.md
```

---

# 🔧 **Technologies Used**

* Python 3
* Pandas, NumPy
* Scikit-Learn
* XGBoost
* Matplotlib, Seaborn
* Jupyter Notebook

---

# 🧹 **Data Preprocessing**

**Notebook 01:**

* Fixed inconsistent date formats
* Converted to datetime
* Assigned correct NBA seasons (e.g., 2023–24 labeled as “2023”)
* Dropped irrelevant columns
* Created the MOV target class

**Notebook 02:**

* Field goal ratio (FGM / FGA)
* Three-point ratio (3PM / 3PA)
* Free-throw ratio (FTM / FTA)
* Turnover ratio
* Rebound ratios
* Possession estimate
* StandardScaler normalization
* Train/validation split by season

---

# 🤖 **Models Used**

Five machine learning models were trained and evaluated:

| Model                          | Description                    |
| ------------------------------ | ------------------------------ |
| Logistic Regression            | Linear baseline classifier     |
| Random Forest                  | Ensemble tree model            |
| Linear SVM                     | Linear margin-based classifier |
| XGBoost                        | Gradient boosted tree model    |
| Neural Network (MLPClassifier) | Single hidden-layer ANN        |

---

# 📊 **Cross-Validation Results (Training: 2015–2022)**

| Model               | Accuracy  | Precision | Recall    | F1        |
| ------------------- | --------- | --------- | --------- | --------- |
| Logistic Regression | ~0.44     | ~0.40     | ~0.44     | ~0.35     |
| Random Forest       | ~0.51     | ~0.48     | ~0.50     | ~0.49     |
| Linear SVM          | ~0.44     | ~0.41     | ~0.44     | ~0.35     |
| XGBoost             | ~0.50     | ~0.49     | ~0.50     | ~0.49     |
| Neural Network      | **~0.51** | **~0.50** | **~0.51** | **~0.50** |

Predicting three MOV classes is significantly harder than win/loss prediction, so ~50% accuracy is considered strong performance for this type of problem.

---

# 🧪 **Final Evaluation on Unseen 2023 Season**

Models were tested on the full 2023 NBA season, which was excluded from training.
Performance was consistent with cross-validation, indicating good generalization.

---

# ⭐ **Feature Importance Highlights**

Models identified the following features as most predictive of MOV:

* Field goal ratio
* Defensive rebounds
* Total rebounds
* Three-point ratio
* Steals
* Estimated possessions

These align well with known basketball analytics principles.

---

# 📚 **References**

Skiena, S. & Ozme. J. (2018). *Predicting Margin of Victory in NBA Games Using Statistical Models.* arXiv preprint arXiv:1809.08528.
[https://arxiv.org/abs/1809.08528](https://arxiv.org/abs/1809.08528)

Shi, J., Tainsky, S., & Bodet, G. (2020). *Machine Learning Approaches for Predicting NBA Game Outcomes Using Box Score Data.* Journal of Sports Analytics, 6(3), 173–184.

Manner, H., & Heuer, A. (2020). *Predicting Professional Basketball Outcomes: A Comparison of Statistical and Machine Learning Methods.* International Journal of Forecasting, 36(4), 1424–1437.

Terner, Z., & Franks, A. (2021). *Using Machine Learning to Predict Win Probability in NBA Games.* Harvard Sports Analytics Collective.

Zhang, J., & Skiena, S. (2022). *Player and Team Performance Modeling in the NBA Using Machine Learning.* Proceedings of the International Conference on Data Science.

*(These win/loss prediction studies were used methodologically; MOV prediction remains less commonly researched and was the focus of this project.)*

---

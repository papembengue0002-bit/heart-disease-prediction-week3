[README.md](https://github.com/user-attachments/files/31356360/README.md)
# Heart Disease Prediction — Advanced Data Analysis, Statistical Validation & Feature Engineering (Week 3)

Data Science Internship project at **AnalystLab Africa**, now in its third phase: advanced exploratory analysis, statistical hypothesis testing, and evidence-based feature engineering, building on the Week 1 business understanding and Week 2 data preprocessing.

## Project Progression

| Week | Focus | Status |
|---|---|---|
| Week 1 | Business Understanding & Data Exploration | Complete |
| Week 2 | Feature Engineering & Data Preprocessing | Complete |
| Week 3 | Advanced Analysis, Statistical Validation & Feature Engineering | Complete |
| Week 4 | Machine Learning Model Development (upcoming) | — |

## Week 3 Repository Contents

| File | Description |
|---|---|
| `Week3_Advanced_Analysis.ipynb` | Full notebook: advanced EDA (14 visualizations), 4 statistical hypothesis tests, 4 new engineered features, feature evaluation, final dataset export |
| `Project_Continuity_Summary.docx` | How Week 3 builds on Weeks 1 and 2 |
| `Statistical_Analysis_Summary.docx` | Full documentation of all 4 statistical tests: hypotheses, test statistics, p-values, interpretation, business implications |
| `Feature_Engineering_Documentation.docx` | Documentation of the 4 new engineered features and their business justification |
| `Feature_Evaluation_Selection_Summary.docx` | Correlation, multicollinearity (VIF), mutual information analysis and feature retention decisions |
| `Business_Insights_Recommendations_Report.docx` | Executive summary, key findings, business implications, recommendations, limitations and next steps |
| `Data_Dictionary.docx` | Full description of every column in the final modelling dataset |
| `heart_final_modelling.csv` | Final dataset ready for Week 4 (918 rows, 24 columns, fully numeric, no missing values) |
| `requirements.txt` | Python libraries required to run the notebook |

## Key Statistical Findings (Week 3)

- **Age**: patients with heart disease are significantly older (median 57 vs 51; Mann-Whitney U test, p < 0.000001).
- **Sex**: male patients are diagnosed at a much higher rate than female patients (63% vs 26%; Chi-square = 84.15, p < 0.00000001).
- **Chest Pain Type**: the strongest association found — Asymptomatic patients show a 79% disease rate vs 14-24% for other types (Chi-square = 268.07, p < 0.00000000001).
- **Cholesterol vs ST Slope**: a statistically significant but modest difference across groups (Kruskal-Wallis H = 9.13, p = 0.0104).

## New Engineered Features (Week 3)

- **HeartRateReserveDeficit** — gap between age-predicted and actual maximum heart rate.
- **HighRiskChestPain** — binary flag for the highest-risk chest pain category (Asymptomatic).
- **Oldpeak_Log** — log-transformed Oldpeak, reducing skewness from 0.82 to 0.35.
- **RiskFactorCount** — aggregated count (0-4) of key binary risk indicators, showing a clear monotonic relationship with diagnosis.

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels, Scikit-learn

## Dataset Source

[Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) (Kaggle)

## Author

M'bengue mama — Data Science Intern, AnalystLab Africa

#AnalystLabAfrica

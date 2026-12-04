
# Nutrition Timing, Lagged Hydration & Next-Day Recovery Modeling

A longitudinal health informatics and wellness modeling project examining daily hydration, protein and fiber intake, meal and caffeine timing before bed, lagged prior-day hydration, and next-day recovery (`Next_Day_Recovery_Score` and `Restored_Morning`) across 350 simulated daily records (25 users × 14 days). Built as the tenth and final project in a 10-project health informatics and healthy built-environment portfolio.

---

## 📌 Project Overview

The objective of this project is to engineer a non-leaking lagged habit feature (`Prev_Day_Hydration_Liters`), fit an interpretable baseline classification model (`LogisticRegression`) with standardized features, evaluate test performance alongside class balance, and inspect feature relationships with next-day recovery.

- **Longitudinal Simulation & Local Privacy:** Generated a seeded (`np.random.seed(42)`), 350-row daily panel stored locally inside a git-ignored `data/raw/` directory.
- **Lagged Feature Engineering & Baseline Modeling:** Computed `Prev_Day_Hydration_Liters` per `User_ID` via `.shift(1)`, split data (`75%` train / `25%` stratified test), scaled inputs with `StandardScaler`, and trained `LogisticRegression` to predict `Restored_Morning`.
- **Model Diagnostics & Correlation Exploration:** Plotted standardized log-odds alongside a Pearson correlation heatmap and documented class-imbalance caveats.

---

## 🛠️ Data Pipeline & Methodologies

1. **Longitudinal Dataset Generation:**
   - Simulated 14 days of nutrition, evening timing (`Last_Meal_Hrs_Before_Bed`, `Caffeine_Cutoff_Hrs_Before_Bed`), and recovery metrics across 25 users.
2. **Per-User Lag Engineering & Train/Test Split:**
   - Sorted by `User_ID` and `Day_Index`, created `Prev_Day_Hydration_Liters` within each user group, and applied a stratified `75/25` split.
3. **Scaling, Modeling & Visual Evaluation:**
   - Standardized features on the training set, fit `LogisticRegression`, inspected `classification_report` and standardized coefficients, plotted a `1x2` coefficient + correlation figure, and saved `data/processed/nutrition_timing_recovery_processed.csv`.

---

## 📊 Key Findings & Modeling Insights

- **Hydration & Timing Support Recovery:** Higher daily `Hydration_Liters`, more buffer time between the last meal and bedtime (`Last_Meal_Hrs_Before_Bed`), earlier caffeine cutoffs (`Caffeine_Cutoff_Hrs_Before_Bed`), and adequate `Protein_Grams` all align positively with next-day recovery.
- **Class Imbalance Shapes Accuracy:** Because `Restored_Morning` (`score >= 70`) occurs on the vast majority of simulated days, overall test accuracy is high while minority-class (`Not_Restored`) recall is limited—a reminder to inspect class distribution and precision/recall rather than relying on accuracy alone.

---

## 💻 Tech Stack

- **Language:** Python 3.x
- **Environment:** VS Code, Jupyter Notebooks
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

---

## 📁 Repository Structure

```text
nutrition-timing-recovery-modeling/
├── data/
│   ├── raw/           # Raw longitudinal nutrition & recovery dataset (git-ignored)
│   └── processed/     # Lag-engineered dataset ready for downstream use
├── notebooks/
│   └── 01_nutrition_timing_recovery_model.ipynb
├── .gitignore
└── README.md
```

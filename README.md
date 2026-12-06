# Titanic Survival Analysis & Prediction

## Project Overview

This project analyzes the Titanic passenger dataset, specifically examining survival rates based on:
- Sex (female vs. male)
- Ticket class (1st, 2nd, and 3rd)
- Age (in years)

The second part of the project builds and compares Logistic Regression and Random Forest models to predict passenger survival.

## Key Findings

1. **Sex:** About 74% of women survived the disaster, compared to only about 19% of men.
2. **Ticket Class:** Higher ticket classes had significantly higher survival rates — 1st-class passengers survived at a much higher rate than 3rd-class passengers.
3. **Age:** Children under 10 had the highest survival rate, while the largest number of casualties occurred among young adults aged 20–30.

## Modeling Results

| Model | Training Accuracy | Validation Accuracy | Notes |
| :--- | :---: | :---: | :--- |
| Logistic Regression (baseline) | 80.73% | 82.02% | Solid baseline, no overfitting |
| Random Forest (default) | 98.59% | 80.90% | Strong overfitting (~18 pp gap) |
| Random Forest (`max_depth=5`) | 84.95% | 82.58% | Best balance, gap reduced to ~2.4 pp |

**Key takeaway:** Limiting tree depth (`max_depth=5`) effectively eliminated severe overfitting seen in the default Random Forest, improving validation accuracy and slightly outperforming the Logistic Regression baseline.

## Tech Stack

- Python
- uv
- pandas
- matplotlib
- Jupyter
- scikit-learn

## How to Run

1. Install dependencies:
   ```bash
   uv sync
   ```
2. Open `eda.ipynb` and run all cells in order.
3. Open `modeling.ipynb` and run all cells to see the model training and evaluation results.



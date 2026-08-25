# Walmart Sales - Weekly sales prediction

> Mandatory project for **block 3** (Predictive analysis of structured data using artificial intelligence) of the French **CDSD certification** - Concepteur Développeur en Science des Données | RNCP35288 | JEDHA

## Problem statement

Walmart's marketing department wants to better understand how economic and environmental indicators impact the weekly sales volumes of its stores. The goal is to build a regression model to estimate these sales and identify the most significant factors.

## Data

- **Source** : `Walmart_Store_sales.csv` - historical Walmart sales data from **February 2010 to October 2012**.
- **Scope**: 20 stores (numbered 1 to 20).
- **Variables** :

  | Variable | Definition |
  |---|---|
  | `Store` | Store number |
  | `Date` | Sales week |
  | `Weekly_Sales` | Weekly sales volume (target) |
  | `Holiday_Flag` | 1 = holiday during the week, 0 otherwise |
  | `Temperature` | Local outdoor temperature |
  | `Fuel_Price` | Fuel price |
  | `CPI` | Consumer Price Index |
  | `Unemployment` | Unemployment rate |

## Project structure

```
Projet-CDSD_Bloc-3_Walmart/
├── data/
│   └── raw/
│       └── Walmart_Store_sales.csv     # dataset
├── docs/
│   └── 01-Walmart_sales.ipynb          # project statement
├── notebooks/
│   └── Walmart_Projet-GM.ipynb         # main notebook
├── reports/
│   └── figures/                        # data visualization
│       ├── 01_variable_distributions.png
│       ├── 02_holiday_flag.png
│       ├── 03_correlation_matrix.png
│       ├── 04_linear_regression_pred_vs_real.png
│       ├── 05_linear_regression_coefficients.png
│       ├── 06_models_comparison.png
│       └── 07_residues_lasso.png
└── README.md
```

## Installation

```bash
git clone https://github.com/geoffrey-madalinski/Projet-CDSD_Bloc-3_Walmart.git
cd Projet-CDSD_Bloc-3_Walmart
```

## Technical stack

- Python
- Librairies: Pandas | Numpy | Scipy | Scikit-learn | Matplotlib | Seaborn

## Approach

1. **EDA** (data visualization and statistics)

2. **Preprocessing** (removal of rows without a target variable, creation of temporal features
from the `Date` column, removal of outliers, encoding and scaling
via a scikit-learn pipeline).

3. **Baseline model** (linear regression)

4. Optimizing model performance via **Ridge and Lasso regularization** with `GridSearchCV`

## Key findings

| Modele | R² Train | R² Test | MAE Test |
|---|---|---|---|
| Linear Regression | 0.987 | 0.931 | 127 770 $ |
| Ridge | 0.982 | 0.937 | 117 536 $ |
| **Lasso** | 0.984 | **0.944** | **114 353 $** |

- The linear regression (baseline) shows slight **overfitting** (a ~6% gap between training and test R²).
- Ridge and Lasso reduce this gap and slightly improve test performance.
- **Lasso** is the best model (test R² = 0.944, lowest MAE).
- The most explanatory variable is overwhelmingly the **store** (`Store`); economic variables have a more modest impact (especially `CPI`).
- The Lasso model's residuals are centered around zero, show no apparent structure, and closely resemble a normal distribution.

## Author

**Geoffrey MADALINSKI** - Certification CDSD (RNCP35288) - JEDHA

---

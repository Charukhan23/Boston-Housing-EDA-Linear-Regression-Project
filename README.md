# Boston-Housing-EDA-Linear-Regression-Project
Exploratory data analysis of the Boston Housing dataset (506 records, 14 features) with price-tier segmentation and a from-scratch Linear Regression (least squares) implementation in Python using Pandas, NumPy, Matplotlib and Seaborn.
# 🏠 Boston Housing: EDA + Linear Regression from Scratch

Exploratory data analysis of the Boston Housing dataset, plus a simple Linear Regression implemented from scratch with NumPy to understand the maths behind machine learning.

## 📌 Project Overview
This notebook walks through a beginner-friendly data science workflow: load the data, inspect it, explore the target variable, segment homes into price tiers, visualise the distribution, and implement the least squares formula manually.

## 🎯 Problem Statement
Before building any model, you need to understand your data. This project practises that workflow and builds intuition for how linear regression finds its best-fit line.

## 🛠️ Tech Stack
- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn
- Google Colab

## 📂 Dataset
- **Source:** [add dataset link, e.g. Kaggle]
- **Size:** 506 records × 14 features
- **Target:** `MEDV` (median home value, in $1000s)
- **Features include:** `CRIM` (crime rate), `RM` (average rooms), `LSTAT` (% lower-status population), `TAX`, `PTRATIO`, `NOX`, `DIS`, and more

> **Note:** The `B` column is derived from racial demographics, and several libraries have removed this dataset for that reason. It is used here for learning purposes only and is not used for modelling.

## ⚙️ Workflow
1. **Load and inspect:** `describe()`, `info()`, `head()`, `shape`, `columns`, `dtypes`
2. **Data quality check:** no missing values found across all 14 columns
3. **Target analysis:** home values range from $5,000 to $50,000 (mean ≈ $22.5k)
4. **Price tiers:** grouped homes using `pd.cut()`

   | Tier | Range | Homes |
   |---|---|---|
   | Low | < $15k | 97 |
   | Medium | $15k – $25k | 285 |
   | High | $25k – $35k | 76 |
   | Luxury | > $35k | 48 |

5. **Visualisation:** pie chart of tier distribution
6. **Linear regression from scratch:**
   - slope `m = Σ(x − x̄)(y − ȳ) / Σ(x − x̄)²`
   - intercept `c = ȳ − m·x̄`

## 📈 Results
- More than half of the homes (285 of 506) fall in the medium-price tier; only 48 are luxury.
- Regression equation on the tier counts: `Y = 35.6·X + 37.5` *(confirm against your notebook output after re-running)*

## 💡 Key Learnings
- Inspecting a dataset before modelling
- Segmenting continuous data with `pd.cut()`
- How least squares regression is calculated step by step
- Why notebook cells must run in order (stale variables can give wrong results)

## 🌍 Real-World Use Cases
Real estate valuation, price prediction, demand forecasting.

## 🔮 Future Improvements
- [ ] Predict `MEDV` with scikit-learn `LinearRegression` using features like `RM` and `LSTAT`
- [ ] Train/test split and evaluation with R² and RMSE
- [ ] Correlation heatmap and outlier analysis
- [ ] Compare with Ridge, Lasso and Random Forest

## 🖼️ Screenshots
Add images to an `images/` folder and link them here:
`![Price tiers](images/price_tiers.png)`

## ▶️ How to Run
1. Open `EDA_ML.ipynb` in Google Colab (or Jupyter)
2. Upload `boston.csv` to the working directory
3. Run all cells from top to bottom

## 👤 Author
**[Your Name]** · [LinkedIn profile link]

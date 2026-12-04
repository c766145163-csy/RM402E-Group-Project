# RM402E — Statistics & Data Analysis: Group Project

**Group:** 5

**Members:** 1. Jyothi Vamsi Krishna Chitturu · 2. Chen Siyue · 3. Saadhanaa Shri Vedhachalam · 4. Yu-Tzu Chao · 5. Shan Xu · 6. Shuyao Peng

## Research question
To what extent do operational factors (promotions, customer traffic, store format) and external factors (holidays, WTI oil prices) affect product-family sales across Corporación Favorita's store network in Ecuador?

## Dataset
Source: Kaggle — Corporación Favorita Grocery Sales Forecasting (academic use, competition terms).
Span: 2013-01-01 to 2017-08-15 · 3,000,888 daily store-family records · 54 stores.

| File | Content |
|---|---|
| train.csv.zip | Daily unit sales by store and product family |
| stores.csv | Store city, state, type, cluster |
| oil.csv | Daily WTI crude oil price |
| holidays_events.csv | National, regional and local holidays |
| transactions.csv | Daily store transaction counts |

## Method
1. Data quality audit: shape, missing values, duplicates, composite-key checks
2. Cleaning: duplicate removal, date parsing, oil-price interpolation, holiday de-duplication
3. Merge into one analytical table with calendar features
4. EDA: distributions, day-of-week × promotion, store type, product family, seasonality
5. Hypothesis testing: parametric and non-parametric pairs
   - Welch's t-test vs Mann-Whitney U (promotions; holidays)
   - One-way ANOVA vs Kruskal-Wallis H (store types A–E)
   - Pearson vs Spearman (transactions, oil price)
   - Effect sizes: Cohen's d, 95% confidence intervals
6. Forecasting: Facebook Prophet on aggregate daily sales

## Key findings
- **Promotions:** promoted items average 1,137.7 units vs 260.7 without (Cohen's d = 0.71) — the strongest operational lever.
- **Customer traffic:** transactions explain 72.9% of variance in daily store sales (R² = 0.729).
- **Store format:** sales differ significantly across store types A–E (ANOVA and Kruskal-Wallis both reject H0).
- **Holidays:** holiday days show higher aggregate sales (d = 0.31), a smaller but significant effect.
- **Oil price:** negative correlation with aggregate sales (r = -0.63), reflecting long-run macroeconomic trends rather than a direct causal link.

## How to run
1. Open `RM402E_Group_Project_Complete (1).ipynb` in Google Colab
2. Upload the five data files listed above
3. Runtime → Run all

## Licence

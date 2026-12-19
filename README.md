# Used Car Price Analysis and Market Value Comparison

🇬🇧 English | 🇹🇷 [Türkçe](README.tr.md)

Course project for **Data Mining**. The project applies data cleaning, exploratory analysis, **regression**, **classification** and **clustering** to a used-car auction dataset. Course textbook: *Python ile Veri Madenciliği* (Caner Erden).

The analysis notebook (`ikinci_el_arac_analizi.ipynb`) is written in Turkish; this README summarizes it in English.

## Dataset

- **Source:** Kaggle - *Used Car Auction Prices* (Bojan Tunguz)
- **Original size:** 558,811 rows, 16 columns (about 89 MB)
- **In this repo:** `data/car_prices_ornek.csv` - a random **50,000-row sample** (`random_state=42`, VIN column removed)
- **Scope:** US auction sales in US dollars, January 2014 - July 2015. It does not represent the Turkish market.

## Methods and Findings

| Step | Method | Key result |
|---|---|---|
| Cleaning | lower-casing text, removing implausible mileage/price values, handling missing data | 47,394 of 50,000 rows kept (5.2% removed) |
| Price prediction | Linear Regression, Decision Tree | R² ≈ 0.62 (both models are very close) |
| Classification | Logistic Regression | "Sold above market value?" accuracy **64.4%** (baseline 52.8%) |
| Clustering | K-Means (k=4) | 4 interpretable vehicle segments |

**Regression** (the market value column `mmr` was deliberately excluded from the features):

| Model | R² (test) | R² (5-fold CV) | MAE ($) |
|---|---|---|---|
| Linear Regression | 0.617 | 0.615 | 3,817 |
| Decision Tree (depth=8) | 0.612 | 0.596 | 3,702 |

`mmr` is almost the same quantity as the selling price, so using it would make the prediction task trivial. For the decision tree, training accuracy keeps rising beyond depth 8 while test accuracy drops, which is overfitting.

**Classification:** The target is whether `selling price > mmr` (about 47% of the cars sold above market value). The model clearly beats the majority-class baseline, but an accuracy near 0.64 is not a strong predictor: the gap to market value largely depends on factors that are random from the dataset's point of view.

**Clustering (k=4):**

| Segment | Vehicles | Avg. price ($) | Avg. age (years) | Avg. mileage |
|---|---|---|---|---|
| New and expensive | 6,908 | 31,046 | 2.1 | 28,396 |
| New, mainstream | 22,735 | 14,487 | 2.3 | 35,882 |
| Mid-aged | 10,891 | 8,932 | 6.7 | 92,895 |
| Old and cheap | 6,860 | 3,430 | 11.1 | 152,839 |

The elbow curve is not sharp (a soft bend around k=3-5); k=4 was chosen because the segments separate clearly and are easy to interpret.

Charts are in `grafikler/` and result tables are in `sonuclar/`.

## Limitations

- The data covers the US market and the 2014-2015 period only.
- Model/trim, equipment and damage information were not used, which limits the price prediction (R² ≈ 0.62).
- The tree depth was chosen by looking at test-set results; cross-validated search (`GridSearchCV`) would be the proper approach.
- Only a 50,000-row sample is used; results on the full data may differ slightly.

## How to Run

```bash
git clone <repository-url>
cd <repository-folder>
pip install -r requirements.txt
jupyter notebook ikinci_el_arac_analizi.ipynb
```

To try the full dataset, download the CSV from Kaggle, save it as `data/car_prices.csv` and change the path in the `pd.read_csv("data/car_prices_ornek.csv")` line of the notebook. The full file is excluded from the repo by `.gitignore`.

## Repository Structure

```
├── ikinci_el_arac_analizi.ipynb   # full analysis (with saved outputs)
├── data/car_prices_ornek.csv      # 50,000-row sample
├── grafikler/                     # generated charts (PNG)
├── sonuclar/                      # model comparison and cluster tables (CSV)
├── requirements.txt
├── README.md                      # English
└── README.tr.md                   # Türkçe
```

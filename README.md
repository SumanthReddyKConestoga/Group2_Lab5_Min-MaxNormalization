

```markdown
# Lab 5 — Data Cleaning, Feature Engineering, and Outlier Detection (Python)

## Overview
This repository contains a structured Python workflow for:
1) **Data preparation & feature engineering** (TB-style dataset example)  
2) **Identifier cleaning and day-column parsing** (Sales-style dataset example)  
3) **Outlier detection and removal** using both:
   - **Univariate IQR**
   - **Multivariate Robust Mahalanobis Distance (MinCovDet)**

 **robust**, **reproducible**, and **safe across environments**

---

## Talking Points (What this lab demonstrates)
### 1) Clean data leads to credible analytics
Dirty inputs create misleading outputs. This lab focuses on cleaning **nulls**, standardizing categories (like sex), and preparing numeric columns so downstream analysis is trustworthy.

### 2) Feature engineering makes raw data usable
Instead of working with raw text like `"Male"`, `"F"`, `"CA_1"`, or `"d_70"`, the code converts them into consistent analytical formats:
- `sex` as `"m"/"f"`
- `age_group` bins (e.g., `18-25`, `26-35`)
- numeric IDs extracted from prefixed keys
- day numbers parsed from day columns

### 3) Outlier handling prevents model distortion
Outliers can dominate averages, inflate variance, and mislead machine learning models.
This lab uses:
- **IQR** to catch extreme values feature-by-feature
- **Robust Mahalanobis** to detect unusual rows across multiple variables at once  
Finally, it removes outliers using a conservative **union rule** (univariate OR multivariate).

---

## Key Outputs
- Cleaned dataset examples (TB-style + Sales-style)
- Summary statistics (including missing %, skewness)
- At least two required visualizations:
  - **Boxplot outlier scan**
  - **Scatter plot (predictor vs target)**
- Final dataset after outlier removal with before/after row counts

---

## Project Structure (recommended)
```

.
├── README.md
├── requirements.txt
├── notebook.ipynb           
└── data/                     
└── housing_data.csv     

````

---

## Requirements
- Python **3.9+**
- Core libraries:
  - numpy
  - pandas
  - plotly
  - scikit-learn


- scipy

---

## How to Clone and Run

### 1) Clone the repository
```bash
git clone https://github.com/SumanthReddyKConestoga/Group2_Lab5_Min-MaxNormalization.git

````

### 2) Create and activate a virtual environment (recommended)

**Windows (PowerShell):**

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Mac/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3) Install dependencies

If you have a `requirements.txt`:

```bash
pip install -r requirements.txt
```

If not, install directly:

```bash
pip install numpy pandas plotly scikit-learn
```

(Optional)

```bash
pip install scipy
```

### 4) Run the notebook

```bash
pip install notebook
jupyter notebook
```


---

## How the Code Works (High-level)

### Part 1: TB-style cleanup

* Standardizes sex values into `"m"` / `"f"`
* Creates an `age_group` column using bins
* Drops nulls while **keeping zeros** (zeros are valid values, not missing data)

### Part 2: Sales-style cleanup

* Extracts numeric components from strings like:

  * `"CA_1" → 1`
  * `"HOBBIES_1_001" → 1` (last numeric chunk)
* Extracts day numbers from columns like `d_1`, `d_2`, `d_70`

### Part 3: Outlier detection & removal

* Uses:

  * IQR outliers: catches extreme values column-wise
  * Robust Mahalanobis (MinCovDet): catches row-level anomalies
* Combines both outlier masks conservatively:

  * `final_outlier = univariate OR multivariate`
* Produces a cleaned dataset without those rows

---

## Conclusion

This lab delivers a clean, repeatable pipeline that transforms messy real-world datasets into analysis-ready form.
By combining **feature engineering** with both **univariate and multivariate outlier detection**, the workflow improves:

* data reliability,
* interpretability,
* and model readiness.
: **higher data quality → stronger decisions → lower risk of false insights.**

---

## Notes / Troubleshooting

* If Boston OpenML loading fails (internet blocked), the outlier section will use your local numeric dataframe (`df`) as fallback.
* If SciPy is not installed, the Mahalanobis threshold switches to an empirical quantile-based threshold automatically.

---

````

---

## ✅ Optional: `requirements.txt` (copy if you want)
If you want, add a `requirements.txt` with:

```txt
numpy
pandas
plotly
scikit-learn
scipy
notebook
````


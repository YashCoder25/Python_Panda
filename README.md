# Python Pandas & NumPy Practice Notebooks

A curated collection of Jupyter notebooks covering core **pandas** and **NumPy** concepts—from Series and DataFrames through data cleaning, aggregation, feature extraction, and exploratory data analysis (EDA).

## Notebooks

| # | Notebook | Topic | Dataset |
|---|----------|-------|---------|
| 01 | [`01_series.ipynb`](01_series.ipynb) | Creating pandas `Series` from lists, custom indexes, NumPy arrays, and dicts | — |
| 02 | [`02_dataframes.ipynb`](02_dataframes.ipynb) | Creating, indexing, adding/dropping columns, and filtering `DataFrame`s | — |
| 03 | [`03_missing_data.ipynb`](03_missing_data.ipynb) | Detecting, dropping (`dropna`), and imputing (`fillna`) missing values | — |
| 04 | [`04_merging_joining_and_concatenation.ipynb`](04_merging_joining_and_concatenation.ipynb) | `pd.merge()`, `pd.concat()`, and `DataFrame.join()` | — |
| 05 | [`05_groupby_and_aggregation.ipynb`](05_groupby_and_aggregation.ipynb) | Single/multi-column `groupby()` and `.agg()` summaries | — |
| 06 | [`06_operations.ipynb`](06_operations.ipynb) | DataFrame inspection, vectorized arithmetic, `.apply()`, and lambdas | — |
| 07 | [`07_pivot_tables.ipynb`](07_pivot_tables.ipynb) | `pd.pivot_table()` and `pd.crosstab()` with reproducible `default_rng` data | — |
| 08 | [`08_feature_extraction.ipynb`](08_feature_extraction.ipynb) | Regex-based feature extraction (title, format, episodes, duration, members) | `anime.csv` |
| 09 | [`09_countries_eda.ipynb`](09_countries_eda.ipynb) | Exploratory analysis of global population, democracy scores, and regions | `Countries.csv` |
| 10 | [`10_retail_sales_analysis.ipynb`](10_retail_sales_analysis.ipynb) | 20 retail business questions: revenue, trends, pivots, and YoY YTD growth | `retail_sales_practice_dataset.csv` |
| 11 | [`11_numpy_broadcasting_and_rng.ipynb`](11_numpy_broadcasting_and_rng.ipynb) | NumPy array broadcasting and modern `np.random.default_rng()` usage | — |

## Datasets

- **`anime.csv`** — 50 top-ranked anime entries (`Rank`, `Title`, `Score`) used for text parsing and feature extraction in `08_feature_extraction.ipynb`.
- **`Countries.csv`** — 194 countries with 64 demographic, geographic, economic, and political attributes used in `09_countries_eda.ipynb`.
- **`retail_sales_practice_dataset.csv`** — 1,000 retail order rows spanning January 2025 – December 2026 (`DD-MM-YYYY` date format) used in `10_retail_sales_analysis.ipynb`.

## Getting Started

### 1. Install Dependencies

Using a virtual environment (recommended):

```bash
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Launch Jupyter

```bash
jupyter notebook
```

or with JupyterLab:

```bash
jupyter lab
```

Run any notebook from top to bottom (**Kernel → Restart & Run All**). All notebooks in this repository are pre-executed with clean, reproducible outputs.

## Conventions

- **Consistent naming**: Zero-padded, snake_case numbered filenames (`01_*.ipynb` – `11_*.ipynb`).
- **PEP 8 & readability**: Clear Markdown headings, concise comments, descriptive variable names, and consolidated imports at the top of each notebook.
- **Modern NumPy / pandas**: Uses `np.random.default_rng()` instead of legacy `np.random.seed()`, explicit date format parsing (`format="%d-%m-%Y"`), vectorized operations, single-call `.loc[rows, cols]` indexing, and avoids mutating source DataFrames via `inplace=True`.

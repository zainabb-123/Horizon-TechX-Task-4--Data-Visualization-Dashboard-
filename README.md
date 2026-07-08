# Superstore Sales & Profit Analysis

An exploratory data analysis (EDA) notebook that analyzes the classic "Sample Superstore" retail dataset to uncover sales and profit trends by category, sub-category, and time period, with a deep-dive focus on the Furniture category.

## What This Notebook Does

1. **Unzip and Load Data** — extracts `Sample - Superstore.csv.zip` and loads the resulting CSV into a DataFrame.
2. **Data Preprocessing and Initial Exploration**:
   - Converts `Order Date` and `Ship Date` columns to datetime.
   - Checks for missing values.
   - Displays DataFrame info and descriptive statistics.
3. **Sales and Profit Analysis by Category** — aggregates and bar-plots total sales and profit for each product category.
4. **Sales and Profit Trends Over Time**:
   - Extracts `Order Year` and `Order Month` from the order date.
   - Plots yearly and monthly sales/profit trends as line charts.
5. **Detailed Analysis of Furniture Category Performance Over Time** — filters to the Furniture category and plots its yearly and monthly sales/profit trends.
6. **Furniture Sub-Category Analysis** — aggregates and bar-plots sales and profit by sub-category within Furniture (e.g. Chairs, Tables, Bookcases, Furnishings).

## Requirements

- Python 3
- Jupyter Notebook, JupyterLab, or Google Colab
- Packages:
  - `pandas`
  - `matplotlib`
  - `seaborn`
  - `zipfile` (standard library)

## Data

- The notebook expects a zip file at **`/content/Sample - Superstore.csv.zip`** (Colab-specific path — update if running locally, e.g. `./Sample - Superstore.csv.zip`).
- It is unzipped into `/content/`, expecting to produce a file named **`Sample - Superstore.csv`**.
- The CSV is read with `encoding='latin1'` (the standard encoding for this dataset, since it contains special characters).
- Expected columns include (among others): `Order Date`, `Ship Date`, `Category`, `Sub-Category`, `Sales`, `Profit`.

## How to Use

1. Place `Sample - Superstore.csv.zip` where the notebook expects it (or update the `zip_file_path` in the first code cell).
2. Open `Task_4_ipynb.ipynb` in Jupyter or Colab.
3. Run the cells from top to bottom:
   1. Unzip and load the data.
   2. Preprocess dates and review missing values / summary statistics.
   3. View sales and profit by category (bar charts).
   4. View sales and profit trends by year and month (line charts).
   5. View Furniture-specific yearly and monthly trends.
   6. View Furniture sales and profit broken down by sub-category.

## Notes

- The code comments to confirm the exact unzipped filename, since it's assumed rather than dynamically detected — if the zip extracts to a differently named file, update `csv_file_path` in cell 2 accordingly.
- All visualizations use `matplotlib` and `seaborn`; running in a notebook environment will render the plots inline.
- The Furniture-specific sections can be adapted to analyze any other category by changing the filter condition (`df['Category'] == 'Furniture'`).


# EDA on Retail Sales Data

Exploratory data analysis of a retail sales dataset, done as Task 1 of the Oasis Infobyte Data Analytics internship (Level 1).

## Dataset
Retail Sales Dataset from Kaggle. It has [number of rows] transactions from 1 January 2023 to 1 January 2024, with columns for date, customer ID, gender, age, product category, quantity, price per unit and total amount.

## What I did
- Checked shape, data types, null values and duplicates
- Descriptive statistics (mean, median, mode, standard deviation)
- Monthly and quarterly sales trends
- Customer age group and gender analysis
- Top 10 products and revenue by category
- Correlation heatmap
- Extra analysis: share of spending by age group and category, and revenue by weekday

## Key findings
- Total revenue was 456,000. Q4 was the strongest quarter and May 2023 the best month.
- Electronics earned the most (34.4%), but Clothing and Beauty were close behind.
- The 45-54 age group made the most transactions, and Saturday was the best sales day.
- Average order value was almost the same for women and men.

## Note on products
The dataset has no product names, so "products" in the top 10 chart are built from product category and price per unit.

## Tools
Python, pandas, matplotlib, seaborn, Google Colab

## How to run
Open retail_sales_eda.ipynb in Jupyter or Google Colab, upload retail_sales_dataset.csv, and run all cells.

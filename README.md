# Customer Data Cleaning with Python

An end-to-end data preprocessing project that transforms a messy customer dataset into a structured, analysis-ready CSV using pandas.

## Business problem

Customer records often contain inconsistent formats, duplicates, missing values and invalid entries. These issues can distort reports and machine learning models. This project demonstrates a repeatable workflow for identifying and resolving them.

## Results

The existing notebook reports the following results:

| Data quality metric | Before | After |
| --- | ---: | ---: |
| Rows | 50 | 48 |
| Duplicate rows | 2 | 0 |
| Missing values | 6 | 1 |
| Distinct city spellings (excluding Unknown) | 11 | 6 |

## Cleaning workflow

1. Inspect schema, missing values, duplicates and categorical values.
2. Remove exact duplicate rows.
3. Standardize customer names and city spellings.
4. Parse four date formats into a consistent datetime representation.
5. Convert ages and currency strings into numeric values.
6. Flag ages outside 18–100 and unusually high spending using the IQR rule.
7. Impute missing numeric values with medians; label missing names and cities as Unknown.
8. Compare data quality metrics and export the cleaned CSV.

## Repository structure

| File | Purpose |
| --- | --- |
| [customer_data_cleaning.ipynb](customer_data_cleaning.ipynb) | Full documented notebook |
| [messy_customers.csv](messy_customers.csv) | Raw input dataset |
| [clean_customers.csv](clean_customers.csv) | Cleaned output |
| requirements.txt | Python dependencies |

## Reproduce locally

Use Python 3.10 or newer.

```bash
git clone https://github.com/rejan-isufi/customer-data-cleaning.git
cd customer-data-cleaning
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook customer_data_cleaning.ipynb
```

Run all notebook cells in order. The original CSV is kept unchanged and the cleaned output is written to `clean_customers.csv`.

## Data quality decisions and limitations

- One missing signup date remains blank because inventing a date would be misleading.
- Extreme spending is not necessarily erroneous; the IQR treatment here is an illustrative preprocessing decision that would need business validation in production.
- Median imputation reduces missingness but can distort distributions. If preparing data for machine learning, fit imputation and outlier thresholds only on training data.
- The dataset is small and the workflow is tailored to its schema; results do not establish production-scale performance.

## Technologies

Python · pandas · Jupyter Notebook

## Author

[Rejan Isufi](https://github.com/rejan-isufi) — Data Science & AI student.

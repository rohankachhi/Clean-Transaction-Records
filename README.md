
# Retail Transaction Data Cleaning Project

## 1. Project Overview
This project focuses on cleaning and validating raw retail transaction
data to improve data quality and prepare it for business analysis.

## 2. Tools Used
- Python
- Jupyter Notebook
- Pandas
- NumPy

## 3. Input Files
- retail-sales-raw.csv
- data-dictionary.csv
- validation-template.csv

## 4. Data Cleaning Process

1. Inspected the raw dataset and identified missing values.
2. Removed 25 exact duplicate records, keeping the first occurrence.
3. Identified 10 records with invalid dates.
4. Identified 8 records with missing unit prices.
5. Quarantined 17 unique problematic records.
6. Removed leading and trailing spaces from category labels.
7. Standardized category capitalization.
8. Calculated sales_amount using quantity multiplied by unit_price
   for non-returned transactions.

## 5. Final Dataset Summary

- Original records: 525
- Exact duplicates removed: 25
- Records after deduplication: 500
- Quarantined records: 17
- Accepted records: 483
- Non-returned transactions: 444
- Returned transactions: 39
- Total sales amount: 699180.00

## 6. Assumptions

- Exact duplicate records are removed, keeping the first occurrence.
- Records with invalid dates or missing unit prices are quarantined.
- Missing unit prices are not imputed.
- Returned value 0 represents non-returned transactions.
- Returned value 1 represents returned transactions.
- Sales are calculated only for non-returned transactions.
- Category capitalization is standardized for consistency.

## 7. Output Files

- cleaned_transactions.csv
- quarantined_records.csv
- quality_log.csv
- validation_evidence.csv

## 8. Validation

Three validation cases were performed:
- T01: Normal input
- T02: Missing or empty input
- T03: Constraint violation

## 9. Limitations

- Quarantined records require manual review.
- No missing unit prices were estimated.
- No business assumptions were made to modify transaction values.
  
## 10. Reproducibility


1. Download or clone this GitHub repository.
2. Install Python, Pandas, NumPy and Jupyter Notebook.
3. Open the project folder in Jupyter Notebook.
4. Open Retail_Data_Cleaning.ipynb.
5. Ensure all input files are available in the project root folder.
6. Run all notebook cells in sequence.

**Repository Link:**
https://github.com/rohankachhi/Clean-Transaction-Records

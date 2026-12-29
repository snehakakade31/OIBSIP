# Data Cleaning – Titanic Dataset

## Project Overview
This project focuses on cleaning and preparing a messy Titanic dataset using Python and Pandas.

## Dataset Information
- Dataset: Titanic Dataset
- Original Records: 891
- Original Columns: 12
- Final Records: 891
- Final Columns: 11

## Tools Used
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Performed

1. Identified missing values in Age, Cabin, and Embarked.
2. Filled missing Age values using median imputation.
3. Filled missing Embarked values using mode imputation.
4. Removed Cabin because approximately 77% of its values were missing.
5. Checked and removed duplicate rows.
6. Standardised Sex, Embarked, Name, and Ticket formatting.
7. Detected outliers using the IQR method.
8. Retained valid outliers to preserve genuine passenger information.
9. Corrected data types.

## Before vs After Summary

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 891 | 891 |
| Columns | 12 | 11 |
| Missing Values | 866 | 0 |
| Duplicate Rows | 0 | 0 |

## Conclusion
The Titanic dataset was successfully cleaned by handling missing values, checking duplicates, standardising text values, detecting outliers, and correcting data types. The cleaned dataset is ready for further analysis.

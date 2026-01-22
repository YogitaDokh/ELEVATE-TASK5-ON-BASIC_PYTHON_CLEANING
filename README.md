# Data Cleaning with Pandas

## Overview
This project demonstrates basic data cleaning and feature engineering using Python and Pandas. The Students Performance dataset is used to perform essential preprocessing steps that prepare raw data for analysis or machine learning tasks.

## Dataset
**Students Performance Dataset**  
The dataset contains demographic information and academic scores of students in mathematics, reading, and writing.

## Tools Used
- Python  
- Pandas  
- Jupyter Notebook / Google Colab  

## Data Cleaning & Processing Steps
- Loaded the dataset using `pandas.read_csv()`
- Inspected structure and data types using `.head()` and `.info()`
- Checked for missing values using `.isnull().sum()`
- Verified and removed duplicate records
- Confirmed appropriate data types for all columns
- Performed feature engineering:
  - Created `average_score`
  - Added `performance_level` based on score ranges
- Previewed the final cleaned dataset
- Exported the cleaned data to a CSV file

## Files in This Repository
- `Task5_Cleaning.ipynb` – Notebook containing code and markdown explanations  
- `cleaned_data.csv` – Cleaned and transformed dataset  
- `README.md` – Project documentation  

## Result
The dataset was found to be well-structured with no missing or duplicate values. Additional features were created to enhance analytical insights, and the final dataset is ready for further analysis or modeling.

## Author
**Yogita Dokh**

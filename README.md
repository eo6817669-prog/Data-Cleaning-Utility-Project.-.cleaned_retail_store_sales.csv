# Retail Store Sales - Data Cleaning Utility Pipeline

## 📌 Project Overview
This repository contains the end-to-end data cleaning pipeline for the **Retail Store Sales Dataset** as part of the **Syntecxhub Data Science Internship (Week 1 - Project 3)**. The main objective of this project was to handle structural inconsistencies, missing metrics, and data corruption using Python and Pandas to ensure data integrity for business reporting.

## 🛠️ Data Quality Issues Handled
* **Price Per Unit Imputation:** Fixed missing numeric rows using the specialized localized mean of each product category.
* **Quantity Inconsistencies:** Resolved missing quantities by applying the category median and rounding to integer realism.
* **Text Sanitation:** Standardized category name inconsistencies, trimmed trailing whitespaces, and merged duplicate typo records (e.g., merging "Funiture" into "Furniture").
* **Dynamic Code Generation:** Generated custom unique item tags for unassigned records using descriptive product category prefixes.
* **Financial Auditing:** Corrected and recalculated the `Total Spent` column, rounded floats to 2 decimal places, eliminated true duplicate records, and adjusted datetime formatting.

## 📂 Repository Contents
* `retail_store_sales-selected-columns.csv`: The raw initial training dataset containing flaws.
* `sales_training_dataset.ipynb`: Jupyter notebook containing the structured programmatic Python code.
* `cleaned_retail_store_sales.csv`: The pristine corporate-ready exported dataset.
* `data_cleaning_report_en_v2.pdf`: Professional analytical report summarizing the process.

## 🚀 Technologies Used
* **Python 3.14**
* **Pandas Library**
* **Markdown / Data Documentation**

# Employee Dataset — Data Quality & Feature Engineering

## Project Overview
This project performs a data quality audit, outlier analysis, and feature engineering pass on an employee records dataset, with every decision backed by verification against the actual data rather than assumption.

This was completed as **Project 1 (Advanced EDA & Feature Engineering)** under the DecodeLabs Industrial Training Kit, Batch 2026.

## Dataset
- **File:** `ESD.csv` (Employee Sample Data)
- **Size:** 1,000 rows × 14 columns
- **Columns:** EEID, Full Name, Job Title, Department, Business Unit, Gender, Ethnicity, Age, Hire Date, Annual Salary, Bonus %, Country, City, Exit Date

## Folder Structure
```
Employee-EDA-Feature-Engineering/
│
├── data/
│   └── ESD.csv
│
├── notebooks/
│   └── Project1_EDA_Feature_Engineering.ipynb
│
├── outputs/
│   └── charts/
│
├── report/
│   └── Data_Quality_Feature_Engineering_Report.pdf
│
├── README.md
└── requirements.txt
```

## Methodology
- **Data Quality Check:** Verified row uniqueness via `EEID`. Inspected categorical columns for structural anomalies, formatting issues, and trailing spaces.
- **Outlier Detection:** Applied the IQR (Interquartile Range) method on numeric attributes (`Age`, `Annual Salary`, `Bonus %`) and generated box plots for visualization.
- **Outlier Treatment:** Investigated the business context behind each detected outlier before deciding whether capping was appropriate, rather than capping mechanically.
- **Feature Engineering:** Transformed raw columns mathematically to generate predictive features for downstream modeling.

## Visualizations
- **Age & Annual Salary Distribution:** Box plots confirming both variables fall within a clean, non-extreme range with zero statistical outliers.
- **Bonus % Distribution:** Box plot showing a cluster of high-bonus values above the upper IQR boundary, investigated further below.

## Key Findings & Insights

**Data Integrity — EEID Uniqueness (Corrected Finding)**
`EEID` is intended to act as a unique primary key, but verification against the dataset shows it is **not 100% unique**: 89 EEID values are each shared by two different employees (different names, different hire dates). This is a genuine upstream data anomaly and is documented rather than silently corrected, since any join or lookup using `EEID` would otherwise silently mix two employees' records.

**The 'Bonus %' Outliers**
- **Finding:** While `Age` and `Annual Salary` showed zero outliers, `Bonus %` contained exactly **22 statistical outliers** exceeding the upper IQR bound of 37.5%.
- **Insight:** Investigation revealed all 22 of these records belong exclusively to employees holding the **Vice President** job title.
- **Treatment Decision:** No treatment (retained as-is). A higher bonus structure is a genuine feature of executive-level compensation, not a data error — capping these values would distort payroll reality and corrupt the dataset's integrity.

**Age & Annual Salary**
Both variables passed the IQR boundary check with zero violations, indicating a fairly homogeneous workforce in terms of age and base pay range.

## Feature Engineering Summary

**1. Total Compensation**
- Formula: `Salary + (Salary × Bonus % / 100)`
- Utility: Captures the true monetary cost per employee, useful for financial forecasting and retention modeling.

**2. Is_Active**
- Formula: `1 if Exit Date is Null, else 0`
- Utility: Converts a sparse, mostly-empty date column into a clean binary classification label — ideal for predicting employee turnover/attrition.

**3. Tenure_Years**
- Formula: Years between `Hire Date` and `Exit Date` (or current date if still active)
- Utility: Reduces raw date columns into a single numeric scale, helping models learn patterns related to loyalty, experience, and promotion velocity.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run
1. Clone or download this repository.
2. Place `ESD.csv` inside the `data/` folder.
3. Open `notebooks/Project1_EDA_Feature_Engineering.ipynb` in Jupyter Notebook or VS Code.
4. Install dependencies: `pip install pandas numpy matplotlib scipy`
5. Run all cells from top to bottom.

## Author
Abdul Hanan — Data Analyst (Junior) | BS Computer Science, University of Education, Lahore
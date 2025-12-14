# PySpark Banking Lab (Databricks)

This project contains my completed PySpark mini-project for the banking domain, developed and executed in **Azure Databricks** and exported as a **Jupyter Notebook** for review.

The notebook demonstrates core PySpark DataFrame operations, data cleaning, filtering, aggregation, and defensive querying techniques on realistic banking datasets.

---

## Datasets Used

The project uses three CSV datasets:

- **loan.csv** – customer loan information (income, expenditure, loan category, risk indicators)
- **credit_card.csv** – customer credit card eligibility attributes
- **txn.csv** – transaction history including deposits and withdrawals

All datasets were uploaded to Databricks File System (DBFS) and read using Spark.

---

## Key Tasks & Concepts Covered

- Loading CSV data into Spark DataFrames
- Schema inspection and data type handling
- Row and column counts
- Distinct record and customer counts
- Filtering with multiple conditions
- Handling inconsistent string values (case, whitespace)
- Grouping and aggregation (`groupBy`, `count`, `countDistinct`)
- Identifying high-risk customers
- Eligibility logic for banking and credit card use
- Casting string amounts to numeric types for comparisons

---

## Example Analyses Performed

- Number of loans per category
- Customers with multiple loans
- Customers with income or expenditure above specified thresholds
- High-risk customers based on returned cheques and income
- Credit card eligibility based on age and active membership
- Customers with large withdrawal transactions (> 1 lakh)

---

## Execution Environment

- **Platform:** Azure Databricks
- **Engine:** Apache Spark (PySpark)
- **Compute:** Single-node cluster (Standard tier)
- **Export Format:** Jupyter Notebook (`.ipynb`)

No Azure resources are required to review this submission.

---

## Notes for Reviewers

- The notebook focuses on **correct Spark logic and data handling**, not on performance optimization.
- Defensive techniques (e.g., trimming and normalizing strings, handling nulls, explicit casting) are intentionally used to prevent silent data loss.
- Paths reference DBFS since execution occurred in Databricks.

---

## File Structure

pyspark/
├── banking_lab.ipynb
└── README.md

---

## Author

Alejandro Peña  

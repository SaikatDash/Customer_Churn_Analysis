<div align="center">
  <img src="assets/customer-churn-banner.gif" alt="Customer Churn Analysis animated banner" width="100%">
</div>

# Brodcasting Service provider Customer Churn Analysis

An end-to-end customer retention project that combines SQL data preparation, a Random Forest churn model, and an interactive Power BI dashboard. The repository is designed to answer **who is leaving, why they are leaving, and which customers may need attention next**.

<div align="center">
  <img src="assets/dashboard-preview.png" alt="Sample customer churn dashboard visualization — replace with your final report screenshot" width="92%">
</div>

> **Sample visualization:** This placeholder preview will be replaced with the final Power BI dashboard image later.

## Project goals

- Identify patterns associated with customer churn.
- Compare customer segments by status, contract, tenure, revenue, and services.
- Build a reusable SQL staging and exploration workflow.
- Train a Random Forest model to predict customers likely to churn.
- Present historical insights and future risk in an accessible Power BI report.

## How the project works

```mermaid
flowchart LR
    A[Raw Customer Data] --> B[SQL Exploration]
    B --> C[Clean Staging Tables]
    C --> D[Power Query Models]
    D --> E[Power BI Dashboard]
    C --> F[Python Feature Preparation]
    F --> G[Random Forest Model]
    G --> H[Predicted Churners]
    H --> E
```

| Stage | What happens | Repository asset |
|---|---|---|
| 1. Data ingestion | Loads the customer dataset for analysis and modeling. | [`Customer_Data.csv`](Data%20%26%20Resources/Data/Customer_Data.csv) |
| 2. SQL preparation | Explores categories and nulls, creates staging data, and prepares production views/tables. | [`SQL Queries.docx`](Data%20%26%20Resources/Codes%2C%20Queries%20%26%20DAX/SQL%20Queries.docx) |
| 3. Power Query & DAX | Creates churn status, monthly-charge and tenure groups, service mappings, and summary measures. | [`Power Query Transformations & Measures.docx`](Data%20%26%20Resources/Codes%2C%20Queries%20%26%20DAX/Power%20Query%20Transformations%20%26%20Measures.docx) |
| 4. Model training | Encodes features and trains a 100-tree Random Forest classifier. | [`Python Codes for Random Forest.docx`](Data%20%26%20Resources/Codes%2C%20Queries%20%26%20DAX/Python%20Codes%20for%20Random%20Forest.docx) |
| 5. Visualization | Presents customer summaries and predicted churners through interactive Power BI pages. | [`Customer_Churn_Analysis_power_BI.pbix`](Customer_Churn_Analysis_power_BI.pbix) |

## Dataset at a glance

The source file contains **6,418 customer records** and **32 fields**, including customer profile, subscriptions, billing, revenue, tenure, and churn information.

| Metric | Value |
|---:|---:|
| Stayed | 4,275 |
| Churned | 1,732 |
| Joined | 411 |
| Contract: month-to-month | 3,286 |
| Contract: one year | 1,413 |
| Contract: two year | 1,719 |

## Repository structure

```text
Customer_Churn_Analysis/
├── Customer_Churn_Analysis_power_BI.pbix
├── README.md
├── assets/
│   ├── customer-churn-banner.gif
│   └── dashboard-preview.png
└── Data & Resources/
    ├── Data/
    │   └── Customer_Data.csv
    └── Codes, Queries & DAX/
        ├── SQL Queries.docx
        ├── Power Query Transformations & Measures.docx
        └── Python Codes for Random Forest.docx
```

## Modeling approach

The prediction workflow:

1. Removes identifiers and churn-reason fields that should not be used as model features.
2. Label-encodes categorical fields.
3. Converts `Customer_Status` into a binary target.
4. Splits the data into 80% training and 20% testing sets.
5. Trains a Random Forest classifier with 100 estimators.
6. Evaluates predictions and ranks feature importance.
7. Applies the trained model to joiner data and exports the predicted churner list.

## Dashboard pages

- **Summary page:** Total customers, new joiners, churn total and churn rate.
- **Churn insights:** Customer-status, demographic, contract, tenure, service and revenue patterns.
- **Churn prediction:** Count and details for customers predicted to churn.

## Tools used

- Microsoft SQL Server
- Microsoft Power BI
- Power Query and DAX
- Python
- Pandas, NumPy, Matplotlib and Seaborn
- Scikit-learn

## Use this project

1. Open `Customer_Churn_Analysis_power_BI.pbix` in Power BI Desktop.
2. Review the prepared dataset in `Data & Resources/Data/Customer_Data.csv`.
3. Follow the SQL document to understand the staging and exploration queries.
4. Use the Power Query and DAX document to reproduce or adjust report transformations.
5. Open the Random Forest document in Jupyter and update local file paths before running the model.

## Future improvements

- Replace the sample preview with the completed Power BI dashboard screenshot.
- Add model metrics and feature-importance visuals.
- Compare Random Forest with other classifiers.
- Introduce cross-validation and probability-based risk bands.
- Document a complete refresh process for new customer records.

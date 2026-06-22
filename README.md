
# Loan Default Analysis Dashboard

## Dashboard Overview

This project presents an end-to-end Loan Default Analysis solution developed using **SQL Server Management Studio (SSMS)**, **Power BI Dataflows**, **Power Query**, **DAX**, and **Power BI Desktop**.

The dashboard analyzes borrower demographics, financial characteristics, loan distribution, and default trends to identify patterns that influence loan defaults. It enables financial institutions to monitor lending performance, assess borrower risk, and support data-driven decision making.

---

# Problem Statement

Financial institutions process thousands of loan applications from borrowers with varying financial backgrounds, employment types, income levels, and credit scores. Understanding the characteristics that contribute to loan defaults is critical for reducing financial risk and improving lending strategies.

This dashboard provides a comprehensive analysis of:

- Loan distribution across different purposes
- Default rates by employment type and year
- Applicant demographic profiles
- Credit score analysis
- Income segmentation
- Financial risk trends
- Year-over-Year loan growth
- Year-to-Date loan performance

The insights generated help identify high-risk borrower segments and support better credit policy decisions.

---

# Tools & Technologies

- SQL Server Management Studio (SSMS)
- SQL
- Power BI Desktop
- Power Query
- Power BI Dataflows
- DAX (Data Analysis Expressions)

---

# Dataset

The dataset contains borrower information including:

- Loan Details
- Applicant Demographics
- Employment Information
- Credit Scores
- Income
- Loan Purpose
- Education
- Marital Status
- Mortgage Information
- Dependents
- Loan Dates
- Loan Default Status

---

# Data Preparation

The following data preparation steps were performed before building the dashboard:

- Imported dataset into SQL Server.
- Performed SQL queries for initial exploration and validation.
- Loaded cleaned data into Power BI using Dataflows.
- Applied Power Query transformations.
- Verified data types.
- Removed inconsistencies and null values where required.
- Created calculated columns.
- Created DAX measures.
- Built relationships between tables (where applicable).
- Designed an interactive multi-page dashboard.

---

# DAX Calculations

Several calculated columns and measures were created to enhance analysis.

### Calculated Columns

- Year
- Income Bracket
- Credit Score Bins
- Age Groups

### Measures

- Loan Amount by Purpose
- Average Income by Employment Type
- Default Rate by Employment Type
- Average Loan Amount by Age Group
- Default Rate by Year
- Median Loan Amount by Credit Score
- Average Loan Amount (High Credit Score)
- Total Loans by Credit Score Bins
- Total Loans (Middle Age Adults)
- Number of Loans by Education Type
- Year-over-Year Loan Amount Change
- Year-over-Year Default Loan Change
- Year-to-Date Loan Amount

Time intelligence functions such as **DATESYTD()**, **CALCULATE()**, **ALLEXCEPT()**, **FILTER()**, **AVERAGEX()**, **SUMX()**, **MEDIANX()**, and **DIVIDE()** were extensively used.

---

# Dashboard Pages

## Page 1 — Loan Default & Overview

This page focuses on overall lending performance.

Visualizations include:

- Loan Amount by Purpose
- Average Income by Employment Type
- Default Rate by Employment Type
- Average Loan Amount by Age Group
- Default Rate by Year


<img width="904" height="498" alt="Image" src="https://github.com/user-attachments/assets/e846d203-ae84-4d41-8607-cca0f25527bc" />
---

## Page 2 — Applicant Demographics & Financial Profile

This page analyzes borrower characteristics.

Visualizations include:

- Median Loan Amount by Credit Score Category
- Average Loan Amount by Age Group and Marital Status
- Total Loan Amount by Credit Score Bins
- Total Loan Amount by Mortgage Status and Dependents
- Number of Loans by Education Type


<img width="886" height="499" alt="Image" src="https://github.com/user-attachments/assets/6d20366e-a533-4923-b20b-a10a5fc609d0" />
---

## Page 3 — Financial Risk Metrics

This page highlights lending trends and financial risk indicators.

Visualizations include:

- Year-over-Year Loan Amount Change
- Year-over-Year Default Loan Change
- Year-to-Date Loan Amount by Credit Score and Marital Status
- Income Bracket Analysis
- Employment Type Analysis

<img width="895" height="489" alt="Image" src="https://github.com/user-attachments/assets/9c752a54-a577-471d-8ba4-e3ad0483077a" />
---

## Key Insights

• **Home loans** recorded the highest loan amount at **6,545M**, while other loan purposes remained close to **6.5B**, indicating a balanced loan portfolio.

• **Unemployed applicants** had the highest default rate (**3.39%**), whereas **Part-time employees** had the lowest (**2.36%**), suggesting employment status influences loan repayment.

• Average income across employment types remained consistent, ranging from **82,272** to **82,890**.

• Average loan amounts across age groups varied only slightly, between **126,674** and **127,901**, indicating age had minimal impact on loan allocation.

• The annual default rate remained stable between **11.50%** and **11.75%** from **2013–2018**, reflecting consistent loan portfolio performance.

• Borrowers with **Medium** and **High** credit scores accounted for the highest loan volumes, contributing approximately **4.6B** and **4.5B**, respectively.

• Year-over-Year loan growth fluctuated between **-1.53%** and **1.73%**, while default loan growth ranged from **-2.8%** to **2.7%**, highlighting changes in lending and repayment trends over time.


---

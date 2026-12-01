# Credit Card Financial Analytics \| End-to-End SQL & Power BI Project

An end-to-end data analytics project that uses **PostgreSQL, SQL, and
Microsoft Power BI** to analyze credit card transactions, customer
profiles, revenue, spending behaviour, and customer performance.

The project transforms raw CSV data into structured relational tables
and interactive dashboards that help understand financial performance
and customer trends.

------------------------------------------------------------------------

## Project Overview

This project contains two interactive Power BI reports:

1.  **Credit Card Transaction Report** -- analyzes revenue, transaction
    amount and count, interest earned, card categories, expenditure
    types, transaction channels, and quarterly performance.
2.  **Credit Card Customer Report** -- analyzes customer demographics,
    income, education, occupation, marital status, age groups,
    geographic distribution, and customer satisfaction.

The SQL script creates the database and tables, then imports the
transaction and customer CSV files into PostgreSQL. The resulting data
is used for analysis and dashboard reporting in Power BI.

## Technology Stack

-   **Database:** PostgreSQL
-   **Query Language:** SQL
-   **Data Visualization:** Microsoft Power BI
-   **Data Source:** CSV files
-   **Documentation & Version Control:** Git and GitHub

## End-to-End Project Workflow

``` text
Raw CSV Files
     |
     v
Data Import & Preparation
     |
     v
PostgreSQL Database
     |
     v
SQL Tables
(cc_detail and cust_detail)
     |
     v
Data Analysis & Power BI
     |
     +---------------------------+
     |                           |
     v                           v
Transaction Report         Customer Report
     |                           |
     +-------------+-------------+
                   |
                   v
          Business Insights
```

## Repository Structure

``` text
credit-card-financial-analytics/
│
├── SQL Query - Financial Dashboard Data.sql
│
├── Credit Card Financial Dashboard-Transaction.pdf
│
├── Credit Card Financial Dashboard-Customer.pdf
│
├── data/
│   ├── credit_card.csv
│   ├── customer.csv
│   ├── cc_add.csv
│   └── cust_add.csv
│
└── README.md
```

*The `data/` folder is a suggested organization for the source CSV
files. Add the files if you are permitted to share the dataset.*

## Database Design

The PostgreSQL database is named `ccdb` and contains two tables.

### 1. `cc_detail` -- Transaction Details

Stores credit card transaction and financial information.

  Column                  Description
  ----------------------- ----------------------------
  Client_Num              Customer/client identifier
  Card_Category           Credit card category
  Annual_Fees             Annual card fees
  Activation_30_Days      Activation indicator
  Customer_Acq_Cost       Customer acquisition cost
  Week_Start_Date         Week start date
  Week_Num                Week number
  Qtr                     Quarter
  current_year            Reporting year
  Credit_Limit            Credit limit
  Total_Revolving_Bal     Total revolving balance
  Total_Trans_Amt         Total transaction amount
  Total_Trans_Ct          Total transaction count
  Avg_Utilization_Ratio   Average credit utilization
  Use_Chip                Transaction method
  Exp_Type                Expenditure type
  Interest_Earned         Interest earned
  Delinquent_Acc          Delinquency indicator

### 2. `cust_detail` -- Customer Details

Stores customer demographic, employment, income, and satisfaction
information.

  Column                    Description
  ------------------------- ------------------------------
  Client_Num                Customer/client identifier
  Customer_Age              Customer age
  Gender                    Customer gender
  Dependent_Count           Number of dependents
  Education_Level           Education category
  Marital_Status            Marital status
  State_cd                  State code
  Zipcode                   Postal code
  Car_Owner                 Car ownership indicator
  House_Owner               House ownership indicator
  Personal_Loan             Personal loan indicator
  Contact                   Contact information/category
  Customer_Job              Customer occupation
  Income                    Customer income
  Cust_Satisfaction_Score   Customer satisfaction score

`Client_Num` is the common identifier in both tables and can be used to
relate customer and transaction information, subject to the uniqueness
and data-quality checks in the source data.

## SQL Implementation

The SQL script includes the following steps:

1.  Creates the `ccdb` database.
2.  Creates the `cc_detail` transaction table.
3.  Creates the `cust_detail` customer table.
4.  Imports the initial transaction and customer CSV files using
    PostgreSQL `COPY`.
5.  Sets the date style when required to handle date-format issues.
6.  Imports additional records, including the week-53 data files.

### Running the SQL Script

1.  Install PostgreSQL and open pgAdmin or a PostgreSQL SQL client.
2.  Create the database using the database creation statement.
3.  Connect to `ccdb`.
4.  Run the table creation statements.
5.  Update the CSV file paths in the `COPY` statements to match your
    computer.
6.  Run the data import statements.
7.  Verify the imported records using `SELECT` queries.

Example:

``` sql
SELECT * FROM cc_detail LIMIT 10;

SELECT * FROM cust_detail LIMIT 10;

SELECT COUNT(*) FROM cc_detail;

SELECT COUNT(*) FROM cust_detail;
```

### Important: CSV Import Path

Update paths such as:

``` sql
COPY cc_detail
FROM 'D:\credit_card.csv'
DELIMITER ','
CSV HEADER;
```

The PostgreSQL server must be able to access the specified file, and the
database user must have the required file access permissions.
Alternatively, use pgAdmin's Import/Export Data feature or PostgreSQL
`\copy` from `psql` for a client-side import.

### Date Format Handling

The supplied SQL script includes:

``` sql
SET datestyle TO 'ISO, DMY';
```

If date import fails, check the source CSV date values and ensure they
are valid and consistent with the selected date format before importing.

## Power BI Dashboards

### 1. Credit Card Transaction Report

The transaction dashboard presents financial performance and transaction
behaviour.

**Key performance indicators shown:**

-   Total Revenue: **55.4M**
-   Total Interest: **7.9M**
-   Transaction Amount: **45M**
-   Transaction Count: **657K**

**Visual analysis includes:**

-   Quarterly revenue and transaction count
-   Revenue by expenditure type
-   Revenue by education level
-   Revenue by customer job
-   Revenue by card category
-   Revenue by chip, swipe, and online transaction method
-   Customer acquisition cost by card category
-   Interest earned and annual fees by card category

### 2. Credit Card Customer Report

The customer dashboard focuses on customer demographics, income, and
revenue contribution.

**Key performance indicators shown:**

-   Total Revenue: **55.4M**
-   Total Interest: **7.9M**
-   Total Income: **577M**
-   Customer Satisfaction Score: **3.19**

**Visual analysis includes:**

-   Revenue by gender over time
-   Customer distribution by age group
-   Top five states by revenue
-   Revenue by salary group
-   Customer distribution by dependent count
-   Revenue by marital status
-   Revenue by education level
-   Revenue, transaction amount, and income by customer job

Both dashboards include interactive filters for relevant dimensions such
as quarter, week start date, gender, card category, and income group.

## Key Business Insights

The following observations are based on the values displayed in the
supplied dashboard reports.

### Transaction Dashboard

-   The dashboard reports total revenue of **55.4M** and total
    transaction count of **657K**.
-   Quarterly revenue is relatively consistent: Q1 **14.0M**, Q2
    **13.8M**, Q3 **14.2M**, and Q4 **13.4M**.
-   Swipe transactions contribute approximately **35M**, chip
    transactions **17M**, and online transactions **3M** in the
    displayed revenue breakdown.
-   Graduate customers contribute approximately **22M** in revenue by
    education level.
-   Bills are the leading expenditure category in the displayed chart,
    at approximately **14M**.
-   Blue cards account for the largest revenue contribution among the
    displayed card categories.

### Customer Dashboard

-   Total customer income is displayed as **577M**.
-   The customer satisfaction score is **3.19**.
-   The displayed gender revenue split is approximately **29.6M** and
    **25.8M**.
-   The 40--50 age group has the highest displayed revenue contribution
    among the age groups.
-   Self-employed customers and businessmen are among the leading
    customer job segments by revenue.
-   The dashboard compares customer revenue across states, salary
    groups, marital status, education levels, and dependent counts.

*Dashboard figures are displayed in abbreviated units (K/M) and reflect
the supplied report visuals. They are not independently recalculated
from the source CSV files.*

## Skills Demonstrated

-   SQL database and table creation
-   PostgreSQL data import using `COPY`
-   Relational data organization
-   CSV data handling
-   Financial and customer data analysis
-   KPI reporting
-   Power BI dashboard development
-   Data visualization and business insight communication

## Project Deliverables

-   PostgreSQL SQL script for database setup and CSV imports
-   Credit Card Transaction Report (PDF)
-   Credit Card Customer Report (PDF)
-   Interactive Power BI report, if the `.pbix` file is included in the
    repository

## Future Improvements

-   Add SQL queries for deeper customer segmentation and transaction
    analysis.
-   Perform data-quality checks for missing values, duplicates, and
    invalid records.
-   Document the Power BI data model and DAX measures.
-   Add the Power BI `.pbix` file and source CSV files where sharing is
    permitted.
-   Automate the data refresh and reporting workflow.

## Author

**Harsha Guchhait**

Computer Science & Engineering \| Data Analytics

Interested in Data Analytics, SQL, Python, and Business Intelligence.

------------------------------------------------------------------------

If you find this project useful, feel free to explore the repository and
connect with me on GitHub.

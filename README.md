# 🧹 Data Cleaning Using MySQL

## 📌 Project Overview

This project focuses on cleaning and preparing a real-world company layoffs dataset using **MySQL**. The main objective is to transform raw, inconsistent data into a clean and structured dataset that can be used for further Exploratory Data Analysis (EDA) and business intelligence.

The project follows a structured data-cleaning process using SQL queries, window functions, joins, and data manipulation techniques.

## 🎯 Project Objectives

- Identify and remove duplicate records.
- Standardize inconsistent data values.
- Handle missing and NULL values.
- Correct date formats and data types.
- Remove unnecessary rows and columns.
- Prepare a clean dataset for further analysis.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL | Data cleaning and transformation |
| MySQL Workbench | SQL query execution |
| SQL | Data manipulation and standardization |
| Kaggle | Dataset source |

## 📂 Dataset Information

**Dataset:** World Layoffs Dataset

**Source:** [Kaggle – Layoffs 2022 Dataset](https://www.kaggle.com/datasets/swaptr/layoffs-2022)

The dataset contains information about company layoffs across different industries and countries.

### Dataset Columns

- `company` – Name of the company.
- `location` – Company location.
- `industry` – Industry category.
- `total_laid_off` – Total employees laid off.
- `percentage_laid_off` – Percentage of workforce laid off.
- `date` – Date of layoffs.
- `stage` – Company funding stage.
- `country` – Country of the company.
- `funds_raised_millions` – Funds raised by the company in millions.

## 🔍 Data Cleaning Process

### 1. Creating a Staging Table

Created separate staging tables to preserve the original raw dataset and perform cleaning operations without modifying the original data.

- Used `CREATE TABLE LIKE`.
- Used `INSERT INTO SELECT` to copy the original records.

### 2. Removing Duplicate Records

Identified duplicate records using SQL window functions.

**SQL Concepts Used:**
- `ROW_NUMBER()`
- `PARTITION BY`
- Common Table Expressions (CTEs)
- `DELETE`

Removed duplicate records while preserving legitimate entries.

### 3. Standardizing Data

Cleaned inconsistent values across different columns.

**Operations performed:**

- Converted empty industry values into NULL.
- Populated missing industry values using self-joins where matching company records were available.
- Standardized industry names such as `Crypto Currency` and `CryptoCurrency` into `Crypto`.
- Removed unnecessary trailing periods from country names using `TRIM()`.

### 4. Handling Date Formats

Converted date values stored as text into the proper DATE data type.

**SQL Functions Used:**
- `STR_TO_DATE()`
- `ALTER TABLE`
- `MODIFY COLUMN`

This ensured that date values could be used correctly in future analysis.

### 5. Handling NULL Values

Identified missing values in important columns.

- Reviewed NULL values in `total_laid_off`.
- Reviewed NULL values in `percentage_laid_off`.
- Preserved NULL values in `funds_raised_millions` and other relevant fields where appropriate.

### 6. Removing Unnecessary Records and Columns

Removed records where both `total_laid_off` and `percentage_laid_off` were NULL because they did not provide useful layoff information.

Also removed the temporary `row_num` column after duplicate removal.

## 💡 SQL Skills Demonstrated

- Data Cleaning and Transformation
- Duplicate Detection and Removal
- Window Functions (`ROW_NUMBER`)
- Common Table Expressions (CTEs)
- Joins and Self-Joins
- NULL Value Handling
- Data Standardization
- String Functions (`TRIM`)
- Date Conversion (`STR_TO_DATE`)
- DDL and DML Commands
- Temporary Staging Tables
- Conditional Filtering (`WHERE`, `LIKE`, `IN`)

## 📁 Project Structure

```text
Data-Cleaning-Using-MySQL/
│
├── layoffs.csv
├── Data Cleaning using MySQL.sql
└── README.md
```

## 🚀 How to Run This Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open MySQL Workbench.

3. Create a database:

   ```sql
   CREATE DATABASE world_layoffs;
   USE world_layoffs;
   ```

4. Import the `layoffs.csv` dataset into a table named `layoffs`.

5. Open `Data Cleaning using MySQL.sql` in MySQL Workbench.

6. Execute the SQL queries step by step to perform the data-cleaning operations.

## 📊 Project Outcome

Successfully performed data cleaning on the World Layoffs dataset using MySQL.

The final cleaned dataset is more consistent and structured, making it suitable for further Exploratory Data Analysis (EDA), reporting, and business intelligence applications.

## 👨‍💻 Author

**Rohit Chaudhary**

- GitHub: [RohitChxudhary](https://github.com/RohitChxudhary)
- LinkedIn: [Rohit Chaudhary](https://www.linkedin.com/in/rohitchxudhary/)

---

⭐ If you find this project useful, consider giving this repository a star!

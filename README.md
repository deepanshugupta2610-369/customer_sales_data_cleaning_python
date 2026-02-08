# Data Cleaning & Quality Assurance Pipeline using Python

## Executive Summary
This project demonstrates the design and implementation of a robust, enterprise-grade data cleaning pipeline using Python and Pandas. The objective is to transform a highly inconsistent customer sales dataset into a reliable, analysis-ready asset suitable for business intelligence, reporting, and machine learning applications.
---

## Business Context
In corporate environments, raw data is collected from multiple heterogeneous sources such as CRMs, transactional systems, APIs, and external vendors. These datasets often contain missing values, logical inconsistencies, invalid data types, and duplication issues.

Poor data quality directly leads to:
- Incorrect insights
- Biased analytics
- Revenue leakage
- Reduced trust in data products

This project addresses these risks by implementing a structured data quality framework that enables reliable downstream analytics and decision-making.

---

## Dataset Overview
- **Source File:** `messy_customer_sales_data.csv`
- **Records:** ~10,200 customer entries
- **Columns:** 12

### Key Attributes
- Customer_ID  
- Name  
- Gender  
- Age  
- City  
- Country  
- Signup_Date  
- Last_Purchase_Date  
- Purchase_Amount  
- Feedback_Score  
- Email  
- Phone_Number  

### Data Types
- Numerical: Integer, Float  
- Categorical: Text  
- Temporal: Datetime  

---

## Identified Data Quality Issues

### 1. Missing Values
- ~10% missing in critical fields such as `Customer_ID` and `Gender`
- Significant null values in `City` and `Purchase_Amount`

### 2. Inconsistent Categorical Values
- `Gender` contained multiple representations (e.g., "Male", "m", "MALE", "f")
- `Country` had inconsistent spellings of the same country

### 3. Invalid Data Types
- `Age` stored as object due to string contamination (e.g., "51.0 years")
- Date fields stored as strings

### 4. Logical & Statistical Outliers
- Impossible age values (e.g., -10, 250)
- Negative purchase amounts

### 5. Duplicate Records
- Exact duplicates
- Near-duplicates introduced by formatting inconsistencies

---

## Data Cleaning Strategy & Methodology

The pipeline follows a structured, six-step industry lifecycle:

### 1. Inspection & Diagnosis
- Dataset profiling using `df.info()` and `df.describe()`
- Identification of null distributions, schema mismatches, and anomalies

### 2. Missing Data Treatment
- Dropped rows with missing primary keys (`Customer_ID`)
- Numerical features imputed using **median** to remain robust against skew
- Categorical features imputed using **mode**
- Time-series columns imputed using **forward fill (ffill)**

### 3. Standardization
- Unified casing and formatting using vectorised string operations
- Consolidated categorical noise via dictionary mapping

### 4. De-duplication
- Removal of exact duplicates
- Identification of hidden duplicates revealed post-standardization

### 5. Type Enforcement
- Regex-based extraction of numeric values from text fields
- Explicit casting of numerical and datetime columns

### 6. Outlier Management
- Business-rule validation (e.g., negative purchase values)
- Statistical filtering using Z-Score thresholds
- Sanity checks based on domain constraints

---

## Technical Implementation

### Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Regular Expressions (`re`)

## Validation & Quality Assurance

Data integrity was validated using a combination of visual and statistical techniques to ensure that cleaning operations improved data quality without introducing bias or unnecessary data loss.

### Validation Techniques
- Box plots to verify effective outlier detection and removal  
- Distribution comparisons before and after cleaning  
- Frequency analysis to confirm categorical consolidation  

These checks ensured that the cleaned dataset remained statistically sound, consistent, and representative of the original data.

---

## Results & Business Impact

- **Data Retention:** Preserved approximately **90% of records** (8,989 clean rows) by avoiding blind deletion strategies  
- **Schema Integrity:** All columns conform to appropriate data types, enabling seamless analytical workflows  
- **Consistency:** Reduced categorical fragmentation (e.g., `Gender` consolidated from 6 variants to 2 standard values)  
- **Reliability:** Eliminated logically invalid values such as negative purchase amounts and impossible age entries  

The final dataset is fully **analysis-ready** and suitable for reporting, dashboards, and predictive modeling.

---

## Key Learnings

- Blind `dropna()` operations can lead to significant information loss  
- Early standardization helps uncover hidden duplicates and inconsistencies  
- Domain context is critical for distinguishing true business outliers from data errors  

---

## Future Enhancements

- Implement predictive imputation using machine learning models  
- Introduce automated data validation rules using **Great Expectations**  
- Orchestrate the pipeline using **Apache Airflow** for production scalability  
- Integrate with enterprise data warehouses for end-to-end analytics workflows  

---

## Conclusion

This project demonstrates that data cleaning is not merely a preprocessing task, but a foundational layer of business intelligence. Reliable insights and trustworthy analytics are only possible when data quality is treated as a first-class engineering concern.

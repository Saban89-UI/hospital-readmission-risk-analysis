# Hospital Readmission Risk Analysis – Diabetes Dataset

**Project Status: Late Stage – SQL Analysis and Validation**

## 1. Project Overview

This project uses SQL to analyse hospital readmission patterns among diabetic patients.

The analysis explores patient demographics, clinical characteristics, hospital utilisation, medication-related information, admission types and discharge outcomes to understand factors associated with hospital readmission.

The project focuses on data cleaning, exploratory analysis, clinical outcome analysis and advanced SQL techniques.

## 2. Project Objectives

- Understand and explore the hospital encounter dataset.
- Clean missing and inconsistent values.
- Identify and investigate repeated patient encounters.
- Prepare the dataset for analysis.
- Analyse hospital readmission patterns.
- Explore readmission rates across patient age groups.
- Investigate the relationship between admission types and readmission.
- Examine diagnosis categories and readmission outcomes.
- Explore medication changes and readmission.
- Analyse discharge disposition and readmission patterns.

## 3. Dataset Overview

**Dataset:** Diabetes 130-US Hospitals, 1999–2008

- Original records: 101,766 encounters
- Original columns: 50
- Target variable: `readmitted`
- Unit of observation: Hospital encounter

### Key data categories

**Patient demographics**
- Race
- Gender
- Age

**Admission and discharge**
- Admission type
- Admission source
- Discharge disposition
- Time in hospital

**Clinical information**
- Primary, secondary and additional diagnoses
- Number of diagnoses
- Number of lab procedures
- Number of procedures

**Medication information**
- Number of medications
- Diabetes medications
- Insulin
- Medication changes
- Diabetes medication status

**Hospital utilisation**
- Previous inpatient visits
- Emergency visits
- Outpatient visits

## 4. Tools & Technologies

- SQL
- MySQL
- MySQL Workbench
- CSV datasets

## 5. SQL Concepts & Techniques Used

- Database creation and management
- Data exploration and filtering
- Data cleaning and NULL handling
- Missing value analysis
- Duplicate record identification
- Aggregate functions
- GROUP BY and HAVING
- CASE WHEN statements
- INNER JOIN
- Common Table Expressions (CTEs)
- Window functions: RANK() and NTILE()
- Conditional categorisation
- Readmission rate calculations

## 6. Analysis Performed

### Data Cleaning
- Identified missing values represented by '?'.
- Converted inconsistent missing-value representations into NULL.
- Calculated missing-value percentages.
- Investigated repeated patient encounters.
- Created a dataset retaining the first encounter per patient.
- Excluded selected discharge disposition categories representing expired or hospice-related outcomes.

### Exploratory Data Analysis
- Analysed overall readmission distribution.
- Examined readmission rates across age groups.
- Compared readmission rates by admission type.
- Investigated diagnosis categories associated with higher readmission rates.

### Advanced SQL Analysis
- Ranked medication counts within age groups using RANK().
- Categorised encounters using NTILE().
- Created medication burden and diagnosis complexity categories.
- Investigated the association between medication changes and readmission.
- Examined discharge disposition and readmission rates.
- Explored HbA1c testing status and readmission.

## 7. Key Findings

The following analyses are included in the SQL scripts:

1. Diagnosis categories and readmission rates.
2. Medication changes and readmission.
3. Discharge disposition and readmission.
4. HbA1c testing and readmission.
5. Age groups and readmission patterns.
6. Admission type and readmission patterns.

Detailed numerical findings and interpretations will be added after query validation.

## 8. Repository Structure

```text
hospital-readmission-risk-analysis/
│
├── README.md
│
├── data/
│   ├── diabetic_data.csv
│   └── IDS_mapping.csv
│
├── sql/
│   ├── diabetic_data_query.sql
│   └── Hospital_Readmission_Risk_Analysis.sql
│
├── results/
│
└── .gitignore
```

## 9. Project Status

The project is in its late stages. Data exploration, cleaning, readmission analysis and advanced SQL queries have been developed.

The remaining work involves validating the queries, reviewing the analytical results and documenting key findings.

## 10. Author

Pharmacy Graduate | Health Data Science | Healthcare Analytics | SQL | Clinical Data Analysis

# Airbnb Market Data Quality Assessment

A reusable data quality assessment framework developed using Airbnb datasets as part of the Expernetic Data Engineering assignment.

The project focuses on profiling datasets and evaluating key dimensions of data quality through automated analyses, validation checks, and report generation using Python and Jupyter Notebooks.

---

## Project Objectives

This project aimed to:

- Perform exploratory data profiling on Airbnb datasets.
- Analyse relationships between datasets and entities.
- Detect exact row duplicates.
- Identify outliers in key numerical attributes.
- Validate datasets against domain-specific business rules.
- Generate reusable reports and supporting documentation.

---

## Repository Structure

```
AIRBNB-MARKET/
│
├── data/
│   └── raw/
│       ├── calendar.csv
│       ├── calendar.csv.gz
│       ├── listings_detailed.csv.gz
│       ├── listings_summary.csv
│       ├── neighbourhoods.csv
│       ├── neighbourhoods.geojson
│       ├── reviews_detailed.csv.gz
│       └── reviews_summary.csv
│
├── notebooks/
│   ├── data_profiling.ipynb
│   ├── domain_validation.ipynb
│   ├── entity_relationship_analysis.ipynb
│   ├── outlier_detection.ipynb
│   └── row_duplicate_detection.ipynb
│
├── reports/
│   ├── data_profiling/
│   │   ├── calendar_metadata.xlsx
│   │   ├── listings_detailed_metadata.xlsx
│   │   ├── listings_summary_metadata.xlsx
│   │   ├── neighbourhoods_metadata.xlsx
│   │   ├── reviews_detailed_metadata.xlsx
│   │   └── reviews_summary_metadata.xlsx
│   │
│   ├── duplicates/
│   │   ├── calendar_row_duplicate_report.xlsx
│   │   ├── listings_detailed_row_duplicate_report.xlsx
│   │   ├── listings_summary_row_duplicate_report.xlsx
│   │   ├── neighbourhoods_row_duplicate_report.xlsx
│   │   ├── reviews_detailed_row_duplicate_report.xlsx
│   │   └── reviews_summary_row_duplicate_report.xlsx
│   │
│   ├── outliers/
│   │   ├── calendar_outlier_report.xlsx
│   │   ├── listings_detailed_outlier_report.xlsx
│   │   ├── listings_summary_outlier_report.xlsx
│   │   ├── reviews_detailed_outlier_report.xlsx
│   │   └── reviews_summary_outlier_report.xlsx
│   │
│   └── validation/
│       └── listings_detailed_validation_report.xlsx
│
├── user-guides/
│   ├── data_profiling.md
│   ├── domain_validation.md
│   ├── entity_relationship_analysis.md
│   ├── outlier_detection.md
│   └── row_duplicate_detection.md
│
├── Report_Airbnb.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Datasets

The analysis was conducted using Airbnb Open Data datasets representing different aspects of the Airbnb marketplace.

Datasets used include:

- Calendar
- Listings (Detailed)
- Listings (Summary)
- Neighbourhoods
- Reviews (Detailed)
- Reviews (Summary)

These datasets were analysed independently and collectively to understand their characteristics, relationships, and quality issues.

---

## Analysis Modules

### 1. Data Profiling

Exploratory analysis was performed to understand the structure and characteristics of each dataset.

The profiling process generated metadata reports containing information such as:

- Number of rows and columns
- Data types
- Missing values
- Unique value counts
- Descriptive statistics

Generated outputs:

- `calendar_metadata.xlsx`
- `listings_detailed_metadata.xlsx`
- `listings_summary_metadata.xlsx`
- `neighbourhoods_metadata.xlsx`
- `reviews_detailed_metadata.xlsx`
- `reviews_summary_metadata.xlsx`

---

### 2. Entity Relationship Analysis

This analysis examined relationships between datasets and identified how entities could be linked using common identifiers.

The notebook documents:

- Dataset dependencies
- Potential joins
- Primary entities
- Relationship assumptions

---

### 3. Row Duplicate Detection

Exact duplicate records were identified within each dataset to assess redundancy and potential quality issues.

Generated reports:

- `calendar_row_duplicate_report.xlsx`
- `listings_detailed_row_duplicate_report.xlsx`
- `listings_summary_row_duplicate_report.xlsx`
- `neighbourhoods_row_duplicate_report.xlsx`
- `reviews_detailed_row_duplicate_report.xlsx`
- `reviews_summary_row_duplicate_report.xlsx`

---

### 4. Outlier Detection

Outlier analysis was performed on numerical attributes to identify statistically unusual observations.

Examples include:

- Price anomalies
- Availability irregularities
- Extreme review counts

Generated reports:

- `calendar_outlier_report.xlsx`
- `listings_detailed_outlier_report.xlsx`
- `listings_summary_outlier_report.xlsx`
- `reviews_detailed_outlier_report.xlsx`
- `reviews_summary_outlier_report.xlsx`

---

### 5. Domain Validation

Domain validation rules were implemented to identify records that violate expected business constraints.

Examples of validation rules include:

- Prices cannot be negative.
- Latitude values must lie between -90 and 90.
- Longitude values must lie between -180 and 180.
- Availability values must remain within valid ranges.

Generated output:

- `listings_detailed_validation_report.xlsx`

---

## User Guides

Documentation has been provided for each notebook to support reproducibility and ease of use.

Available guides include:

- Data Profiling Guide
- Domain Validation Guide
- Entity Relationship Analysis Guide
- Outlier Detection Guide
- Row Duplicate Detection Guide

Each guide includes:

- Assignment objectives
- Configuration requirements
- Validation logic
- Generated outputs
- Result interpretation guidance
- Limitations

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- OpenPyXL

---

## Generated Outputs

This project produces reusable outputs including:

- Metadata reports
- Duplicate detection reports
- Outlier reports
- Validation reports
- User guides
- Final assignment documentation

---

## Final Report

The complete assignment report can be found in:

```
Report_Airbnb.pdf
```

The report summarises the methodology, engineering approach, findings, limitations, and recommendations derived from the analyses.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/AIRBNB-MARKET.git
cd AIRBNB-MARKET
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

1. Place the Airbnb datasets inside:

```
data/raw/
```

2. Launch Jupyter Notebook:

```bash
jupyter notebook
```

3. Execute the notebooks in the following order:

- `data_profiling.ipynb`
- `entity_relationship_analysis.ipynb`
- `row_duplicate_detection.ipynb`
- `outlier_detection.ipynb`
- `domain_validation.ipynb`

4. Generated reports will be saved under the `reports/` directory.

---

## Limitations

- Duplicate detection focuses on exact row duplication.
- Outlier detection identifies statistical anomalies and may not always indicate erroneous records.
- Validation rules reflect common Airbnb domain expectations and may require adaptation for other contexts.
- Findings depend on the quality and completeness of the source datasets.

---

## AI Usage Disclosure

Generative AI tools were used to assist with documentation refinement, report structuring, code explanation, and preparation of user guides. All analyses, validation logic, findings, and final outputs were reviewed and verified by the author before submission.

---

## Author

**Glamour**

Expernetic Data Engineering Assignment
=======
# airbnb-data-quality-assessment
Data quality assessment and validation framework 


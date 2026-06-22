# Data Profiling User Guide

## Purpose and Assignment Objective

The Data Profiling notebook was developed to automatically examine the structure and quality of each ingested dataset. It supports the assignment objective of profiling datasets and documenting their characteristics before analysis.

The notebook generates metadata reports that provide a comprehensive overview of each dataset.

---

## Required Configuration

Before running the notebook, update the dataset filename.

Example:

```python
file_name = "listings_detailed.csv.gz"
```

or

```python
file_name = "reviews_summary.csv"
```

The notebook supports both `.csv` and `.csv.gz` files.

---

## What the Notebook Does

The notebook automatically:

- Loads the selected dataset.
- Calculates the total number of rows and columns.
- Identifies the data type of each column.
- Computes the number and percentage of missing values.
- Determines column cardinality (distinct values).
- Calculates descriptive statistics for numeric fields.
- Captures representative sample values.
- Identifies candidate primary keys based on uniqueness.
- Exports the profiling results into an Excel report.

---

## Excel Outputs Produced

The notebook generates an Excel metadata report named:

```text
<dataset_name>_metadata.xlsx
```

Example:

```text
listings_detailed_metadata.xlsx
```

The report contains profiling information for every column in the dataset.

Typical fields include:

| Field | Description |
|---------|-------------|
| Column Name | Name of the attribute |
| Data Type | Inferred pandas data type |
| Non-Null Count | Number of populated values |
| Missing Count | Number of missing values |
| Missing Percentage | Percentage of missing values |
| Distinct Count | Number of unique values |
| Minimum Value | Lowest numeric value |
| Maximum Value | Highest numeric value |
| Sample Values | Example values from the column |
| Candidate Primary Key | Indicates potential unique identifiers |

---

## How to Interpret the Results

The metadata report can be used to:

- Understand the structure of unfamiliar datasets.
- Identify columns with substantial missing values.
- Detect highly unique fields that may function as identifiers.
- Review whether inferred data types match business expectations.
- Understand the distribution and range of numerical variables.
- Support downstream activities such as validation, cleaning, and analysis.

Columns with unusually high missing percentages should be investigated further before being used in analysis.

---

## Limitations

- The notebook profiles data but does not modify or clean it.
- Candidate primary keys are inferred based on uniqueness and require business validation.
- Sample values provide examples only and may not represent the full dataset.
- Profiling does not identify outliers or validate domain-specific rules.

---

## Example Usage

```python
file_name = "calendar.csv.gz"
```

Run all notebook cells.

Generated output:

```text
calendar_metadata.xlsx
```

The resulting metadata report can then be reviewed to assess data completeness, structure, and quality before proceeding to subsequent analytical tasks.
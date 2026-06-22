# Outlier Detection User Guide

## Purpose and Assignment Objective

The Outlier Detection notebook was developed to identify unusual observations within numerical variables. It supports the assignment objective of identifying outliers in key numerical fields before performing analysis.

The notebook automatically detects numeric columns, applies statistical outlier detection techniques, and documents the results in an Excel report.

---

## Required Configuration

Before running the notebook, update the dataset filename.

Example:

```python
file_name = "listings_detailed.csv.gz"
```

or

```python
file_name = "calendar.csv.gz"
```

The notebook supports both `.csv` and `.csv.gz` files.

---

## Outlier Detection Methodology

The notebook automatically performs the following steps:

### 1. Dataset Loading

The selected dataset is loaded from the raw data folder.

Supported formats:

- `.csv`
- `.csv.gz`

---

### 2. Numeric Column Identification

The notebook automatically identifies numerical attributes using pandas data type detection.

Examples of commonly detected fields include:

- price
- accommodates
- number_of_reviews
- availability_365
- minimum_nights
- maximum_nights
- review_scores_rating

No manual column selection is required.

---

### 3. Numeric Value Cleaning

Where necessary, the notebook converts formatted values into numeric representations by removing symbols such as:

- `$`
- `,`
- `%`

Example:

| Original Value | Converted Value |
|---------------|------------------|
| `$120.00` | 120 |
| `95%` | 95 |
| `1,250` | 1250 |

---

### 4. IQR-Based Outlier Detection

Outliers are identified using the **Interquartile Range (IQR) method**.

The following statistics are calculated for each numeric column:

```text
Q1 = 25th percentile
Q3 = 75th percentile
IQR = Q3 − Q1
```

The acceptable range is then defined as:

```text
Lower Bound = Q1 − (1.5 × IQR)

Upper Bound = Q3 + (1.5 × IQR)
```

Values outside these bounds are classified as outliers.

---

### Example

Suppose the values of a column are:

```text
50, 60, 65, 70, 72, 75, 80, 85, 300
```

The calculated bounds may be:

```text
Lower Bound = 37.5
Upper Bound = 107.5
```

Since:

```text
300 > 107.5
```

the value 300 is flagged as an outlier.

---

## Excel Outputs Produced

The notebook generates an Excel report named:

```text
<dataset_name>_outlier_report.xlsx
```

Example:

```text
listings_detailed_outlier_report.xlsx
```

The report contains two worksheets.

---

### 1. outlier_summary

Provides a summary of outlier statistics for each numerical field.

Typical fields include:

| Field | Description |
|---------|-------------|
| Column Name | Numeric attribute analysed |
| Data Type | Inferred data type |
| Non-Null Count | Number of valid observations |
| Missing Count | Number of missing values |
| Minimum Value | Smallest observed value |
| Maximum Value | Largest observed value |
| Q1 | First quartile |
| Median | Median value |
| Q3 | Third quartile |
| IQR | Interquartile range |
| Lower Bound | Lower outlier threshold |
| Upper Bound | Upper outlier threshold |
| Outlier Count | Number of detected outliers |
| Outlier Percentage | Percentage of outliers |

---

### 2. outlier_records

Contains the actual records identified as outliers.

Typical fields include:

| Field | Description |
|---------|-------------|
| Outlier Column | Field containing the outlier |
| Outlier Value | Value identified as unusual |
| Lower Bound | Minimum acceptable value |
| Upper Bound | Maximum acceptable value |

This allows analysts to investigate extreme observations individually.

---

## How to Interpret the Results

The outlier report should be used to identify variables containing unusually large or small values.

- Columns with high outlier percentages should be reviewed carefully.
- Outliers may indicate:
  - Data entry errors,
  - Extraction issues,
  - Exceptional business cases,
  - Genuine extreme observations.

Outliers should not be removed automatically without considering their business context.

For example:

- Extremely expensive listings may represent luxury properties rather than errors.
- High review counts may reflect popular listings rather than anomalies.

---

## Limitations

- The notebook uses the IQR method only.
- Statistical outliers are not necessarily invalid records.
- The method may identify many observations as outliers in highly skewed distributions.
- Contextual and business interpretation is required before deciding whether to retain or remove detected outliers.

---

## Example Usage

```python
file_name = "listings_summary.csv"
```

Run all notebook cells.

Generated output:

```text
listings_summary_outlier_report.xlsx
```

The resulting report can then be reviewed to understand the distribution of numerical variables and investigate unusual observations prior to analysis.
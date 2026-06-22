# Row Duplicate Detection User Guide

## Purpose and Assignment Objective

The Row Duplicate Detection notebook was developed to identify **exact duplicate records** within the datasets. It supports the assignment objective of detecting and documenting duplicate records using deterministic matching techniques.

The notebook compares complete rows across all columns and identifies records that are identical in every attribute.

---

## Required Configuration

Before running the notebook, update the dataset filename.

Example:

```python
file_name = "listings_summary.csv"
```

or

```python
file_name = "reviews_detailed.csv.gz"
```

The notebook supports both `.csv` and `.csv.gz` files.

---

## Duplicate Detection Methodology

The notebook performs duplicate detection using deterministic full-row comparisons.

### 1. Dataset Loading

The selected dataset is loaded from the raw data folder.

Supported formats:

- `.csv`
- `.csv.gz`

The notebook then reports:

- Total number of rows
- Total number of columns

---

### 2. Exact Duplicate Detection

Duplicate detection is performed using:

```python
df.duplicated()
```

Two measures of duplication are calculated.

---

### Duplicate Group Rows

The notebook identifies all rows involved in duplicate groups using:

```python
df.duplicated(keep=False)
```

This marks every occurrence of duplicated records.

#### Example

Original dataset:

| Row | Listing ID | Price |
|------|------------|--------|
| 1 | 1001 | 150 |
| 2 | 1002 | 80 |
| 3 | 1001 | 150 |

Rows 1 and 3 are exact duplicates.

Result:

```text
Rows involved in duplicate groups = 2
```

---

### Extra Duplicate Rows

The notebook also calculates additional duplicate occurrences using:

```python
df.duplicated(keep="first")
```

Only subsequent occurrences are counted.

Using the previous example:

```text
Extra duplicate rows = 1
```

This represents the number of duplicate records that would be removed if deduplication were performed.

---

### 3. Duplicate Group Identification

Rows with identical values across every column are assigned a duplicate group identifier.

Example:

| Duplicate Group ID | Original Row |
|-------------------|---------------|
| 1 | 0 |
| 1 | 2 |

This enables duplicate records to be traced back to their original positions within the dataset.

---

## Excel Outputs Produced

The notebook generates an Excel report named:

```text
<dataset_name>_row_duplicate_report.xlsx
```

Example:

```text
reviews_detailed_row_duplicate_report.xlsx
```

The report contains three worksheets.

---

### 1. overall_summary

Provides high-level duplication statistics.

Typical fields include:

| Field | Description |
|---------|-------------|
| File Name | Dataset analysed |
| Total Rows | Number of records |
| Total Columns | Number of attributes |
| Duplicate Groups | Number of duplicate clusters |
| Rows in Duplicate Groups | Total rows involved in duplicates |
| Extra Duplicate Rows | Duplicate occurrences excluding originals |
| Duplicate Percentage | Percentage of duplicated records |

---

### 2. duplicate_group_summary

Summarises the size of each duplicate group.

Example:

| Duplicate Group ID | Duplicate Row Count |
|-------------------|----------------------|
| 1 | 2 |
| 2 | 3 |

This helps determine whether duplication occurs in isolated pairs or larger clusters.

---

### 3. duplicate_records

Contains the actual duplicated rows identified during analysis.

Additional fields include:

| Field | Description |
|---------|-------------|
| `_duplicate_group_id` | Identifier assigned to each duplicate group |
| `_original_row_number` | Original row position in the dataset |

These fields facilitate further investigation and traceability.

---

## How to Interpret the Results

The duplicate report should be reviewed to determine whether exact duplicate records exist.

### No Duplicates Found

If:

```text
Extra Duplicate Rows = 0
```

then the dataset contains no exact duplicate records.

---

### Duplicates Found

If duplicates are identified:

- Review the affected records.
- Investigate whether duplicates resulted from repeated ingestion or processing errors.
- Determine whether duplicate records should be retained or removed based on business context.

The notebook documents duplicates but does not alter the source dataset.

---

## Limitations

- Only exact duplicate rows are detected.
- Near duplicates containing minor variations are not identified.
- The notebook does not perform fuzzy matching or similarity-based comparisons.
- Duplicate records are documented but not automatically removed.
- Business review is required before deduplication decisions are made.

---

## Example Usage

```python
file_name = "reviews_summary.csv"
```

Run all notebook cells.

Generated output:

```text
reviews_summary_row_duplicate_report.xlsx
```

The resulting report can then be used to assess whether duplicate records exist and determine whether corrective actions are necessary before further analysis.
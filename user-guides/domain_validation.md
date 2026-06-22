# Domain Validation User Guide

## Purpose and Assignment Objective

The Domain Validation notebook was developed to assess whether the datasets conform to expected business and domain rules defined by the official Inside Airbnb data dictionary. It supports the assignment objective of validating data against domain expectations before analysis.

The notebook automatically identifies applicable rules, checks for violations, and documents invalid records in an Excel report.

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

## Validation Rules Applied

The notebook automatically applies validation rules based on the columns present in the selected dataset.

### Geographic Fields

| Column | Rule |
|----------|---------|
| latitude | Must be between -90 and 90 |
| longitude | Must be between -180 and 180 |

---

### Price and Revenue Fields

Applied to columns containing terms such as:

- price
- adjusted_price
- weekly_price
- monthly_price
- estimated_revenue

Rule:

```text
Value must be greater than or equal to 0.
```

---

### Availability Fields

| Column | Valid Range |
|----------|-------------|
| availability_30 | 0–30 |
| availability_60 | 0–60 |
| availability_90 | 0–90 |
| availability_365 | 0–365 |

---

### Count Fields

Applied to fields such as:

- accommodates
- bedrooms
- bathrooms
- beds
- number_of_reviews
- host_listings_count
- minimum_nights
- maximum_nights

Rule:

```text
Values cannot be negative.
```

---

### Percentage Fields

Applied to:

- host_response_rate
- host_acceptance_rate

Rule:

```text
Values must be between 0 and 100.
```

---

### Review Scores

| Field | Valid Range |
|---------|-------------|
| review_scores_rating | 0–100 |
| Review sub-scores | 0–10 |

---

### Boolean Fields

Applied to fields such as:

- instant_bookable
- host_is_superhost
- has_availability

Allowed values:

```text
t, f, true, false
```

---

### Identifier Fields

Applied to:

- id
- listing_id
- host_id
- reviewer_id

Rules:

- Cannot be null
- Must be positive
- Primary identifiers should be unique

---

### Date Fields

Date attributes must:

- Be successfully parsed as dates
- Not occur in the future

---

## Excel Outputs Produced

The notebook generates a validation report named:

```text
<dataset_name>_validation_report.xlsx
```

Example:

```text
listings_detailed_validation_report.xlsx
```

The report contains three worksheets.

### 1. validation_summary

Provides an overview of all validation checks.

| Field | Description |
|---------|-------------|
| Column Name | Field being validated |
| Rule Applied | Validation condition |
| Invalid Count | Number of failed records |
| Invalid Percentage | Percentage of failures |
| Status | Pass or Fail |

---

### 2. invalid_records

Lists records that violate validation rules.

Typical fields include:

| Field | Description |
|---------|-------------|
| Row Number | Original row position |
| Column Name | Field containing the issue |
| Invalid Value | Original value |
| Violated Rule | Validation rule breached |

---

### 3. rule_catalog

Documents all validation rules applied.

| Field | Description |
|---------|-------------|
| Rule Category | Validation type |
| Column Name | Field validated |
| Rule | Applied condition |
| Business Reason | Justification for the rule |

---

## How to Interpret the Results

The validation report should be reviewed to identify records that violate expected business rules.

- Columns with a **Pass** status indicate no violations were detected.
- Columns with a **Fail** status require further investigation.
- Invalid records should be reviewed before deciding whether to correct, exclude, or retain them.
- Violations may indicate data quality issues, extraction problems, or exceptional business scenarios.

The report provides transparency by documenting issues rather than automatically modifying the data.

---

## Limitations

- The notebook documents invalid records but does not automatically correct or remove them.
- Validation rules are based on available domain knowledge and the official data dictionary.
- Certain exceptional cases may appear invalid despite representing legitimate business situations.
- Primary key uniqueness checks should be interpreted alongside relationship analysis.

---

## Example Usage

```python
file_name = "listings_summary.csv"
```

Run all notebook cells.

Generated output:

```text
listings_summary_validation_report.xlsx
```

The resulting report can then be reviewed to assess whether the dataset conforms to expected Airbnb business rules before further analysis or modelling.
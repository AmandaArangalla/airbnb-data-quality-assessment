# Entity Relationship Analysis User Guide

## Purpose and Assignment Objective

The Entity Relationship Analysis notebook was developed to identify and validate relationships between the datasets. It supports the assignment objective of mapping relationships between files and identifying primary and foreign keys where applicable.

The notebook analyses dataset structures, detects candidate keys, and evaluates referential integrity across related datasets.

---

## Required Configuration

Before running the notebook, update the dataset references required for the analysis.

Typical datasets include:

```python
listings_detailed.csv.gz
reviews_detailed.csv.gz
calendar.csv.gz
neighbourhoods.csv
```

The notebook supports both `.csv` and `.csv.gz` files.

---

## Relationship Analysis Methodology

The notebook performs relationship analysis using a combination of metadata inspection, uniqueness checks, and key validation.

### 1. Dataset Loading

The required datasets are loaded into memory.

Examples include:

- Listings datasets
- Reviews datasets
- Calendar datasets
- Neighbourhood lookup tables

The notebook then reports:

- Number of rows
- Number of columns
- Dataset availability

---

### 2. Candidate Primary Key Identification

Potential primary keys are identified by evaluating whether a column contains unique, non-null values.

Examples include:

| Dataset | Candidate Primary Key |
|-----------|-----------------------|
| Listings | id |
| Reviews | id (if available) |
| Neighbourhoods | neighbourhood |

A field is considered a candidate primary key when:

```text
Distinct Values = Total Non-Null Values
```

---

### 3. Foreign Key Detection

The notebook identifies potential foreign keys by matching related identifiers across datasets.

Examples include:

| Parent Dataset | Child Dataset | Foreign Key |
|----------------|----------------|-------------|
| Listings | Reviews | listing_id |
| Listings | Calendar | listing_id |
| Hosts | Listings | host_id |

These relationships are validated using membership checks.

---

### 4. Referential Integrity Validation

The notebook verifies whether foreign key values exist within the corresponding parent dataset.

Example:

For:

```text
reviews.listing_id
```

the notebook checks whether:

```text
reviews.listing_id ∈ listings.id
```

Records without matching parent keys are documented as referential integrity violations.

---

### 5. Relationship Mapping

Validated relationships are summarised to support the development of an Entity Relationship Diagram (ERD).

Examples of expected relationships include:

```text
Host (1) ──────< Listing (Many)

Listing (1) ──────< Review (Many)

Listing (1) ──────< Calendar (Many)

Neighbourhood (1) ──────< Listing (Many)
```

These relationships describe how the Airbnb entities interact.

---

## Outputs Produced

The notebook generates relationship summaries and supporting validation outputs.

Typical outputs include:

### Relationship Summary

| Field | Description |
|---------|-------------|
| Parent Dataset | Referenced dataset |
| Parent Key | Primary key candidate |
| Child Dataset | Related dataset |
| Foreign Key | Referencing field |
| Validation Status | Pass or Fail |
| Missing References | Number of unmatched values |

---

### Referential Integrity Report

Documents records that violate expected relationships.

Typical fields include:

| Field | Description |
|---------|-------------|
| Child Dataset | Dataset containing the issue |
| Foreign Key Value | Unmatched identifier |
| Expected Parent Dataset | Referenced dataset |

---

### ERD Support Information

Provides validated relationships that can be used to construct an Entity Relationship Diagram.

---

## How to Interpret the Results

The relationship report should be reviewed to understand how datasets are connected and whether the relationships are valid.

### Valid Relationships

If all foreign key values exist within the corresponding parent dataset:

```text
Validation Status = Pass
```

This indicates that referential integrity has been maintained.

---

### Invalid Relationships

If unmatched foreign key values are detected:

```text
Validation Status = Fail
```

Possible causes include:

- Missing parent records,
- Incomplete data extraction,
- Ingestion issues,
- Incorrect key assumptions.

These cases should be investigated before proceeding with integrated analyses.

---

## Limitations

- Candidate primary keys are inferred and require business validation.
- Relationship detection is based on available datasets and naming conventions.
- Missing references do not always indicate errors and may arise from snapshot-based collection.
- The notebook validates relationships but does not automatically correct integrity violations.

---

## Example Usage

Use the notebook with the Paris Inside Airbnb datasets:

```python
Listings Dataset:
listings_detailed.csv.gz

Reviews Dataset:
reviews_detailed.csv.gz

Calendar Dataset:
calendar.csv.gz
```

Run all notebook cells.

The resulting outputs can then be used to:

- Identify primary and foreign keys,
- Assess referential integrity,
- Understand dataset dependencies,
- Support ERD development,
- Improve confidence in downstream analyses.

By validating relationships before analysis, the notebook helps ensure that conclusions derived from combined datasets are based on structurally consistent data.
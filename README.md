# HMDA Mortgage Lending Analysis

Public portfolio copy of an LSE DS202 group project on mortgage discrimination in Pennsylvania.

The project links 2024 Home Mortgage Disclosure Act (HMDA) loan-level data with historical HOLC redlining boundaries to ask whether historical mortgage discrimination still predicts racial disparities in modern mortgage outcomes.

This public version includes the Quarto analysis and styling, but excludes private classroom history, raw data, rendered HTML, and individual teammate reflection files.

## Research Question

Does historical mortgage discrimination through redlining still impact racial disparities in mortgage outcomes in 2024?

## Methods

- Loan-level HMDA analysis for Pennsylvania
- Data cleaning and feature engineering in R
- Logistic regression with progressively richer controls
- Interaction models for race, applicant characteristics, and financial variables
- HOLC grade analysis linking historical redlining areas to modern outcomes
- Unsupervised clustering of tract-level lending patterns
- Adjusted Rand Index checks to compare modern lending clusters with historical HOLC boundaries
- Decision tree analysis to visualize lending decision pathways

## Key Analytical Pieces

- **Baseline regression framework:** tests whether approval disparities persist after adding demographic, financial, neighborhood, and interaction controls.
- **Redlining comparison:** evaluates whether HOLC grades remain predictive of 2024 lending outcomes.
- **Spatial-pattern check:** uses clustering and ARI to ask whether current lending geography reproduces 1930s redlining boundaries.
- **Decision-tree layer:** provides an interpretable view of where borrower and neighborhood variables enter approval decisions.

## Files

```text
hmda_mortgage_lending_analysis.qmd   # main Quarto report
styles.css                          # report styling
```

## Reproduce

The raw data is not committed. To reproduce the analysis:

1. Download Pennsylvania 2024 HMDA data from the CFPB/FFIEC HMDA data browser.
2. Save it as:

```text
data/state_PA.csv
```

3. Download HOLC redlining GeoJSON boundaries from Mapping Inequality.
4. Save them as:

```text
data/mappinginequality.json
```

5. Render the report:

```bash
quarto render hmda_mortgage_lending_analysis.qmd
```

The `data/` directory is intentionally ignored by git.

## Attribution

Originally completed as an LSE DS202 group project. Matthew Thoomkuzhy's main contributions were the progressive logistic regression framework and the unsupervised clustering/ARI analysis used to test whether modern lending patterns spatially reproduce historical HOLC boundaries. This repository is a sanitized public portfolio copy and does not modify or expose the original private group repository.

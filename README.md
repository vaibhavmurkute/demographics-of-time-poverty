# Demographics of Time Poverty: a Study of U.S. Time Use (2020-2024)

[![Report](https://img.shields.io/badge/Paper-PDF-blue)](report/Demographics-of-Time-Poverty.pdf) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Abstract

*Time poverty is taken here as a joint deficit in two daily time composites, personal care and leisure. On pooled American Time Use Survey data for 2020 through 2024, comprising 42,222 person-day records, a record is classified as time poor when both composites fall at or below their pooled 25th percentiles, 190 and 575 minutes. Annual prevalence lies between 6.84% and 7.40%, and a Pearson χ² test of prevalence against year gives χ² = 3.246 on 4 degrees of freedom (p = 0.5176), which provides no evidence against constant prevalence across the period. The Mantel–Haenszel common odds ratio for being time poor, male relative to female, is 1.267 with 95% confidence interval [1.176, 1.365] (χ²_MH = 38.935, p = 4.381 × 10⁻¹⁰); the five stratum-specific odds ratios lie between 1.129 and 1.358. The quantities reported describe the unweighted pooled sample of diary days under a threshold fixed on the pooled distribution.*

## Report

- **[Full Report (PDF)](report/Demographics-of-Time-Poverty.pdf)**

---

## Data

This study uses data from the **American Time Use Survey [(ATUS)](https://www.bls.gov/tus/)**.

* **Source**: U.S. Bureau of Labor Statistics (via [IPUMS ATUS](https://www.atusdata.org/atus/))
* **Description**: ATUS provides nationally representative data on how individuals in the United States allocate their time across daily activities.
* **Access**: Data were processed using the `ipumsr` R package.

> **Note**: Users wishing to reproduce the analysis must obtain ATUS data directly from IPUMS and comply with their data use agreement.

---

## Code Artifact

The `code/` directory contains all scripts used for data cleaning, analysis, and result generation.

### Programming Language

* **R**

### Required R Libraries

The following R packages are required to run the code:

* **ipumsr** — for reading and processing IPUMS ATUS extracts
* **dplyr** — for data manipulation and transformation
* **janitor** — for data cleaning and variable name standardization

You can install the required libraries using:

```r
install.packages(c("ipumsr", "dplyr", "janitor"))
```

### Reproducibility Notes

* Code was developed and tested using R version 4.5.2.
* File paths and data locations may need to be updated depending on your local setup.

---

## File Structure

```text
demographics-of-time-poverty/
├─ README.md           										# This document
├─ LICENSE             										# MIT — applies to code
├─ LICENSE-CC-BY-4.0         								# CC BY 4.0 — applies to report and non-code
├─ CITATION.cff         									# Citation metadata
├─ report/
│  ├─ Demographics-of-Time-Poverty.pdf   					# Full report
├─ code/               										# Analysis scripts
│  ├─ gender_timepoverty_association_chi2_test.r
│  ├─ stratified_gender_timepoverty_mh_test.r
│  ├─ timepoverty_prevalence_trend_over_years_chi2_test.r
```

---

## License

* **Report and documentation**: Creative Commons Attribution 4.0 International [(CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
* **Code**: MIT License

---

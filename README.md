
# DS-A1: Data Provenance and Measurement Audit

## Project Overview

This project performs a data provenance and measurement audit of
The First LHAASO Catalog of Gamma-Ray Sources.

The analysis focuses on dataset structure, missing values, duplicate
records, numerical ranges, detector/model components, measurement
availability, statistical distributions, and selection bias.

## Research Question

How are the reported spectral characteristics of gamma-ray sources
distributed in the first LHAASO catalog, and what limitations in source
selection, measurement uncertainty, and detector response affect their
interpretation?

## Dataset

- Dataset: The First LHAASO Catalog of Gamma-Ray Sources
- DOI: 10.12149/100752
- Official record: https://nadc.china-vo.org/res/r100752/?lang=en
- Catalog entries: 90
- Original catalog columns: 35
- Processed audit dataset columns: 44

The catalog file used in this project was obtained through a
Gammapy-data mirror. The original NADC record is cited as the
catalog's official source. The mirror's redistribution terms
should be checked independently.

## Main Analysis

1. Data loading and preprocessing
2. Dataset schema and data-quality audit
3. Missing-value and duplicate analysis
4. Numerical range and infinite-value checks
5. WCDA and KM2A component analysis
6. Paired measurement comparisons
7. Spectral normalization distribution and skewness
8. Extreme-value inspection
9. Detection-statistic availability
10. Selection bias and potential leakage assessment

## Repository Structure

- `data/raw/` — original catalog file
- `data/processed/` — cleaned analysis dataset
- `DATA_CARD.md` — dataset documentation
- `data_dictionary.csv` — column-level technical dictionary
- `DGP_PROVENANCE.md` — conceptual data-generating process
- `SELECTION_BIAS.md` — bias counterexample and prohibited claim
- `AI_USE_LOG.md` — AI assistance and independent verification
- `SHA256.txt` — original dataset checksum
- `REPRODUCIBILITY_MANIFEST.md` — file and environment inventory
- `notebooks/` — executable analysis notebook
- `reports/` — final report

## Important Limitation

The 90 catalog entries are selected detected sources. Their reported
properties should not be interpreted as an unbiased representation
of all gamma-ray sources in the universe.

Raw normalization values from different detector components should
not be directly compared without accounting for their different
spectral reference conventions and energy responses.

## Reproducibility

Run the notebook from beginning to end in a Python environment
with the required dependencies installed. The notebook should
reproduce the reported outputs from the frozen input dataset.

## License and Attribution

Refer to the official NADC catalog record and the terms of the
specific mirror file before redistributing the dataset.

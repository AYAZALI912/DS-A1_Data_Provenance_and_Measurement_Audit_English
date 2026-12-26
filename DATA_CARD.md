
# DATA CARD

## Dataset identification
- **Dataset:** The First LHAASO Catalog of Gamma-Ray Sources
- **DOI:** 10.12149/100752
- **Publisher:** National Astronomical Data Center (NADC)
- **Publication date:** 21 June 2023
- **Catalog size:** 90 source entries
- **Processed dataset dimensions:** 90 rows × 44 columns

## Intended use
Descriptive analysis and data-quality auditing of reported gamma-ray source
measurements, including spectral parameters, detector/model components,
measurement availability, and statistical distributions.

## Data limitations
- The catalog contains selected detected sources, not the complete population
  of gamma-ray sources.
- Detector components have different response and energy characteristics.
- Some measurement and upper-limit fields contain missing values.
- Raw normalization values should not be directly compared across detector
  systems without considering their reference-energy conventions.
- Missing values have not automatically been interpreted as zero.

## Unit of analysis
One catalog source entry.

## Processing
The original catalog table was loaded, byte-string fields were decoded where
necessary, and a cleaned analysis copy was prepared. Additional audit variables
may be present in the processed dataset.

## Ethical and scientific considerations
The analysis should not be used to claim that the selected catalog represents
all gamma-ray sources or that differences between detector components
necessarily indicate differences in detector performance.

## Source and licensing
Official catalog record: https://nadc.china-vo.org/res/r100752/?lang=en

The NADC record identifies the catalog as CC BY 4.0. The file used in this
project was obtained through a Gammapy-data mirror. The mirror's own file
redistribution terms should be checked separately before redistributing it.

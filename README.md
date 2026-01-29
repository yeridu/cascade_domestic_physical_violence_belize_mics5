# MICS5 Belize: Intersectional Priority Framework for PDV Prevention

## Overview

This repository contains the analysis code for the study "An Intersectional Priority Framework for Identifying Intervention Targets in Attitudinal Violence Prevention: Evidence from Belize MICS5 (2015-2016)."

The analysis introduces a novel cascade framework to identify where risk for endorsing physical domestic violence (PDV) concentrates across demographic intersections, enabling targeted prevention interventions.

## Key Features

- **Survey-Weighted Analysis**: Proper implementation of complex survey design using the `survey` package
- **Multiple Imputation with Rubin's Rules**: Correct pooling of estimates across imputed datasets
- **Intersectional Cascade Analysis**: Novel visualization showing cumulative risk concentration
- **Reproducible Research**: Uses `here()` for portable file paths

## Repository Structure

```
mics5_belize/
├── .here                    # Project root marker
├── .gitignore               # Git ignore rules
├── mics5_belize.Rproj       # RStudio project file
├── mics5_belize_1.Rmd       # Main analysis script
├── README.md                # This file
├── data/
│   ├── raw/                 # MICS5 SPSS files (not tracked)
│   │   └── README.md        # Instructions for obtaining data
│   └── processed/           # Processed datasets (not tracked)
├── figures/                 # Output figures (not tracked)
├── outputs/                 # Output tables (not tracked)
├── R/                       # Helper functions
└── scripts/                 # Additional scripts
```

## Data Availability

This analysis uses data from the **Belize Multiple Indicator Cluster Survey 2015-2016 (MICS5)**.

### How to Obtain the Data

1. Visit the [UNICEF MICS Survey Finder](https://mics.unicef.org/surveys)
2. Search for "Belize" and select the MICS5 (2015-2016) survey
3. Register and request access to the datasets
4. Once approved, download the following SPSS files:
   - `hh.sav` - Household questionnaire
   - `hl.sav` - Household listing
   - `wm.sav` - Women's questionnaire (ages 15-49)
   - `mn.sav` - Men's questionnaire (ages 15-49)
   - `bh.sav` - Birth history
   - `ch.sav` - Children under 5
5. Place the files in the `data/raw/` folder

**Note**: Due to data use agreements, the raw MICS data cannot be shared publicly in this repository.

## Requirements

### R Version
R >= 4.0.0

### Required Packages

```r
# Install required packages
install.packages(c(
  "here",        # Reproducible file paths
  "haven",       # Read SPSS files
  "dplyr",       # Data manipulation
  "tidyr",       # Data reshaping
  "forcats",     # Factor manipulation
  "labelled",    # Variable labels
  "naniar",      # Missing data analysis
  "mice",        # Multiple imputation
  "survey",      # Survey analysis
  "mitools",     # MI + survey combination
  "broom",       # Tidy model outputs
  "car",         # VIF calculation
  "ggplot2",     # Plotting
  "ggalluvial",  # Cascade diagrams
  "scales",      # Scale functions
  "flextable",   # Publication tables
  "officer",     # Word documents
  "modelsummary",# Regression tables
  "gtsummary"    # Descriptive tables
))
```

## Running the Analysis

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/mics5_belize.git
   ```

2. Open the RStudio project file (`mics5_belize.Rproj`)

3. Place the MICS5 data files in `data/raw/`

4. Open `mics5_belize_1.Rmd` and click "Knit" (or press Ctrl+Shift+K)

5. The analysis will generate:
   - HTML report in the project root
   - Tables in `outputs/` folder
   - Figures in `figures/` folder

## Expected Runtime

- Multiple imputation: 5-15 minutes (depending on hardware)
- Full analysis: 15-30 minutes

## Output Description

### Tables
- **Table 1**: Sample characteristics by PDV endorsement status
- **Table 2**: Primary model results (survey-weighted logistic regression)
- **Table 3**: Cascade summary showing risk concentration

### Figures
- **Figure 1**: Intersectional cascade bar chart
- **Figure 2**: Forest plot of adjusted odds ratios

## Citation

If you use this code, please cite:

```
Morales, M. (2025). An Intersectional Priority Framework for Identifying 
Intervention Targets in Attitudinal Violence Prevention: Evidence from 
Belize MICS5. [Journal Name], [Volume], [Pages].
```

## License

This code is released under the MIT License. See LICENSE file for details.

## Contact

For questions about this analysis, please contact:
- Mario Morales - [email address]

## Acknowledgments

- UNICEF for the MICS program
- Statistical Institute of Belize for data collection
- De La Rosa et al. (2024) for the cascade-of-care framework methodology

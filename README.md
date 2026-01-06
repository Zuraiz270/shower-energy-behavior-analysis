# Shower Energy Behavior Analysis

Statistical analysis of household shower behavior using R to evaluate the effectiveness of real-time feedback interventions for reducing energy and water consumption.

## Overview

This project examines whether real-time feedback during showers leads to measurable reductions in energy consumption. Using a controlled experimental design, households were assigned to treatment (with feedback) and control groups, and their shower behavior was tracked across baseline and intervention phases.

## Research Questions

| Task | Research Question | Hypothesis Type |
|------|-------------------|-----------------|
| 1 | Does real-time feedback reduce household energy consumption? | One-sided |
| 2 | Does income level affect water-saving behavior? | Two-sided |
| 3 | Are there gender differences in baseline shower volume? | Two-sided |

## Methodology

### Statistical Approach
- **Within-subject design**: Comparing changes from baseline to intervention rather than raw group means
- **Household-level aggregation**: Preventing pseudo-replication by analyzing at the unit of randomization
- **Welch's t-test**: Robust to unequal variances between groups

### Experimental Phases
- **Baseline**: Showers 2–11 (first shower excluded due to irregularities)
- **Intervention**: Shower 12 onwards

### Energy Calculation
```r
energy_kWh = (Volume × (Avgtemperature - 12) / 0.65) × 4.184 / 3600
```

## Data

| File | Description |
|------|-------------|
| `Shower_data.csv` | Individual shower records (volume, temperature, duration) |
| `Shower_survey_data.csv` | Household demographics (income, gender) |

**Note**: Data files are semicolon-delimited with decimal commas (European format).

## Project Structure

```
├── Zuraiz_2177213_ADAML2526_BE1.Rmd    # Main analysis script
├── Zuraiz_2177213_ADAML2526_BE1.pdf    # Compiled report
├── Shower_data.csv                      # Shower behavior data
├── Shower_survey_data.csv               # Survey responses
└── README.md
```

## Requirements

- R (≥ 4.0)
- R packages: `dplyr`, `tidyr`

```r
install.packages(c("dplyr", "tidyr"))
```

## Usage

1. Clone the repository
2. Open `Assignment 1.Rproj` in RStudio
3. Knit `Zuraiz_2177213_ADAML2526_BE1.Rmd` to generate the PDF report

## Key Findings

Results from hypothesis testing at α = 0.05:

1. **Feedback Effect**: Evaluated whether treatment group achieved greater energy savings than control
2. **Income Analysis**: Tested relationship between household income and conservation behavior
3. **Gender Comparison**: Assessed baseline shower volume differences between male and female participants

Detailed statistical output and interpretations are available in the compiled PDF report.

## License

This project was completed as coursework for ADAML (Applied Data Analytics and Machine Learning) at the University of Stuttgart, Winter 2025/26.

## Author

Zuraiz (Matriculation: 2177213)

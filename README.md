# Missing Data and Multiple Imputation in a Tinnitus Intervention Study

This project demonstrates a complete missing-data analysis workflow using **Multiple Imputation by Chained Equations (MICE)** in R. The analysis uses data from an Internet-based Cognitive Behavioral Therapy (**iCBT**) study for tinnitus and examines how substantial missing outcome data can affect statistical inference.

The project includes exploration of missingness patterns, assessment of the missing-data mechanism, multiple imputation, pooled regression modeling, diagnostic checks, and a sensitivity analysis comparing complete-case and multiply imputed results.

## Project Objectives

The analysis addresses two substantive research questions:

1. Does participation in an Internet-based Cognitive Behavioral Therapy (iCBT) program lead to greater reduction in tinnitus-related distress compared with a control group?
2. Which psychological and demographic characteristics are associated with improvement in tinnitus distress?

A major methodological objective is to evaluate how missing outcome data influence the conclusions of the study and to demonstrate an appropriate multiple-imputation workflow.

## Data

The dataset contains **142 participants** assigned to either an iCBT treatment group or a control group.

The primary outcome is **TFI_Reduction**, representing the change in Tinnitus Functional Index (TFI) score from pre-treatment to post-treatment. Higher values indicate greater improvement in tinnitus-related distress.

Predictors include:

* Treatment group
* Hearing Handicap Inventory score (HHI)
* Generalized Anxiety Disorder score (GAD)
* Patient Health Questionnaire score (PHQ)
* Insomnia Severity Index (ISI)
* Satisfaction With Life Scale (SWLS)
* Hyperacusis score
* Cognitive Failures Questionnaire score (CFQ)
* Gender
* Age
* Duration of tinnitus

## Missing-Data Problem

A substantial amount of outcome information was missing:

* **Post-TFI Score:** 60.56% missing
* **TFI_Reduction:** 60.56% missing
* **Other variables:** fully observed

Only **56 of the 142 participants** had complete TFI_Reduction values.

Because deleting incomplete observations would discard a large proportion of the sample, the analysis investigated the structure and mechanism of missingness before choosing an appropriate method for handling the missing values.

## Statistical Methods

### 1. Descriptive Analysis

Participant characteristics and study variables were summarized using:

* Means
* Standard deviations
* Ranges
* Frequencies
* Percentages
* Histograms
* Boxplots

### 2. Missingness Exploration

Missing-data patterns were evaluated using:

* Percentage of missing observations
* Missingness pattern tables
* Aggregate plots
* Data matrix plots
* Influx and outflux statistics

### 3. Missingness Mechanism

The missing-data mechanism was investigated using:

* **Little's MCAR test**
* Logistic regression predicting whether TFI_Reduction was missing
* Influx and outflux diagnostics

Little's MCAR test provided evidence against the assumption that the data were Missing Completely at Random (MCAR).

The subsequent analysis therefore proceeded using multiple imputation under a **Missing at Random (MAR) assumption**.

### 4. Multiple Imputation

Missing values were handled using **Multiple Imputation by Chained Equations (MICE)**.

The imputation procedure used:

* **60 multiple imputations**
* **20 iterations**
* Predictive Mean Matching (PMM) for continuous variables
* Pooling of estimates across imputed datasets using Rubin's Rules

### 5. Imputation Diagnostics

The quality and stability of the imputations were evaluated using:

* Trace plots
* Density plots
* Strip plots
* Comparison of observed and imputed distributions

These diagnostics were used to assess convergence and the plausibility of the imputed values.

### 6. Multiple Linear Regression

After imputation, multiple linear regression was used to model tinnitus improvement:

[
TFI_Reduction =
\beta_0 +
\beta_1 Group +
\beta_2 HHI +
\beta_3 GAD +
\beta_4 PHQ +
\beta_5 ISI +
\beta_6 SWLS +
\beta_7 Hyperacusis +
\beta_8 CFQ +
\beta_9 Gender +
\beta_{10} Age +
\beta_{11} Duration +
\epsilon
]

Regression models were estimated separately in each imputed dataset and then pooled.

Model diagnostics included:

* Variance Inflation Factors (VIF)
* Residual-versus-fitted plots
* Normal Q-Q plots
* Scale-location plots
* Influence diagnostics
* Tests of heteroscedasticity

## Sensitivity Analysis

To evaluate the impact of missing-data handling, two approaches were compared:

1. **Complete-case analysis**
2. **MICE multiple-imputation analysis**

Complete-case analysis reduced the usable sample from **142 to 56 participants**. Importantly, listwise deletion also removed nearly all observations from one study group, causing the treatment-group variable to become unusable in the complete-case regression.

The MICE approach retained the full sample structure and allowed treatment and control participants to remain represented in the analysis.

This comparison illustrates how complete-case analysis can substantially alter the structure of a dataset when missingness is extensive.

## Key Results

* Approximately **60.6%** of the post-treatment TFI outcome data were missing.
* Little's MCAR test indicated that the missingness was not consistent with MCAR.
* MICE successfully retained information from all **142 participants**.
* Imputation diagnostics showed stable and plausible imputed values.
* The estimated treatment effect from the pooled MICE regression was not statistically significant.
* None of the psychological or demographic covariates showed strong evidence of association with TFI reduction.
* Complete-case analysis resulted in substantial information loss and eliminated the ability to properly estimate the treatment-group effect.
* The sensitivity analysis demonstrated the importance of appropriately handling missing data rather than relying solely on listwise deletion.

## Repository Structure

```text
missing-data-multiple-imputation/
│
├── README.md
├── analysis.R
├── report.pdf
└── data/
    └── README.md
```

## Software

The analysis was conducted in **R**.

Key packages include:

* `tidyverse`
* `mice`
* `VIM`
* `naniar`
* `broom`
* `car`
* `lmtest`
* `sandwich`
* `psych`
* `ggplot2`

## Skills Demonstrated

This project demonstrates experience with:

* Missing-data diagnostics
* MCAR/MAR assessment
* Multiple Imputation by Chained Equations (MICE)
* Predictive Mean Matching
* Rubin's Rules
* Missingness visualization
* Multiple linear regression
* Regression diagnostics
* Sensitivity analysis
* Reproducible statistical analysis in R
* Analysis of behavioral and clinical research data

## Files

* **`analysis.R`** — R code for data preparation, missingness analysis, multiple imputation, regression modeling, diagnostics, and sensitivity analysis.
* **`report.pdf`** — Full statistical analysis report.
* **`data/README.md`** — Description of the dataset and information regarding data availability.

## Author

**Alberta A. Johnson**
Department of Applied Statistics and Research Methods
University of Northern Colorado

## Note

This repository is intended as a statistical portfolio project demonstrating practical methods for analyzing incomplete data. The analysis emphasizes how the choice of missing-data strategy can materially affect sample composition, statistical power, and the conclusions drawn from a study.

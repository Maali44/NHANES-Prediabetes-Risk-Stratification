# NHANES Prediabetes Risk Stratification

This repository contains the reproducibility code and analytical results for our study entitled:

**Multiclass Prediabetes Risk Stratification under Class Imbalance: A Temporal, Survey-Weighted Decision Curve Analysis of NHANES 2013–2023**

## About the Study

This study examines the use of routinely collected non-laboratory information to identify individuals at risk of prediabetes and diabetes-range glycemia. The analysis uses NHANES data from 2013 to 2023, with separate development and temporal evaluation cohorts.

The study focuses on probability calibration, decision curve analysis, and survey-weighted evaluation to assess the potential usefulness of risk-based laboratory referral.

## Repository Contents

- `NHANES Final Code.ipynb`: The final reproducibility notebook containing 17 executable code cells.
- `NHANES_RESEARCH_RESULTS_BACKUP_UPDATED (2).zip`: The research results archive required to run the notebook.
- `NHANES COMPACT OUTPUTS Final (1).zip`: The final analytical outputs, including tables, figures, and supporting results.

## How to Run the Notebook

1. Download the notebook and the research results archive.
2. Open the notebook in Google Colab.
3. Select **Run all** and upload the research results archive when requested.
4. Once execution is complete, download the generated `NHANES_COMPACT_OUTPUTS.zip` file.

The notebook reproduces and verifies archived analytical results and includes development-only recalibration and refitting for the fasting-subsample dual-boundary model. The primary model predictions remain unchanged.

## Data Source

The study uses publicly available data from the National Health and Nutrition Examination Survey (NHANES).

https://wwwn.cdc.gov/nchs/nhanes/default.aspx

## Authors

Maali Alshammari  
Yamen El Touati

Northern Border University, Saudi Arabia.

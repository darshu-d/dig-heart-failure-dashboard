# DIG Heart Failure Trial Dashboard

An interactive R Shiny dashboard for exploring the **Digitalis Investigation Group (DIG)** trial, which compared digoxin with placebo in 6,800 patients with heart failure.

**Live app:** *(https://2uxyn1-shivadarshini-28.shinyapps.io/shiny_app/)*

![Overview](docs/overview.png)

## Features

| Tab | What it shows |
|---|---|
| **Overview** | Total patients, survivors and deaths, and the age distribution by treatment arm |
| **Patient Data** | Searchable patient table |
| **Survival Analysis** | Kaplan-Meier curves by treatment with a log-rank p-value, a Cox model (treatment, age, sex) with hazard ratios and 95% CIs, a risk table and a downloadable KM plot |
| **Clinical Outcomes & Events** | Creatinine and potassium by arm, event rates (any hospitalisation, CV hospitalisation, worsening-HF hospitalisation, all-cause death), an outcomes summary table and an automatic plain-language interpretation |
| **Risk Factors** | Hypertension, blood pressure and BMI by arm, plus a baseline risk profile table |

The sidebar filters (treatment arm, sex, age group) update every tab live.

## What the data shows

| | Placebo (n = 3,403) | Digoxin (n = 3,397) |
|---|---:|---:|
| All-cause death | 35.1% | 34.8% |
| Hospitalised for worsening heart failure | 34.7% | **26.8%** |
| Any cardiovascular hospitalisation | 54.4% | 49.9% |

- Digoxin did **not** change mortality: the Kaplan-Meier curves overlap, with a log-rank p of 0.8.
- It **did** reduce hospitalisation for worsening heart failure. This matches the published DIG trial result.
- Female sex was associated with lower mortality (HR 0.84, 95% CI 0.76–0.93).

| Survival analysis | Clinical outcomes |
|---|---|
| ![](docs/survival_analysis.png) | ![](docs/clinical_outcomes.png) |

## Data

`DIG.csv` is the DIG trial **teaching dataset**: 6,800 patients and 72 variables, released by the NHLBI through BioLINCC. The teaching version is de-identified and slightly altered, so its results will not exactly match the published trial.

There are 33 potassium values below 2 or above 10 mEq/L, for example 0 and 434. These are not plausible, so they are treated as missing.

- The Digitalis Investigation Group. *The effect of digoxin on mortality and morbidity in patients with heart failure.* N Engl J Med 1997; 336: 525–533.

## Run locally

In R (4.x):

```r
install.packages(c("shiny", "dplyr", "ggplot2", "plotly", "DT", "survival", "survminer",
                   "bslib", "shinyWidgets", "shinycssloaders", "shinythemes", "tidyr", "scales"))
shiny::runApp()
```

Or open `dig-heart-failure-dashboard.Rproj` in RStudio, open `app.R` and click **Run App**.

## Project structure

```
├── app.R        # UI and server
├── DIG.csv      # DIG trial teaching dataset
├── www/         # logo
└── docs/        # screenshots
```

## Tools

R · Shiny · bslib · survival (Kaplan-Meier, Cox regression) · survminer · ggplot2 · plotly · DT · dplyr

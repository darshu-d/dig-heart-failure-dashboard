# DIG Heart Failure Trial Dashboard

I built this R Shiny dashboard as a course assignment, to explore the DIG trial, which compared digoxin with placebo in 6,800 heart failure patients.

Live app: https://2uxyn1-shivadarshini-28.shinyapps.io/shiny_app/

![Overview](docs/overview.png)

## What I did

- Built five tabs: an overview, a patient table, survival analysis, clinical outcomes and risk factors.
- Added filters for treatment arm, sex and age group that update every chart.
- Plotted Kaplan-Meier curves and fitted a Cox model for treatment, age and sex.
- Compared hospitalisation and death rates between the two arms.
- Cleaned the data, for example removing impossible potassium values such as 0 and 434.

## Results

- Digoxin did not change mortality (35.1% vs 34.8%, log-rank p = 0.8).
- It did reduce hospitalisation for worsening heart failure (26.8% vs 34.7%).
- Women had lower mortality than men (HR 0.84).

![Survival analysis](docs/survival_analysis.png)

## Tools

R, Shiny, survival, survminer, ggplot2, plotly, DT

## How to run

```r
install.packages(c("shiny", "dplyr", "ggplot2", "plotly", "DT", "survival", "survminer",
                   "bslib", "shinyWidgets", "shinycssloaders", "shinythemes", "tidyr", "scales"))
shiny::runApp()
```

## Notes

- `DIG.csv` is the NHLBI teaching version of the DIG trial data. It has been slightly changed, so the results won't exactly match the published trial.

# AIDS Survival Analysis and Joint Modeling

This repository contains my Directed Reading Program (DRP) final project on survival analysis and joint modeling using an AIDS clinical trial dataset from the `JM` package in R.

## Project Overview

AIDS is a serious infectious disease caused by the human immunodeficiency virus (HIV). HIV attacks the immune system by infecting and reducing CD4+ T cells, which are important for immune response.

In this project, I analyze data from a randomized clinical trial comparing two antiretroviral drugs: didanosine (`ddI`) and zalcitabine (`ddC`). The patients in the study had failed or were intolerant of zidovudine (`AZT`) therapy.

The main goal of this project is to evaluate survival outcomes and study how baseline clinical variables and longitudinal CD4 measurements are associated with mortality risk.

## Research Questions

This project focuses on the following questions:

1. Do survival outcomes differ between the `ddI` and `ddC` treatment groups?
2. Are baseline variables such as gender, previous opportunistic infection, and AZT history associated with mortality?
3. How are longitudinal CD4 measurements related to the risk of death?
4. How does joint modeling improve the analysis compared with a standard Cox proportional hazards model?

## Methods

The analysis includes:

* Descriptive summary of patient characteristics
* Kaplan-Meier survival curves
* Log-rank tests
* Cox proportional hazards model
* Proportional hazards diagnostics
* Linear mixed-effects model for longitudinal CD4 trajectories
* Joint model for longitudinal CD4 measurements and survival outcomes

## Dataset

The data come from the `aids` and `aids.id` datasets in the R package `JM`.

Important variables include:

* `Time`: survival time
* `death`: event indicator
* `drug`: treatment group, either `ddI` or `ddC`
* `gender`: patient gender
* `prevOI`: previous AIDS diagnosis or opportunistic infection status
* `AZT`: AZT failure or intolerance
* `CD4`: square-root transformed CD4 count
* `obstime`: CD4 measurement time

## Main Findings

The analysis suggests that CD4 count is strongly associated with mortality risk. Patients with lower CD4 levels tend to have higher risk of death. Previous AIDS diagnosis or opportunistic infection is also an important risk factor.

The joint model connects the longitudinal CD4 process with the survival process. This is useful because CD4 measurements are repeatedly observed over time and are related to the event process.


## Software

This project uses R and Quarto.

Main R packages include:

* `survival`
* `JM`
* `nlme`
* `splines`
* `ggplot2`
* `dplyr`
* `gtsummary`
* `kableExtra`
* `broom`

## Author

Blake Xu
University of Washington
Directed Reading Program, Spring 2026

## References

JM package. (2024). aids: Didanosine versus Zalcitabine in HIV Patients. R documentation. https://rdrr.io/cran/JM/man/aids.html

Mchunu, N. N., Mwambi, H. G., Rizopoulos, D., Reddy, T., & Yende-Zuma, N. (2022). Using joint models to study the association between CD4 count and the risk of death in TB/HIV data. BMC Medical Research Methodology, 22, 295. https://doi.org/10.1186/s12874-022-01775-7

Rizopoulos, D. (2012). Joint Models for Longitudinal and Time-to-Event Data: With Applications in R. CRC Press.

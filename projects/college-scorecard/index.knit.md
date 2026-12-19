---
title: "What Institutional Characteristics Predict Student Outcomes at U.S. Bachelor's Degree Granting Institutions?"
format:
  html:
    toc: true
    toc-location: right

execute:
  echo: false
  warning: false
  message: false
---




# Project Overview

## Executive Summary

Higher education plays an important role in expanding career opportunities and supporting economic mobility. However, rising college costs and persistent socioeconomic inequalities raise important questions about how institutional characteristics relate to students' educational and financial outcomes.

This project examines how institutional, financial, and demographic characteristics are associated with median earnings five years after graduation among U.S. bachelor's-degree-granting institutions.

Using data from the U.S. Department of Education's College Scorecard, I analyzed **1,585 institutions** through descriptive statistics, hypothesis testing, multiple linear regression, nonlinear regression, and postestimation predictions.

The findings highlight the importance of examining multiple institutional characteristics when evaluating postsecondary earnings.

## Key Findings

:::: {.grid}

::: {.g-col-12 .g-col-md-6 .g-col-lg-3}
::: {.card .summary-card}
::: {.card-body}

### 1,585

**Institutions Analyzed**

U.S. bachelor's-degree-granting institutions

:::
:::
:::

::: {.g-col-12 .g-col-md-6 .g-col-lg-3}
::: {.card .summary-card}
::: {.card-body}

### 55.2%

**Average Graduation Rate**

Compared with a 60% benchmark

:::
:::
:::

::: {.g-col-12 .g-col-md-6 .g-col-lg-3}
::: {.card .summary-card}
::: {.card-body}

### $63,302

**Average Institutional Median Earnings**

Five years after graduation

:::
:::
:::

::: {.g-col-12 .g-col-md-6 .g-col-lg-3}
::: {.card .summary-card}
::: {.card-body}

### 39.1%

**Variation Explained**

Full multiple regression model

:::
:::
:::

::::

# Research Questions

1. Is the average graduation rate among U.S. bachelor's-degree-granting institutions significantly different from 60%?

2. Do private institutions have higher institutional median earnings than public institutions?

3. Which institutional characteristics are associated with median earnings five years after graduation?

4. Does the relationship between median student debt and institutional median earnings exhibit a nonlinear pattern?

# Data and Methods

## Data Source

The analysis uses the U.S. Department of Education's College Scorecard dataset, which contains information about institutional characteristics, educational outcomes, affordability, student populations, and postsecondary earnings.

The analytical sample was restricted to bachelor's-degree-granting institutions.

## Data Preparation

The initial sample contained **1,946 institutions**.

After excluding observations with missing values, the final analytical sample included **1,585 institutions**, representing **361 excluded observations**.

Data preparation included selecting relevant variables, converting variables into appropriate formats, recoding institutional control, and removing incomplete observations.

## Analytical Methods

**Tools:** R, RStudio, tidyverse, ggplot2, broom, Quarto

**Methods:**

- Data cleaning
- Descriptive statistics
- Hypothesis testing
- Multiple linear regression
- Polynomial regression
- Regression diagnostics
- Model comparison
- Postestimation prediction

# Results

## Distribution of Postsecondary Earnings

The average institutional median earnings five years after graduation was **$63,302**.

The following histogram illustrates the distribution of institutional median earnings across the analytical sample.


::: {.cell layout-align="center"}
::: {.cell-output-display}
![Distribution of Institutional Median Earnings Five Years After Graduation](index_files/figure-html/fig-earnings-dist-1.png){#fig-earnings-dist fig-align='center' width=90%}
:::
:::


## Graduation Rates

A one-sample t-test examined whether the average institutional graduation rate differed from the selected 60% benchmark.

The sample mean was **55.2%**.

The test produced a t-statistic of **-9.98** and a p-value of **<0.001**.

The results indicate that the average graduation rate was significantly below the comparison benchmark.

This cross-sectional comparison does not establish whether graduation rates have changed over time.

## Public Versus Private Institutions

An independent two-sample t-test examined whether private institutions had higher institutional median earnings than public institutions.


::: {.cell layout-align="center"}
::: {.cell-output-display}
![Institutional Median Earnings by Institutional Control](index_files/figure-html/fig-earnings-type-1.png){#fig-earnings-type fig-align='center' width=90%}
:::
:::


For hypothesis testing, private nonprofit and private for-profit institutions were combined into one private category.

The one-sided t-test produced a p-value of **0.763**.

The results did not provide statistically significant evidence that private institutions had higher institutional median earnings than public institutions.

## Multiple Linear Regression

Four regression specifications were estimated:

1. Financial model
2. Institutional model
3. Demographic model
4. Full model

The full regression model explained approximately **39.1% of the variation** in institutional median earnings, with an adjusted R² of **0.387**.

### Model Comparison


::: {#tbl-model-comparison .cell tbl-cap='Comparison of Multiple Linear Regression Models'}
::: {.cell-output-display}


|Model               | R-squared| Adjusted R-squared|     AIC|     BIC| Observations|
|:-------------------|---------:|------------------:|-------:|-------:|------------:|
|Full Model          |     0.391|              0.387| 34384.6| 34449.0|         1585|
|Financial Model     |     0.267|              0.266| 34663.1| 34689.9|         1585|
|Institutional Model |     0.260|              0.258| 34682.7| 34720.3|         1585|
|Demographic Model   |     0.289|              0.287| 34616.6| 34643.5|         1585|


:::
:::


### Regression Coefficients

The following visualization displays estimated coefficients from the full regression model with 95% confidence intervals.


::: {.cell layout-align="center"}
::: {.cell-output-display}
![Full Regression Model Coefficients with 95% Confidence Intervals](index_files/figure-html/fig-regression-coef-1.png){#fig-regression-coef fig-align='center' width=100%}
:::
:::


Because predictors are measured in different units, coefficient magnitudes should not be directly compared without considering their measurement scales.

## Nonlinear Relationship Between Student Debt and Earnings

A polynomial regression model was estimated to investigate whether median student debt had a nonlinear association with institutional median earnings.

The quadratic term had a p-value of **0.00285**.

The nonlinear model achieved an adjusted R² of **0.39**, compared with **0.387** for the full linear model.

Although the quadratic term was statistically significant, the improvement in explanatory power was modest.

### Adjusted Debt-Earnings Relationship


::: {.cell layout-align="center"}
::: {.cell-output-display}
![Adjusted Relationship Between Median Student Debt and Predicted Earnings](index_files/figure-html/fig-nonlinear-debt-1.png){#fig-nonlinear-debt fig-align='center' width=90%}
:::
:::


The curve represents adjusted model predictions rather than the unadjusted relationship between debt and earnings.

## Postestimation Predictions

Postestimation predictions were generated using the full linear regression model.

Two hypothetical institutions were constructed with contrasting graduation rates, retention rates, debt, cost, Pell Grant recipient rates, enrollment sizes, and institutional control.


::: {#tbl-postestimation .cell tbl-cap='Predicted Earnings for Two Hypothetical Institutions'}
::: {.cell-output-display}


|Scenario                   |Predicted_Earnings |Standard_Error |
|:--------------------------|:------------------|:--------------|
|Lower-Performing Scenario  |$54,557            |$1,019         |
|Higher-Performing Scenario |$75,230            |$784           |


:::
:::


The difference in predicted median earnings between the two scenarios was approximately **$20,673**.

Because several institutional characteristics differ simultaneously, this difference cannot be attributed to any single predictor.



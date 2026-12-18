# Hospital Ratings, Quality and Cost Analysis

## Overview

A statistical analysis and predictive modeling project investigating the relationship between overall hospital ratings, procedure-specific quality and relative healthcare costs while accounting for facility type.

The project combines explanatory statistical modeling with predictive evaluation to assess whether hospital-wide performance indicators can reliably predict procedure-specific outcomes.

## Dataset

- 1,739 U.S. hospitals
- 21 original variables
- 6,956 procedure-level observations after reshaping
- Four medical procedures: heart attack, heart failure, pneumonia and hip/knee care

Hospital ratings are categorized as low (1–3 stars) and high (4–5 stars).

## Methodology

- Data cleaning and exploratory data analysis
- Mahalanobis distance-based anomaly detection
- Data reshaping and categorical variable encoding
- Hospital-level 70/15/15 training, validation and test split
- Unadjusted and adjusted logistic regression
- Odds ratio and confidence interval estimation
- Model comparison using AIC
- Best-subset feature selection using BIC
- ROC-AUC evaluation and Youden's J threshold selection
- Comparison against a majority-class baseline

## Key Findings

After adjusting for facility type:

| Outcome | Change in Odds for High-Rated Hospitals |
|---|---:|
| Better heart failure care | +133% |
| Better pneumonia care | +151% |
| Higher hip/knee relative costs | -50% |
| Higher pneumonia relative costs | -24% |

Heart failure and pneumonia quality associations were statistically significant (p < 0.001). The hip/knee cost association was also significant (p < 0.001), while the pneumonia cost association was marginally significant (p = 0.0471).

## Predictive Performance

| Procedure | Quality Test AUC | Relative Cost Test AUC |
|---|---:|---:|
| Heart Attack | 0.646 | 0.647 |
| Heart Failure | 0.514 | 0.693 |
| Pneumonia | 0.632 | 0.664 |
| Hip/Knee | 0.732 | 0.706 |

The predictive models identified positive observations missed by the majority-class baseline, although this came at the expense of higher overall misclassification rates.

## Technology Stack

- R
- Tidyverse
- dplyr
- ggplot2
- pROC
- bestglm
- Jupyter Notebook
- Google Colab

## Conclusion

Overall hospital ratings were associated with better-quality classifications for certain procedures but did not necessarily imply higher relative costs. Predictive performance varied across procedures, highlighting the limitations of hospital-wide indicators in predicting individual treatment outcomes.

## Limitations

- Class imbalance and limited positive observations
- Potential instability in some logistic regression models
- Observational data cannot establish causation
- Relative cost is not a direct measure of cost-effectiveness
- No adjustment for multiple statistical comparisons

## Author(s)

Rishbha Singh  
M.S. in Data Analytics for Science  
Carnegie Mellon University

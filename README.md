# Forecasting the overall employer rating on Glassdoor: IT vs DATA

A comparative analysis of Glassdoor reviews written by IT and DATA employees, based on the
Kaggle dataset [glassdoor-job-reviews-2](https://www.kaggle.com/datasets/davidgauthier/glassdoor-job-reviews-2).
Job titles are classified into IT and DATA, the two groups are cleaned and sampled to equal
size, and a separate linear model is fitted for each group to predict the overall rating
from the six sub-ratings.

The full write-up is in [`report/report.pdf`](report/report.pdf) (source:
[`report/report.md`](report/report.md)).

## Main results

| | IT | DATA |
|:--|--:|--:|
| Reviews (after sampling) | 47,952 | 47,952 |
| R² of the linear model | 0.726 | 0.687 |
| Strongest predictor | Career Opportunities (0.284) | Senior Management (0.247) |
| 2nd | Culture & Values (0.224) | Career Opportunities (0.223) |
| 3rd | Senior Management (0.164) | Culture & Values (0.209) |
| Weakest | Diversity & Inclusion (0.022) | Diversity & Inclusion (0.038) |

IT ratings depend most on career opportunities, while DATA ratings depend most on the quality
of senior management. Both models show heteroskedasticity (Breusch–Pagan), so HC3 robust
standard errors are reported alongside the OLS ones.

## Repository structure

| File | What it does |
|:--|:--|
| `job_classification.Rmd` | Step 1: classifies job titles into IT / DATA with regex dictionaries |
| `eda.Rmd` | Step 2: cleans ratings, samples equal-size groups, text and sentiment exploration, correlations, top companies, LDA, time and tenure plots |
| `models.Rmd` | Step 3: linear models, stepwise selection, robust SEs, assumption tests, influence measures |
| `report/` | Final report (Markdown source, PDF and figures) |
| `data/` | Input and intermediate data (not tracked by git) |

## How to reproduce

1. Download `all_reviews.csv` from the Kaggle dataset linked above and put it in `data/`.
2. Install the R packages:
   ```r
   install.packages(c("tidyverse", "tidytext", "textdata", "textstem", "topicmodels",
                      "corrplot", "lmtest", "nortest", "sandwich", "rmarkdown"))
   ```
3. Download the AFINN lexicon once in an interactive R session (it asks for confirmation,
   so it cannot happen while knitting): `textdata::lexicon_afinn()`.
4. Knit `job_classification.Rmd`, then `eda.Rmd`, then `models.Rmd`. Each one reads the
   previous one's output from `data/`. `models.Rmd` only needs `data/IT_clean.csv` and `data/DATA_clean.csv`.

## Reproducibility notes

- The sections *Multivariate analysis*, *Predictive character of the models* and
  *Reputation effect and employer ranking* of the report (PCA, factor analysis, canonical
  correlation, SEM with 80/20 validation, mixed models with bootstrap) were produced with
  code that is not included in this repository.
- The LDA topic models use a fixed seed (`123`); the topics in the report were obtained
  without a seed, so the exact topics may differ slightly.

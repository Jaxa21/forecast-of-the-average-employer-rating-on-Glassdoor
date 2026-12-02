---
title: "Forecasting the overall employer rating on Glassdoor: IT vs DATA"
author: "Jan Miklaszewski"
toc: true
---

# Aim and overall approach

The aim of this analysis is to identify the factors that drive employees' overall rating of
their job by comparing how important these factors are for the IT and DATA groups. The
final outcome of the project is two predictive models that forecast an employee's overall
rating of the employer.

# Initial data preparation

The full dataset with all employee reviews was loaded first. The index column was removed,
because it carried no analytical information and was an artefact of an earlier save of the
data.

Next, a helper column `job_clean` was created, containing job titles converted to:

- lower case,
- no empty values or missing data,
- punctuation removed,
- repeated spaces collapsed to single spaces.

Regular expressions are very sensitive to differences in spelling (e.g. *Senior Data
Scientist* vs *senior-data-scientist*).

# Exploring job titles

For diagnostic purposes, the most frequent variants of job titles were listed first, to learn
the most common spelling permutations and errors. Based on this exploration, the keyword
lists were extended iteratively.

# IT and DATA dictionaries

Three sets of expressions were defined:

- a dictionary of IT job titles,
- a dictionary of DATA job titles (inclusion),
- a dictionary of DATA job titles (exclusion).

For IT, both general roles (e.g. *developer*, *engineer*) and more specialised positions
(e.g. *devops engineer*, *sysadmin*) were included. Long and short forms of titles were used
to reduce the risk of missing observations.

For DATA, the logic was split into an inclusion part and an exclusion part. This was
necessary because the term *analyst* also appears in roles that are not strictly related to
technical data analysis, or that are given without specifying the position (e.g. just
*analyst*, *marketing analyst*). As a result, titles that met the exclusion criteria were
removed even if they matched the general DATA pattern.

# Building the regular expressions

The regular expressions were built so that:

- the longest phrases are matched first (e.g. *software development engineer*),
- word boundaries are used to limit false matches,
- matching is case-insensitive.

The terms were sorted to prevent a short pattern from masking a more precise one.

# Classifying job titles

For each observation, logical variables were created indicating whether the job title
matches the IT or DATA patterns. On this basis, each record was assigned one of three
categories: IT, DATA or OTHER.

Observations that met both the IT and the DATA criteria were removed, because they are
ambiguous and could distort the comparison.

# Classification quality checks

After classification, diagnostic summaries were produced, covering:

- the size of each category,
- the number of IT and DATA matches,
- the absence of records matching both,
- the list of the most frequent job titles classified as OTHER.

The OTHER category served as a quality check: it made it possible to identify job titles
that should be added to the dictionaries in later iterations.

# Exporting the final datasets

Finally, two datasets were saved: one with IT observations only and one with DATA
observations only. These datasets are the starting point for the statistical and text
analyses that follow.

# Purpose of the further analysis

Splitting the data into homogeneous IT and DATA sets was the basis for:

- cleaning the rating and text data,
- making the two datasets comparable in size,
- exploring the review texts (pros and cons),
- sentiment analysis and its relation to the numeric ratings,
- analysing the relationships between the sub-ratings,
- identifying temporal and structural differences between IT and DATA.

The whole analysis was designed to keep the two groups comparable and to avoid conclusions
driven only by differences in sample size.

# Loading the data and defining the rating variables

A set of columns representing numeric ratings was defined: the overall company rating and
six sub-ratings covering culture, diversity, career opportunities, compensation, senior
management and work–life balance. The range of valid values was set explicitly to the 1–5
scale (allowing values written as 1.0, 2.0, etc.).

Defining the valid values explicitly was necessary because the raw data contained parsing
errors and non-standard text entries.

# Rating data quality checks

Before any statistical analysis, the following were checked:

- the percentage of invalid values,
- the percentage of missing values (NA).

These checks were used to judge whether imputing missing values made sense and how much
it could affect the results. On this basis, the columns *recommendation of the firm*, *CEO
approval* and *business outlook* were dropped from the analysis.

# Cleaning the numeric ratings

Next, the sub-ratings were converted from text to numbers. A conservative approach was
used: values that could not be converted were set to NA.

Observations with values outside 1–5 in the key rating columns were then removed. Such
records were dropped because even single invalid values could seriously distort the
correlation and regression analyses.

# Equalising the dataset sizes

Because the IT set is far larger than the DATA set, the IT set was randomly sampled without
replacement down to the size of the smaller set (47,952 reviews in each group).

This decision was methodologically important:

- it prevented the IT set from dominating statistically,
- it allowed the distributions to be compared directly,
- it reduced the risk of detecting effects that are statistically significant only because
  of the large number of observations.

# Cleaning the review text

The `pros` and `cons` text columns were standardised:

- converted to lower case,
- special characters removed,
- repeated spaces collapsed.

The aim was to prepare the text for NLP without changing its meaning.

# Exploring the review texts

As part of the text exploration, the most frequent words in pros and cons were analysed
for both groups, after removing standard stop words.

# Text sentiment analysis

Sentiment was quantified with the AFINN lexicon, a predefined sentiment lexicon. The method
works in several steps.

First, the text is tokenised, i.e. split into single words (tokens). Each token is then
compared with the words in the AFINN lexicon. Only words present in the lexicon receive a
sentiment value; words not in the lexicon are left unscored.

Next, the scores are aggregated: the total sentiment of a text is the sum or mean of the
values assigned to its words. The method uses no machine learning and no information about
syntactic context; it assumes that the sentiment of a statement is an additive function of
the sentiment of its words.

AFINN assigns single words values from −5 to +5. Negative values (−1 to −5) correspond to
words with a negative tone, such as *bad* (−3), *terrible* (−4), *hate* (−3) or *worst* (−5).
Positive values (+1 to +5) are assigned to words with a positive tone, for example *good*
(+3), *great* (+4), *excellent* (+5) and *love* (+3). The value zero does not occur: neutral
words are simply not in the lexicon. The larger the absolute value assigned to a word, the
stronger its emotional charge.

The sentiment of a whole statement is obtained by summing or averaging the values of the
words it contains. This approach is transparent and computationally efficient, but it
handles irony, negation and complex contextual dependencies only to a limited extent.

For each review, a total sentiment score was computed separately for the pros and the cons.
Because the raw sentiment scores are not directly comparable with user ratings on the 1–5
scale, they were linearly rescaled to that scale. This made it possible to correlate them
with, and compare them directly to, the numeric ratings given by users.

# Correlation analysis

Pearson correlation matrices were computed for the overall rating, the sub-ratings and the
rescaled sentiment measures.

![Correlation matrix of the rating variables, IT](figures/corr_IT.png){width=65%}

![Correlation matrix of the rating variables, DATA](figures/corr_DATA.png){width=65%}

# Company analysis

The names of the largest employers were extracted from the links to company profiles. This
showed whether both datasets are dominated by the same companies.

| Company                        | Reviews |
|:-------------------------------|--------:|
| Tata Consultancy Services      |    3366 |
| Infosys                        |    1633 |
| Cognizant Technology Solutions |    1516 |
| Amazon                         |    1276 |
| Accenture                      |    1157 |
| HCLTech                        |    1085 |

: Companies with the most reviews, IT

| Company                    | Reviews |
|:---------------------------|--------:|
| Amazon                     |    1021 |
| Gamuda                     |     909 |
| Universitas Gadjah Mada    |     824 |
| HP Inc                     |     537 |
| Tata Consultancy Services  |     515 |
| IBM                        |     471 |

: Companies with the most reviews, DATA

# Topic modelling (LDA)

An LDA model was used to identify the dominant topics in the positive reviews (pros). The
analysis was run separately for IT and DATA with the same number of topics, to allow a
qualitative comparison of the results.

Before modelling:

- stop words were removed,
- words were lemmatised,
- tokens that are not words were filtered out.

The aim of LDA was not precise semantic modelling, but an exploratory identification of
thematic differences between the two groups.

# Reviews over time

Review dates were parsed and aggregated to monthly level. On this basis, the following were
analysed:

- the number of reviews over time,
- the mean rating over time.

This showed how the review activity changed over the whole survey period.

# Employment status and tenure

The following were extracted from the text column `status`:

- the employee's status (current vs former),
- approximate tenure, as text buckets.

Mean ratings were then analysed by tenure and employment status. Text buckets were used
because there is no consistent numeric tenure variable and the data contain many wording
variants (e.g. *less than x years*, *more than y years*).

# Summary of the exploratory analysis

The whole analysis was designed to be iterative and defensive. Every decision about
cleaning, filtering or transforming the data was preceded by diagnostics and an assessment
of its impact on how the results can be interpreted. As a result, the comparisons between
IT and DATA rest on structurally comparable data.

# Latent Dirichlet Allocation (LDA)

The earlier data preparation made it possible to obtain a smaller number of topics that are
internally coherent and clearly distinct from one another. This indicates that the text
data were prepared correctly and that the vocabulary was effectively limited to informative
words.

In the IT set, the dominant topics relate to organisational culture, the working
environment, work–life balance, quality of management, career opportunities and pay. In the
DATA set, more weight is placed on senior management and career paths, while culture and
work–life balance matter relatively less.

# Linear regression models

Linear regression models were estimated separately for both subsets, with the overall
employer rating (`rating`) as the dependent variable and the six workplace rating
dimensions as explanatory variables. The full models, the forward stepwise models and the
backward elimination models all lead to identical specifications. This means that all
included predictors carry significant information and there is no multicollinearity problem
that would justify removing any of them.

## IT

For the IT set, the model explains 72.6% of the variance of the dependent variable
(Multiple R-squared = 0.726, Adjusted R-squared = 0.726), a large share of the variation in
the overall rating. Career opportunities have the strongest effect, followed by culture and
values and the quality of senior management. Compensation and benefits and work–life
balance matter less but are still significant. Diversity and inclusion remains the weakest
predictor.

| Predictor                 | Coefficient |
|:--------------------------|------------:|
| Career Opportunities      |       0.284 |
| Culture & Values          |       0.224 |
| Senior Management         |       0.164 |
| Compensation & Benefits   |       0.139 |
| Work–Life Balance         |       0.102 |
| Diversity & Inclusion     |       0.022 |

: Linear regression coefficients, IT

## DATA

In the DATA set, the structure of effects is somewhat different. The most important factor
determining the overall rating is the quality of senior management, followed by career
opportunities and organisational culture. Work–life balance and compensation play a
secondary role, while diversity and inclusion again has the weakest effect.

| Predictor                 | Coefficient |
|:--------------------------|------------:|
| Senior Management         |       0.247 |
| Career Opportunities      |       0.223 |
| Culture & Values          |       0.209 |
| Work–Life Balance         |       0.110 |
| Compensation & Benefits   |       0.084 |
| Diversity & Inclusion     |       0.038 |

: Linear regression coefficients, DATA

The DATA model explains 68.7% of the variance of the overall rating (Multiple R-squared =
0.6866, Adjusted R-squared = 0.6866). Although this is slightly lower than for IT, it still
indicates very high predictive power.

# Residual diagnostics

Residuals were analysed for both models. Because of the very large sample size, formal
normality tests reject the hypothesis that the residuals are normally distributed. This is
an effect of the sample size rather than of substantial departures from normality. The
diagnostic plots show only minimal deviations with no practical importance. In linear
regression, normal residuals are not required for correct estimation of the parameters, and
in large samples, by the central limit theorem, the distribution of the estimators tends
asymptotically to normal regardless of the distribution of the error term.

# Influential observations

The influence measures (Cook's distance, DFFITS, DFBETAS and COVRATIO) did not reveal any
substantially influential observations. The largest Cook's distance is about 0.004 and the
largest absolute DFBETAS about 0.12, both far below the conventional cut-off of 1, so given
the scale and nature of the data there are no outliers of practical importance. The model
results are therefore not driven by single observations or narrow subsets of the data.

## Linear model diagnostics

To assess the assumptions of the classical linear regression model, a set of diagnostic
tests was run, covering heteroskedasticity of the error term, autocorrelation of the
residuals and correctness of the linear functional form.

### Heteroskedasticity

Heteroskedasticity was tested with the Breusch–Pagan test (classic and studentised
versions), as well as the Goldfeld–Quandt and Harrison–McCabe tests.

For both the IT and DATA models, the Breusch–Pagan tests were statistically significant
(studentised BP: $p < 2.2 \times 10^{-16}$; classic BP: p < 0.001), so the null hypothesis of
homoskedasticity is rejected. This means that the residual variance is not constant and
depends on the level of the explanatory variables.

At the same time, the Goldfeld–Quandt and Harrison–McCabe tests were not statistically
significant (p > 0.7 in both groups), suggesting no systematic increase or decrease in
variance along the ordered observations.

Taken together, the results point to heteroskedasticity that is dispersed rather than
structural. This is typical for very large samples based on subjective ratings and does not
undermine the stability of the estimated parameters, but it justifies using robust standard
errors and alternative models.

### Autocorrelation of the residuals

Autocorrelation of the error term was assessed with the Durbin–Watson and Breusch–Godfrey
tests.

In both models the Durbin–Watson statistic is very close to 2 (IT: DW = 1.99; DATA:
DW = 2.00), and the p-values do not allow rejecting the null hypothesis of no positive
autocorrelation. The Breusch–Godfrey test also found no significant autocorrelation (in
particular in the DATA model).

These results indicate that the assumption of independent errors holds in both models.

### Linearity and correct specification

The linear functional form was checked with the Rainbow test and Ramsey's RESET test.

The Rainbow tests showed no significant violation of linearity (p > 0.15), suggesting that
the relationship between the explanatory variables and the dependent variable is globally
stable and linear.

At the same time, the RESET test was highly significant in both models ($p < 2.2 \times 10^{-16}$),
indicating that non-linear transformations or interactions between variables may have been
omitted.

It should be stressed, however, that with very large samples the RESET test has high power
and detects even minimal deviations from the ideal specification, which need not be of
practical importance.

### Diagnostic conclusions

The diagnostics show that both linear models:

- show heteroskedasticity of a non-systematic nature,
- meet the assumption of no residual autocorrelation,
- keep a globally linear relationship,
- may, however, omit minor non-linearities or interactions.

Consequently, the linear models should be treated as well-fitting baseline models with high
descriptive value, and their natural extensions are mixed models and structural equation
models (SEM), which better account for heterogeneity of the observations and the complex
structure of the data.

# Methodological notes

The Harvey–Collier test was not included in the final diagnostics. This decision is not due
to data quality problems but to numerical limitations of the test itself. In the DATA model
the fitted values are concentrated in a narrow range, which leads to an almost singular
design matrix in the auxiliary regression used by the test. As a result, the test statistic
becomes numerically unstable and of no interpretive use.

Given the large sample and the consistency of the other stability and diagnostic tests,
leaving out the Harvey–Collier test does not affect the final conclusions.

# Summary of the linear models

The analysis shows that employee ratings in both the IT and the DATA group are largely
determined by organisational and managerial factors. The models have high explanatory
power, stable estimates and no observations with excessive influence. The differences
between the groups concern mainly the ranking of the individual factors, while the overall
structure of the determinants is similar in both datasets.

# Multivariate analysis

Unlike the linear models, this part of the analysis uses all cleaned reviews (IT: 310,360;
DATA: 47,952) rather than the equal-size samples.

The multivariate analysis allowed a comprehensive study of the structure of job ratings and
the relationships between their main dimensions. The correlation analysis showed strong
positive relationships between all variables, in particular between the overall rating and
the quality of management, organisational culture and career opportunities. Already at this
stage a consistent structure of ratings was visible, suggesting latent dimensions that
describe the work experience.

Hotelling's $T^2$ test (computed as a two-group MANOVA) rejects the hypothesis of equal mean
rating vectors ($p < 2.2 \times 10^{-16}$), but with more than 350,000 observations even
negligible differences are significant, so the test gives no useful information. Consequently,
the comparison of IT and DATA was based on exploratory and structural analyses.

Principal component analysis showed that the first two components together explain about
77.5% of the total variance (68.8% and 8.7%). The first component can be interpreted as a general dimension of
organisational quality, and the second as a dimension contrasting financial and career
aspects with cultural and managerial ones. The biplot revealed strong overlap between
observations from both groups, indicating that the rating profiles in IT and DATA are very
similar.

Factor analysis confirmed that two stable latent factors can be extracted. The first covers
aspects related to career and pay, while the second describes organisational culture,
quality of management, work–life balance and inclusiveness. The results were consistent
regardless of the estimation method, and the fit measures indicated good or acceptable fit.

Canonical correlation analysis showed a strong relationship between the career-and-pay
dimension and the culture-and-management dimension. The first canonical correlation of 0.76
means that companies offering good development and pay prospects also tend to have a better
organisational culture and higher-quality management. The second canonical correlation was
negligible and added no information. Within the financial and development dimension, career
opportunities play the key role, while on the cultural side the strongest factor is the
quality of senior management.

The strong overlap of observations and the almost identical ellipses for IT and DATA show
that the rating profile in both groups is very similar, and that the differences between
them are narrative rather than structural.

The final step of the analysis was a structural equation model (SEM), which confirmed that
both latent factors have a significant, positive effect on the overall job rating. The model
fits the data well, and the high share of explained variance of `rating` (78.8%) indicates
strong predictive power of the construct. The strong correlation between the latent factors
shows that a positive assessment of financial and development conditions often goes together
with a positive assessment of organisational culture.

# Predictive character of the models

The SEM models were estimated independently for the IT and DATA subsets, so they can be
treated as two separate predictive models of the overall rating (`rating`).

To confirm their predictive character, out-of-sample validation was performed. The data in
each group were split into a training set (80%) and a test set (20%). Rating predictions
were obtained from the structural part of the SEM model and compared with the observed
values in the test set.

The correlations between predicted and actual values confirm the high forecasting ability
of both models. The IT model has slightly higher predictive accuracy (r = 0.924) than the
DATA model (r = 0.903), which suggests more homogeneous mechanisms of evaluating the work
environment in IT.

## Diverging priorities: IT vs DATA

The standardised path coefficients ($\beta$) revealed a difference in the hierarchy of values
between the two occupational groups.

In the IT group, the dominant predictor of satisfaction is the "Pay & career" factor
($\beta = 0.646$), while the effect of the "Culture" factor is clearly smaller ($\beta = 0.264$). This
model explains as much as 79.5% of the variance of the overall rating ($R^2 = 0.795$). This
points to a more transactional relationship between IT employees and their company, where
hard employment conditions and promotion prospects play the key role.

In the DATA group, this pattern is reversed. The "Culture" factor has the dominant effect
($\beta = 0.529$), exceeding the "Pay & career" factor ($\beta = 0.375$). This suggests that data
specialists are more sensitive to the quality of the work environment, the competence of
management and the atmosphere in the team.

# Reputation effect and employer ranking

In the final stage of the analysis, ratings were no longer treated as independent
observations; hierarchical modelling was used instead. Linear mixed models (LMM) with a
random effect for the company were applied, defined as:

$$
\text{Rating}_{ij} = \beta_0 + \sum_k \beta_k X_{kij} + u_j + \epsilon_{ij}
$$

where $u_j \sim N(0, \sigma_u^2)$ is the company-specific random effect of company $j$,
interpreted in this study as the employer's pure reputation after adjusting for the effect
of the sub-ratings ($X_k$).

## Rationale

Mixed models remove the bias that comes from simply averaging ratings (where a small number
of extreme reviews can distort the result) and account for the fact that the overall rating
reflects not only specific conditions (pay, benefits) but also unobserved characteristics of
the employer brand.

## Adjusted ranking (top 10)

Company-level rating predictions were obtained from the mixed models with a random employer
effect and then averaged per company. The top-10 ranking lists the employers with the
highest predicted employee satisfaction after accounting for both the sub-ratings and the
reputation effect; only companies with at least 20 reviews were included. Note that one
employer can hire people in several of the job titles covered by the studied subsets, so the
same company may appear in the rankings of both groups.

| Company (IT)                   | Predicted rating | Observed rating |
|:-------------------------------|-----------------:|----------------:|
| Continental Software Solutions |             5.00 |            5.00 |
| DataWENS Technologies          |             4.91 |            4.97 |
| 9series                        |             4.91 |            4.92 |
| Lithan                         |             4.86 |            4.90 |
| Data Service Group             |             4.71 |            4.79 |
| Etsy                           |             4.67 |            4.67 |
| Experience com                 |             4.67 |            4.71 |
| BigStep                        |             4.64 |            4.69 |
| Southwest Airlines             |             4.62 |            4.70 |
| Syndrome Technologies          |             4.59 |            4.77 |

: Top-rated employers in IT (mixed model)

| Company (DATA)                        | Predicted rating | Observed rating |
|:--------------------------------------|-----------------:|----------------:|
| Bank of Canada                        |             4.73 |            4.80 |
| Indian Institute of Technology Bombay |             4.60 |            4.65 |
| Google                                |             4.60 |            4.58 |
| University of Texas at San Antonio    |             4.60 |            4.67 |
| Rice University                       |             4.58 |            4.61 |
| Brigham Young University BYU          |             4.58 |            4.60 |
| Mississippi State University          |             4.58 |            4.64 |
| Clemson University                    |             4.58 |            4.61 |
| LinkedIn                              |             4.57 |            4.63 |
| University of Massachusetts           |             4.56 |            4.61 |

: Top-rated employers in DATA (mixed model)

## Uncertainty estimation (bootstrap)

To check whether the differences in the ranking are significant, a parametric bootstrap
(500 replications) was used. The resulting 95% confidence intervals for the predicted mean
company ratings make it possible to distinguish market leaders from companies whose high
position may be due to sampling variance.

The analysis of the differences (Rating~pred~ − Rating~obs~) shows that the mixed model
effectively reduces the impact of outlying observations, rewarding companies with a stable
rating profile across all dimensions.

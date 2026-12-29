# What Predicts Health Insurance Gaps Across Connecticut Towns?

An analysis in R of why some Connecticut towns have more residents without
health insurance than others, using U.S. Census data for all 169 towns.

**[Read the full report (PDF)](TownProjectCT.pdf)** | **[See the code](TownProjectCT.Rmd)**

![Map of the percent of residents without health insurance in each Connecticut town](map.png)

## Key findings

| Town characteristic (10 points higher) | Associated difference in uninsured rate |
|---|---|
| Percent foreign-born | about 49% higher |
| Percent of households that rent | about 20% higher |
| Percent of adults with a bachelor's degree | about 11% lower |

Differences are relative (for example, 3.0% to about 4.5% is 49% higher) and
hold the other predictors constant.

- These patterns hold with robust standard errors, without the ten most
  influential towns, and when towns are weighted by population.
- The model explains about 43% of the variation in the log uninsured rate,
  and about 37% in towns it was not fit on (10-fold cross-validation).
- These are associations between towns. They don't show cause and effect, and
  they don't describe individual residents.

## Methods

- **Data:** American Community Survey 2019–2023 5-year estimates, downloaded
  with `tidycensus`
- **Model:** multiple linear regression on the log of percent uninsured, with
  seven predictors
- **Checks:** residual plots, variance inflation factors, robust standard
  errors, and Cook's distance
- **Model comparison:** backward stepwise (AIC and BIC) and LASSO, compared
  with 10-fold cross-validation
- **Sensitivity check:** regression weighted by town population

## Run it yourself

1. Install the packages:
   `install.packages(c("tidycensus", "tidyverse", "sf", "car", "glmnet", "rmarkdown"))`
2. Get a free [Census API key](https://api.census.gov/data/key_signup.html)
   and save it with `tidycensus::census_api_key("YOUR_KEY", install = TRUE)`.
3. Restart R, open `TownProjectCT.Rmd`, and click **Knit**.

The report reads the saved Census data in `ct_pred.rds` and `ct_outcome.rds`.
Delete those two files to download a fresh copy.

## Author

Nicholas Wright

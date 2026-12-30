# Rossmann-sales-forecasting

# Retail Sales Forecasting (Rossmann)

## Question
Can a machine learning model forecast daily store sales better than
simple historical averages?

## Data
Kaggle "Rossmann Store Sales": 1,115 stores, January 2013 to July 2015.
The data is not included here. Download it from Kaggle.

## Method
- Removed closed days and open days with zero sales
- Split by date; the last six weeks are the test set
- Excluded same-day customer counts, which are unknown in advance
- Trained scikit-learn HistGradientBoostingRegressor on log sales

## Results (RMSPE, lower is better)
| Method                       | Validation | Test  |
|------------------------------|------------|-------|
| Store + weekday average      | not run    | 0.236 |
| Store + weekday + promo avg. | 0.153      | 0.147 |
| Gradient boosting            | 0.133      | 0.141 |

## Findings
- Most of the gain over the simplest baseline came from promotion information
- The model beat the promo baseline by about 13% (validation) and 4% (test)
- An extra promo-average feature did not help, so it was dropped
- Sunday, holiday and type b averages come from small groups of stores

## Limitations
- One validation and one test period, both six weeks long
- The test period covers summer only
- The test set was scored before the extra feature was tried on validation
- Daily average charts hide larger errors at individual stores

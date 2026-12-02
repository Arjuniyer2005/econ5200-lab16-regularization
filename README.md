# econ5200-lab16-regularization
# ECON 5200 Lab 16: Regularization

## Objective
I investigated how using LASSO to select control variables can affect causal estimates and confidence intervals.

## Methodology
- Simulated data with a true treatment effect of 1.0 and 100 possible controls.
- Evaluated LASSO followed by OLS across 200 simulated samples.
- Implemented double selection, using separate LASSO models to select controls related to the outcome and treatment.
- Compared LASSO coefficients with post-LASSO OLS estimates.
- Implemented five-fold cross-validation to select the LASSO penalty.

## Key Findings
- The analyst's method achieved only 82.5% confidence interval coverage instead of the expected 95%.
- Double selection improved coverage to 88.5%.
- OLS using the five true controls achieved 95% coverage.
- LASSO shrank smaller coefficients toward zero, making them less suitable for direct interpretation.
- Five-fold cross-validation selected a penalty of approximately 0.0501, with an MSE of 1.0173.

## Conclusion
LASSO is useful for selecting variables, but using its selected controls or coefficients without considering selection uncertainty can lead to misleading conclusions. Double selection improves inference, although it does not guarantee correct confidence interval coverage in every sample.

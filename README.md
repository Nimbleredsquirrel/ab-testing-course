# ab-testing-course

Course notebooks on A/B testing, from statistical foundations to advanced methods.

## Notebooks

| File | Topic |
|------|-------|
| `week1_ab_testing_intro.ipynb` | Intro to A/B testing: hypothesis testing, t-test, Mann-Whitney, bootstrap CIs, sample size |
| `week2_hw_variance_reduction.ipynb` | Variance reduction: stratification by UTM source, CUPAC with OS and country covariates (Skyeng dataset) |
| `week3_sequential_testing_analysis.ipynb` | Sequential testing analysis: SPRT, mSPRT, Always Valid Inference, Evan Miller's method |
| `week3_hw_sequential_testing.ipynb` | Homework: SPRT and mSPRT by city, treatment vs control comparison |
| `week4_hw_bayesian_ab_test.ipynb` | Bayesian A/B test: Monte Carlo estimation, A/B ratio CI, probability-based stopping criterion |
| `week5_hw_contextual_bandits.ipynb` | Contextual bandits: NeuralBandits, LinearBandits, LinUCB, AdaptiveGreedy |

## Requirements

```
numpy
pandas
scipy
statsmodels
matplotlib
plotly
cvxpy
space_bandits
contextualbandits
tqdm
```

## Notes

- Week 1 is a lecture/workshop notebook with exercises (marked `# TO DO`).
- Weeks 2-5 are homework notebooks.
- Week 3 has two notebooks: a seminar analysis and a separate homework.
- The Bayesian notebook (week 4) uses campaign click data; the bandit notebook (week 5) uses a synthetic toy dataset from space_bandits.

# Hierarchical Bayesian Modelling of Radon Levels (PyMC)

Hierarchical Bayesian analysis of household radon measurements in Minnesota, built in PyMC. The project walks through the full pooling spectrum (complete pooling, no pooling, partial pooling), examines how sensitive the results are to prior choices, and compares models with LOO and WAIC.

Group project for **Bayesian Inference & Decision Theory**, USIU-Africa (2026).

## Why hierarchical models?

Radon is measured in homes across many counties, and some counties have only a handful of measurements. That leaves two naive options, and both are poor:

- **Complete pooling** treats every county as identical. This ignores real differences between places.
- **No pooling** estimates each county on its own. Counties with only 2–3 homes then produce noisy, extreme estimates.

**Partial pooling** (a hierarchical model) sits between the two. Each county gets its own estimate, but that estimate is pulled toward the statewide average, and the pull is stronger when the county has less data. This pull is called *shrinkage*: small counties "borrow strength" from the rest of the state.

## What the project covers

1. **Data exploration.** Log radon levels, floor of measurement (basement vs. first floor), and number of observations per county.
2. **Prior specification.** Choice and justification of priors, with prior predictive checks.
3. **Model-building sequence across the pooling spectrum:**
   - Complete pooling
   - No pooling (a separate intercept for each county)
   - Partial pooling (varying intercepts)
   - Extensions with a floor-level predictor
4. **Inference.** MCMC with the NUTS sampler, plus convergence diagnostics (R-hat, effective sample size, trace plots).
5. **Shrinkage visualisation.** County estimates under no pooling vs. partial pooling, plotted against sample size.
6. **Prior sensitivity analysis.** How the posteriors change under alternative priors.
7. **Model comparison.** LOO-CV and WAIC.

## Repository structure

```
├── README.md
├── <notebook name>.ipynb      # main analysis
├── data/                      # radon dataset
├── figures/                   # exported plots
└── slides/                    # presentation deck
```

## How to run

```bash
pip install pymc arviz numpy pandas matplotlib
jupyter notebook
```

Then open the main notebook and run all cells. Sampling takes a few minutes, depending on your machine.

## Team and contributions

Team of four. Work was divided mainly so that each member could lead part of the presentation, and the boundaries were not strict: methods, modelling choices and interpretations were developed together, and all final decisions were made after group discussion.

Main areas of focus:

- **Kemo Dibassy**: research question, data preparation, exploratory data analysis and model specification.
- **Hana Hailemariam Gashaw**: prior specification and the model-building sequence, starting from the complete- and no-pooling baselines.
- **Snit Teshome**: the partial-pooling models and the final model with county-level soil uranium.
- **Betelhem Kebede**: convergence diagnostics, shrinkage, posterior predictive checks, prior sensitivity analysis, model comparison (PSIS-LOO/WAIC) and conclusions.

## Reference

The radon dataset and model progression follow the classic example in Gelman, A. & Hill, J. (2007), *Data Analysis Using Regression and Multilevel/Hierarchical Models*, Cambridge University Press.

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

Team of four:

- **Hana Hailemariam Gashaw**: led prior specification and the model-building sequence across the pooling spectrum; presented these sections.
- **<Teammate 2>**: <contribution>
- **<Teammate 3>**: <contribution>
- **<Teammate 4>**: <contribution>

All modelling decisions were discussed and agreed within the group.

## Reference

The radon dataset and model progression follow the classic example in Gelman, A. & Hill, J. (2007), *Data Analysis Using Regression and Multilevel/Hierarchical Models*, Cambridge University Press.

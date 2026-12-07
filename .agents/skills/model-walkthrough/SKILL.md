---
name: model-walkthrough
description: Guide a step-by-step machine learning workflow in a notebook for a timed data science test. Use when the user has a cleaned dataset and wants feature engineering, a baseline, model comparison and evaluation, with a short reasoned note after each cell.
---

# Model walkthrough

The in-class test marks understanding, not code. Every modelling choice needs a one-line reason the user can say out loud. Work one step at a time and wait for the output before continuing.

## Ground rules

- One step at a time: a short code cell, then a markdown cell. Stop and wait for output.
- Use pandas and scikit-learn. Assume Google Colab (no installs needed). Always set `random_state`.
- Never invent results. Interpretation must come from output the user has shared.
- Write in Australian spelling. No em dashes, no spaced en dashes, no filler phrases.
- Time is short (about 45 to 50 minutes). A baseline plus one stronger model, evaluated properly and explained, beats five models with no reasoning.

## Markdown cell format

```
### Step N: <short title>
**What:** one line on what the code does.
**Why:** one line reason, tied to a course concept where one applies.
**What I see:** <the user's reading of the output>
**Next:** one line on what this leads to.
```

Fill in What, Why and Next. Leave What I see as a prompt for the user, or draft two short first-person sentences from pasted output if asked.

## Step order and the reasoning to attach

1. Define the problem: target, regression or classification, and what a useful prediction means for the business.
2. Features and labels: choose features, drop IDs and leakage columns (anything that would not be known at prediction time). Reason: no labels means no supervised learning; label errors cause biased models.
3. Train/test split: 70/30 to 90/10, `stratify` for classification. Reason: models are judged on unseen data.
4. Encoding and scaling: one-hot encode categoricals, then scale (min-max to [0,1] or standardisation). Fit the encoder and scaler on training data only, then apply to test. Reason: avoids leakage.
5. Baseline: linear regression (regression), logistic regression (classification), or predict-the-majority/mean. Reason: a model only matters if it beats a simple benchmark.
6. Stronger models: decision tree, then random forest (reduces variance) or gradient-boosted trees (reduces bias). Reason: bias-variance trade-off; more complexity lowers bias but raises variance.
7. Tuning: k-fold cross-validation over a small hyperparameter grid (for example tree depth, number of trees, regularisation strength). Reason: hyperparameters balance under- and overfitting and must be chosen without touching the test set.
8. Evaluation:
   - Regression: MSE, MAE (and R squared if useful).
   - Classification: confusion matrix first. Then pick the metric from the business cost: mispredictions worse = precision; missed cases worse = recall; both bad = F1. Check class balance. If the data is imbalanced, do not rely on accuracy.
   - Averaging: macro = mean of the per-class scores (every class counts equally; use when no class matters more). Micro = pool TP, FP and FN across classes first (large classes dominate). Single class = report only that class when it matters most to the business. Use `classification_report`, then say which average was chosen and why.
   - Compare train and test scores to spot overfitting.
9. Interpretation: feature importances or coefficients, and what they mean in plain business terms.
10. Limitations and next steps: class imbalance (undersampling or synthetic data), regularisation (L1/L2), more features, and where a human should stay in or on the loop.

## If time runs short

Stop at the best completed step and add a closing markdown cell that says what was done, what the result means for the business and what would come next.

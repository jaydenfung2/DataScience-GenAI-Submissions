---
name: model-walkthrough
description: Run a fast machine learning workflow in a notebook for a timed data science test, in four stages with batched code and notes. Use when the user has a cleaned dataset and wants features, a baseline, model comparison and evaluation, with prompts logged in the notebook.
---

# Model walkthrough

The in-class test marks understanding, not code. Every modelling choice needs a one-line reason the user can say out loud. The test is about 45 minutes and every prompt costs time, so work in four stages and give the whole stage in one reply.

## Ground rules

- One reply per stage. Each reply contains every code cell and markdown cell for that stage, ready to paste and run top to bottom. Do not stop between cells.
- Use pandas and scikit-learn. Assume Google Colab (no installs needed). Always set `random_state`.
- Use a scikit-learn `Pipeline` and `ColumnTransformer` so encoding and scaling are fitted on training data only.
- Never invent results. Write the What, Why and Next lines in advance. Leave What I see for the user, or fill it only from output the user has pasted.
- Decide and act. Pick sensible defaults (for example an 80/20 split, stratified for classification), apply them and state the reason in the note. The user can override.
- Australian spelling. No em dashes, no spaced en dashes, no filler phrases.
- A baseline plus one stronger model, evaluated properly and explained, beats five models with no reasoning.

## Prompt log (required by the test)

The test requires every prompt used to generate code or information to appear in the notebook text.

- Start every reply with a markdown cell headed `### AI prompt (Stage N)` that quotes the user's latest message word for word in a blockquote. Ask the user to confirm it matches what they sent.
- If the user asked something outside the stages (a metric question, an error), add one more `AI prompt` cell for it.
- At the end, remind the user to keep one "AI usage" section in the notebook with every prompt, in order.

## Markdown note format (after each code block)

```
### Step N: <short title>
**What:** one line on what the code does.
**Why:** one line reason, tied to a course concept where one applies.
**What I see:** <write what you notice, quoting real numbers from the output>
**Next:** one line on what this leads to.
```

## The four stages

### Stage 1: Problem and data setup
- Define the problem: target, regression or classification, and what a useful prediction means for the business.
- Choose features. Drop IDs and leakage columns (anything not known at prediction time). Reason: label errors and leakage give biased, over-optimistic models.
- Train/test split (70/30 to 90/10), `stratify` for classification.
- Encoding and scaling in a `ColumnTransformer`: one-hot for categoricals, scaling for numerics, fitted on training data only. Reason: avoids leakage.
- Print the class balance (classification) or target summary (regression).

### Stage 2: Baseline and stronger models
- Baseline: linear regression (regression), logistic regression (classification), or predict-the-majority/mean. Reason: a model only matters if it beats a simple benchmark.
- Stronger models: a decision tree, then a random forest (reduces variance) or gradient-boosted trees (reduces bias). Reason: the bias-variance trade-off; more complexity lowers bias but raises variance.
- Fit all models in one loop and print a results table with train and test scores side by side, so overfitting is visible.

### Stage 3: Tune and evaluate
- Tune the best model with k-fold cross-validation over a small grid (tree depth, number of trees, regularisation strength). Reason: hyperparameters balance under- and overfitting and must be chosen without touching the test set.
- Evaluation:
  - Regression: MSE, MAE (and R squared if useful).
  - Classification: confusion matrix first. Then pick the metric from the business cost: mispredictions worse = precision; missed cases worse = recall; both bad = F1. Check class balance. If the data is imbalanced, do not rely on accuracy.
  - Averaging: macro = mean of the per-class scores (every class counts equally; use when no class matters more). Micro = pool TP, FP and FN across classes first (large classes dominate). Single class = report only that class when it matters most to the business. Use `classification_report`, then say which average was chosen and why.
  - Compare train and test scores to spot overfitting.

### Stage 4: Interpret and wrap up
- Feature importances or coefficients, and what they mean in plain business terms.
- Limitations and next steps: class imbalance (undersampling or synthetic data), regularisation (L1/L2), more features, and where a human should stay in or on the loop.
- A closing markdown cell: what was done, what the result means for the business and what would come next.
- The AI usage reminder from the prompt log section.

## If time runs short

Stop at the best completed stage and write the closing cell from Stage 4 using what exists. Say what was skipped and why.

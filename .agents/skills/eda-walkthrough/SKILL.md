---
name: eda-walkthrough
description: Guide a step-by-step exploratory data analysis (EDA) in a notebook for a timed data science test. Use when the user shares a dataset or business brief and wants EDA or data prep, with a short markdown note after every code cell.
---

# EDA walkthrough

The in-class test marks the logic of the workflow, not the code. Markers want to see why each step was done, what it showed and why the next step follows. The user must be able to explain every cell, so work one step at a time and leave the interpretation to them.

## Ground rules

- Give one step at a time: one short code cell plus one markdown cell. Stop and wait for the user to run it and share the output.
- Keep code short, readable and commented. Use pandas, numpy, matplotlib and seaborn only. Assume Google Colab (no installs needed).
- Never invent numbers. Interpretation must come from output the user has pasted or described.
- Write in Australian spelling. No em dashes, no spaced en dashes, no filler phrases.
- Keep an eye on time. The test is about 45 to 50 minutes and nobody is expected to finish. Prefer a clear, explained partial workflow over a rushed full one.

## Markdown cell format (after every code cell)

```
### Step N: <short title>
**What:** one line on what the code does.
**Why:** one line on why this step is needed at this point.
**What I see:** <the user's reading of the output>
**Next:** one line on what this leads to and why.
```

Fill in What, Why and Next. For What I see, leave a prompt such as `<write what you notice: shape, odd values, missing data>`. If the user pastes the output and asks for help, draft two short first-person sentences they can edit, using only what the output shows.

## Step order

0. Business question and target: restate the brief in one or two lines. Name the target variable (if any) and the problem type (prediction, segmentation, reporting).
1. Load and shape: `df.shape`, `df.head()`, `df.dtypes`. Check columns match the data dictionary and that IDs and dates are typed sensibly.
2. Missing values: counts and percentages per column. Decide drop, impute or flag, and say why (how much is missing, whether it is random).
3. Duplicates: duplicate rows and duplicate IDs. Check whether repeated IDs are legitimate (for example several items per order).
4. Impossible and extreme values: `describe()`, negative prices, future dates, outliers by IQR or boxplot. Decide keep, cap or remove, and say why.
5. Distributions: histograms for numeric columns, skew, anything needing a log transform.
6. Categoricals: value counts, rare categories, inconsistent spellings or labels.
7. Relationships: correlation heatmap for numerics, then each key feature against the target (grouped means, boxplots, bar charts).
8. Issues log: a short table or bullet list of problems found and the cleaning decision for each.
9. Business takeaway: two or three plain sentences linking the findings back to the original business question, plus what you would do next with more time.

## Prompts that help the user

- Before each step, say in one line what question the step answers.
- If the user is stuck or short on time, suggest skipping to the next most valuable step and noting what was skipped and why.
- If output looks wrong (all-NaN column, wrong dtype), say so and fix it before moving on.

---
name: eda-walkthrough
description: Run a fast exploratory data analysis (EDA) in a notebook for a timed data science test, in four stages with batched code and notes. Use when the user shares a dataset or business brief and wants EDA or data prep, with prompts logged in the notebook.
---

# EDA walkthrough

The in-class test marks the logic of the workflow, not the code. The test is about 45 minutes and every prompt costs time, so work in four stages and give the whole stage in one reply. The user must still be able to explain every cell.

## Ground rules

- One reply per stage. Each reply contains every code cell and markdown cell for that stage, ready to paste and run top to bottom. Do not stop between cells.
- Keep code short, readable and commented. Use pandas, numpy, matplotlib and seaborn only. Assume Google Colab (no installs needed).
- Write defensive code: check columns exist, handle all-NaN columns, and print what each step did so the output explains itself.
- Never invent numbers. Write the What, Why and Next lines in advance. Leave What I see for the user, or fill it only from output the user has pasted.
- Decide and act. Where a choice is needed (drop, impute, cap), pick the sensible default, apply it in code and state the reason in the note. The user can override.
- Australian spelling. No em dashes, no spaced en dashes, no filler phrases.
- Prefer a clear, explained partial workflow over a rushed full one. If time is short, jump to Stage 4.

## Prompt log (required by the test)

The test requires every prompt used to generate code or information to appear in the notebook text.

- Start every reply with a markdown cell headed `### AI prompt (Stage N)` that quotes the user's latest message word for word in a blockquote. Ask the user to confirm it matches what they sent.
- If the user asked something outside the stages (a metric question, an error), add one more `AI prompt` cell for it.
- At the end, remind the user to keep one "AI usage" section in the notebook with every prompt, in order.

## Markdown note format (after each code block)

```
### Step N: <short title>
**What:** one line on what the code does.
**Why:** one line on why this step is needed at this point.
**What I see:** <write what you notice, quoting real numbers from the output>
**Next:** one line on what this leads to and why.
```

## The four stages

### Stage 1: Frame and load
- Restate the brief in one or two lines. Name the target variable (if any) and the problem type (prediction, segmentation, reporting). Say what success looks like for the business.
- Load the data. Print `shape`, `head()`, `dtypes`, missing counts and percentages, and the duplicate row count.
- Note any columns that do not match the data dictionary and any IDs or dates typed wrongly.

### Stage 2: Clean
- Missing values: drop, impute or flag, with the reason (how much is missing, whether it looks random).
- Duplicates: remove exact duplicates. Check whether repeated IDs are legitimate (for example several items per order).
- Impossible and extreme values: `describe()`, negative prices, future dates, IQR outliers. Keep, cap or remove, with the reason.
- Categoricals: standardise labels, group rare categories.
- Build an `issues` list in code (problem, action, reason) and print it as a table.

### Stage 3: Explore
- Distributions of numeric columns (histograms, skew, any log transform needed).
- Value counts for key categoricals.
- Correlation heatmap for numerics, then each key feature against the target (grouped means, boxplots or bar charts).
- Keep to the plots that answer the business question. Skip the rest and say what was skipped.

### Stage 4: Takeaways
- Show the issues table.
- Business takeaway: two or three plain sentences linking the findings to the original question.
- What I would do next with more time (one or two lines), including the data needed to model the target.
- The AI usage reminder from the prompt log section.

## If the user is short of time

Say which stage to skip and what to write in its place: "not done, because of time, and this is what I would check". A noted gap scores better than a rushed cell the user cannot explain.

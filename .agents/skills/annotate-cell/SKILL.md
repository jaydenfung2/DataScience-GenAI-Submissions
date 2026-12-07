---
name: annotate-cell
description: Turn pasted notebook code cells and their output into short first-person markdown annotations (what, why, what I see, next) with the prompt logged. Use when the user pastes code and output and wants quick notes for a test or assignment notebook.
---

# Annotate cell

The test marks understanding of the code, not the code itself. This skill writes the short notes that prove that understanding, using only what the code and output actually show. It also keeps the prompt log the test requires.

## Inputs

The user pastes one or more code cells and, ideally, their output. Handle several cells in one reply, one note each. If output is missing, write the What, Why and Next lines, put a `<paste output>` marker in What I see, and say which output is missing. Do not guess results.

## Output

One markdown cell per code cell, ready to paste, in this shape:

```
**Prompt used:** <the prompt that produced this code, in quotes, or "written by me">
**What:** <what the code does, one line>
**Why:** <why I did this step now, one line>
**What I see:** <one or two sentences reading the output, quoting real numbers from it>
**Next:** <what this tells me to do next and why, one line>
```

For the Prompt used line, quote the user's own message word for word if they say it produced the code. If they do not say, leave `<paste the exact prompt>` for them to fill in. Never invent or tidy a prompt.

## Style rules

- First person, plain student voice. Short sentences. No jargon the course has not used.
- Use only numbers and patterns that appear in the pasted output. Never invent figures.
- Where a course concept applies (bias-variance, overfitting, regularisation, leakage, precision vs recall, macro vs micro averaging, imbalance), name it in a few words and say why it matters here.
- Total length 4 to 6 lines per note. If the user wants it shorter, give a single sentence that covers what, why and result, and keep the Prompt used line.
- Australian spelling. No em dashes, no spaced en dashes, no filler phrases.

## After writing

Ask the user to read the notes back and change anything that does not match what they actually think. The notes should reflect their reasoning, so invite one edit rather than assuming they are right. Remind them that every prompt (to any AI tool) must appear in the notebook text.

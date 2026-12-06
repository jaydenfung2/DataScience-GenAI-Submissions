---
name: annotate-cell
description: Turn a pasted notebook code cell and its output into a short first-person markdown annotation (what, why, what I see, next). Use when the user pastes code and output and wants a quick note for a test or assignment notebook.
---

# Annotate cell

The test marks understanding of the code, not the code itself. This skill writes the short note that proves that understanding, using only what the code and output actually show.

## Inputs

The user pastes a code cell and, ideally, its output. If the output is missing, ask for it before writing the "What I see" line. Do not guess results.

## Output

One markdown cell, ready to paste, in this shape:

```
**What:** <what the code does, one line>
**Why:** <why I did this step now, one line>
**What I see:** <one or two sentences reading the output, quoting real numbers from it>
**Next:** <what this tells me to do next and why, one line>
```

## Style rules

- First person, plain student voice. Short sentences. No jargon the course has not used.
- Use only numbers and patterns that appear in the pasted output. Never invent figures.
- Where a course concept applies (bias-variance, overfitting, regularisation, leakage, precision vs recall, imbalance), name it in a few words and say why it matters here.
- Total length 3 to 5 lines. If the user wants it shorter, give a single sentence that covers what, why and result.
- Australian spelling. No em dashes, no spaced en dashes, no filler phrases.

## After writing

Ask the user to read it back and change anything that does not match what they actually think. The note should reflect their reasoning, so invite one edit rather than assuming it is right.

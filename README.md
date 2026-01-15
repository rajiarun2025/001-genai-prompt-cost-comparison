# 001-genai-prompt-cost-comparison

This repository contains a small Jupyter notebook experiment that demonstrates how **prompt wording alone** can significantly impact token usage and cost when calling a GenAI API.

---

## What this does

The notebook compares three prompt styles for the same question:

- **Detailed**
- **Direct**
- **Constrained**

For each prompt style, it measures:
- Prompt tokens
- Completion tokens
- Total tokens
- Estimated API cost

---

## Model and pricing used

- **Model**: `gpt-4o-mini`
- **Pricing basis** (as per OpenAI documentation):
  - Input: $0.15 per 1M tokens
  - Output: $0.60 per 1M tokens

> Pricing may change over time. Values are used for relative comparison.

---

## How to run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt

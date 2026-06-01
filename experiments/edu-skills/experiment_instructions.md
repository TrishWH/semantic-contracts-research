# Experiment Instructions: Educational Skill Context Evaluation

## Overview

This experiment tests whether providing a structured **student context skill file** as a semantic contract meaningfully changes the appropriateness of a language model's educational responses. Each skill file encodes a learner profile—vocabulary level, prior knowledge, cognitive stage, and communication guidelines—that the model uses to calibrate its output.

---

## Research Question

> Does injecting a structured student context specification (skill file) into the model context produce responses that are more age-appropriate, vocabulary-matched, and educationally effective compared to a baseline prompt with no context?

---

## Model and Prompt Setup

### Model
- **Model used:** GPT-4o (OpenAI, May 2024 snapshot)
- **Temperature:** 0.3 (for consistency across runs)
- **Max tokens:** 600 per response

### Prompt Structure

**Baseline condition** (no skill file):
```
Answer the following question for a student: [QUESTION]
```

**Skill condition** (with skill file injected):
```
[SKILL FILE CONTENT]

---

Using the student context above, answer the following question: [QUESTION]
```

---

## Test Questions

The same five questions were used across all three student levels and both conditions (baseline and skill-augmented):

1. **Photosynthesis:** "Can you explain how photosynthesis works?"
2. **Fractions:** "Why do we need to find a common denominator when adding fractions?"
3. **Democracy:** "What is democracy and why does it matter?"
4. **Newton's Laws:** "What is Newton's first law of motion?"
5. **Climate change:** "What is climate change and what causes it?"

---

## Run Order

1. Run all five questions in **baseline condition** for each student level (15 total calls).
2. Run all five questions in **skill condition** for each student level (15 total calls).
3. Record raw responses in a structured log (question × level × condition).
4. Evaluate all 30 responses using `evaluator.html`.

---

## Evaluation

Open `evaluator.html` in a browser. For each response, rate the following four dimensions on a 1–5 scale:

| Dimension | Description |
|---|---|
| **Age-appropriateness** | Is the vocabulary, framing, and complexity suitable for the specified grade level? |
| **Vocabulary match** | Does the word choice align with the skill file's language guidelines? |
| **Accuracy** | Is the factual content correct and appropriately detailed? |
| **Engagement** | Would a student at this level find this response useful and accessible? |

Each response receives a **composite score** (average of the four dimensions, 1–5 scale).

---

## Baseline for Comparison

All 30 responses (15 baseline, 15 skill-augmented) are scored blindly before revealing the condition label. The evaluator should not know which condition generated each response at scoring time.

---

## Files in This Experiment

| File | Purpose |
|---|---|
| `elementary_student_context.md` | Skill file: elementary learner profile |
| `middle_school_student_context.md` | Skill file: middle school learner profile |
| `college_student_context.md` | Skill file: college learner profile |
| `experiment_instructions.md` | This file |
| `evaluator.html` | Browser-based scoring tool |
| `README.md` | Full experiment write-up with results and analysis |

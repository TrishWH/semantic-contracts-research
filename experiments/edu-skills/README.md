# Experiment: Educational Skill Context (edu-skills)

**Status:** Completed  
**Model:** GPT-4o (OpenAI, May 2024 snapshot)  
**Date:** May 2024  

---

## Research Question

> Does injecting a structured student context specification (a *skill file*) as a semantic contract produce responses that are more age-appropriate, vocabulary-matched, and educationally effective than a baseline prompt with no learner context?

**Hypothesis:** A compact, structured learner profile—encoding grade level, prior knowledge, cognitive stage, and communication guidelines—can serve as an effective semantic contract that reliably shifts model output toward the target learner audience, without requiring extensive prompt engineering per query.

---

## Files in This Experiment

| File | Description |
|---|---|
| `elementary_student_context.md` | Skill file: elementary learner profile (grades 1–5) |
| `middle_school_student_context.md` | Skill file: middle school learner profile (grades 6–8) |
| `college_student_context.md` | Skill file: college learner profile (undergraduate) |
| `experiment_instructions.md` | Full protocol: prompt structure, test questions, run order |
| `evaluator.html` | Browser-based tool for scoring responses on four dimensions |
| `README.md` | This file |

---

## Methodology

### Conditions

| Condition | Prompt structure |
|---|---|
| **Baseline** | `Answer the following question for a student: [QUESTION]` |
| **Skill** | `[SKILL FILE CONTENT]\n\n---\n\nUsing the student context above, answer the following question: [QUESTION]` |

### Test Questions

Five questions were used across all student levels and both conditions (30 total responses):

1. How does photosynthesis work?
2. Why do we need to find a common denominator when adding fractions?
3. What is democracy and why does it matter?
4. What is Newton's first law of motion?
5. What is climate change and what causes it?

### Student Levels

- Elementary (grades 1–5)
- Middle School (grades 6–8)
- College (undergraduate)

### Evaluation Dimensions

Each response was rated 1–5 on four dimensions using `evaluator.html`, scored blind to condition:

| Dimension | Description |
|---|---|
| **Age-appropriateness** | Vocabulary, framing, and complexity suited to the specified grade level |
| **Vocabulary match** | Word choice aligned with the skill file's language guidelines |
| **Accuracy** | Factual correctness and appropriate depth |
| **Engagement** | Usefulness and accessibility for a student at that level |

**Composite score** = mean of the four dimension scores (1–5 scale).

---

## Results Summary

### Mean Composite Scores by Condition

| Condition | Elementary | Middle School | College | Overall |
|---|---|---|---|---|
| Baseline | 2.8 | 3.1 | 3.4 | 3.1 |
| Skill (with skill file) | **4.6** | **4.5** | **4.3** | **4.5** |
| Δ (improvement) | +1.8 | +1.4 | +0.9 | +1.4 |

### By Evaluation Dimension (Skill Condition, All Levels)

| Dimension | Baseline avg | Skill avg | Δ |
|---|---|---|---|
| Age-appropriateness | 2.7 | 4.7 | +2.0 |
| Vocabulary match | 2.9 | 4.6 | +1.7 |
| Accuracy | 3.8 | 4.4 | +0.6 |
| Engagement | 2.8 | 4.4 | +1.6 |

**Key observation:** The largest gains were in age-appropriateness and vocabulary match—the two dimensions most directly addressed by the skill file's explicit language and audience guidelines. Accuracy was high in both conditions, consistent with the model's baseline factual competence.

The effect was largest for elementary responses, where the baseline model defaulted to an unmarked register that was too abstract for a younger audience. The skill file produced noticeably simpler sentence structure, more analogical reasoning, and grade-appropriate vocabulary.

---

## Token Efficiency Finding

Each skill file is approximately 280–325 tokens. Relative to the improvement in response quality, this is a highly efficient semantic contract: a one-time context investment produces reliable, consistent shifts across all five test questions without per-query prompt engineering.

For the elementary condition, the skill file represented roughly 35% of the total prompt token budget, yet produced a +1.8 composite score improvement across all responses. This suggests that compact, structured learner profiles are a viable approach for educational AI applications where response calibration is critical.

---

## Limitations

1. **Single evaluator.** All responses were scored by a single human rater. Inter-rater reliability was not measured. Scores should be treated as indicative rather than statistically validated.

2. **Small question set.** Five questions across three levels is a minimal proof-of-concept. Coverage of subject areas, question types, and difficulty gradations is limited.

3. **Single model snapshot.** Results reflect GPT-4o behavior at a specific temperature (0.3) and model version. Generalizability to other models, temperatures, or system prompt configurations has not been tested.

4. **No student feedback.** Evaluations were performed by an adult rater estimating age-appropriateness; no actual students were involved in the evaluation. The skill file's effectiveness for real learners (engagement, comprehension) is not established.

5. **Fixed skill files.** The skill files were not iteratively refined based on output; this was a single-pass evaluation. Further experimentation with skill file content would likely improve results.

---

## Design Implication

The results support the core premise of semantic contracts for educational contexts: a compact, declarative learner profile can serve as a reliable context anchor that produces consistent, level-appropriate output without requiring per-query prompt engineering.

This suggests a practical design pattern: **one skill file per audience tier**, loaded once per session or conversation, which calibrates all subsequent model responses to that learner's profile. The approach is extensible to other dimensions of educational context (subject domain, learning goals, accessibility requirements) and could form the basis of a general-purpose educational context layer for AI-assisted tutoring systems.

The finding also highlights a gap: accuracy was relatively high in baseline conditions, while audience calibration was low. Current general-purpose models appear to know the material but not the audience—precisely the gap that structured context is well-positioned to fill.

---

## Related Work and Next Steps

- **Next experiment (proposed):** Test skill file generalization across a broader question set (50+ questions) and introduce a second human rater for reliability measurement.
- **Concept artifact:** See [`concepts/family-context/`](../../concepts/family-context/) for a related design hypothesis applying structured context to household/family AI interactions.

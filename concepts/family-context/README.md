# Concept: Family Context via Household Ontology

**Status: Design Concept / Design Hypothesis — NOT a validated experiment**  
**Artifact:** [`household_ontology.yaml`](./household_ontology.yaml)  
**Related experiment:** [`experiments/edu-skills/`](../../experiments/edu-skills/)

---

## What This Is

`household_ontology.yaml` is a structured design artifact that explores how a **household-level semantic contract** could encode family context for use by an AI assistant. It defines:

- A set of household members with roles, ages, communication preferences, and topics of interest
- Shared household context: dietary restrictions, daily routines, shared goals
- Per-member accessibility needs and content constraints
- Home system integrations and relevant metadata

The ontology is intended to demonstrate one answer to the question: *What would it look like for an AI to know a family as a structured entity, rather than as implicit conversational context that must be re-established at every session?*

---

## Why This Is Interesting: Semantic Contracts for Household Context

Most AI assistants operate session-to-session with no persistent model of the household. A parent asking about dinner, a child asking about homework help, and a grandparent asking about a health question each trigger independent interactions—with no shared context, no awareness of relationships, and no consistent calibration to the asker's profile.

A household ontology as a semantic contract would enable:

1. **Automatic audience calibration** — The model knows that "Sam" is a 9-year-old with a tree nut allergy before any query is received.
2. **Shared context reuse** — Routines, dietary restrictions, and household goals persist across sessions without repetition.
3. **Multi-member disambiguation** — When a query arrives without an explicit user identifier, the model can infer the most likely member from context (time of day, topic, device).
4. **Consistent constraint enforcement** — Content filters, accessibility needs, and restrictions are applied structurally rather than relying on per-query instruction.

This connects directly to the broader **semantic contracts** research framing: rather than managing context through verbose, ad-hoc natural language preambles, a structured contract offloads the context specification problem to a declarative schema that is authored once and applied consistently.

---

## ⚠️ This Is Not a Validated Experiment

This artifact is a **design hypothesis**. The ontology schema, member profiles, and metadata are illustrative. No model evaluation has been conducted using this file.

Specifically:
- No baseline vs. context comparison has been run
- No human evaluation of responses has been conducted
- No user study or simulated evaluation has been performed
- The schema has not been tested for completeness, edge cases, or ambiguity
- The approach has not been compared against alternative context methods (e.g., retrieval-augmented context, session memory, dynamic profiling)

Claims about what this approach *would* achieve are speculative and should be treated as hypotheses, not findings.

---

## What Would Be Required to Make This a Real Experiment

To move from design concept to validated experiment, the following would be needed:

### Experimental Design
- **Conditions:** Baseline (no ontology) vs. skill-file condition (ontology injected) vs. partial-context condition (e.g., only member profile, no shared context)
- **Test queries:** A representative set covering the key use cases (meal planning with dietary restrictions, homework help calibrated to grade level, health queries for older adults, etc.)
- **Multi-member coverage:** Queries must be tested across all member types to evaluate whether per-member calibration generalizes

### Evaluation Protocol
- **Blind human evaluation** of responses on dimensions such as: audience appropriateness, constraint adherence (e.g., allergy safety), accuracy, helpfulness
- **Minimum two independent raters** with inter-rater reliability measurement
- **Failure case analysis:** Specifically test whether the model correctly refuses or flags content that violates a member's restrictions

### Success Metrics
- Composite appropriateness score (analogous to the edu-skills evaluator)
- Constraint adherence rate (e.g., what fraction of responses correctly apply dietary restrictions?)
- Response efficiency: does persistent context reduce total token usage per session?
- Disambiguation accuracy: can the model correctly identify the relevant member from partial context?

### Scope of Validation Required
- The schema itself needs validation: is it expressive enough to cover realistic household variation? Where does it break down?
- The ontology should be tested with at least 2–3 distinct household configurations (e.g., single-parent household, multigenerational household without children, household with a member with significant accessibility needs)

---

## Risks, Ethical Considerations, and Privacy

This research direction involves encoding detailed personal and family information into a persistent AI context. The following considerations apply and would need to be addressed before any real-world deployment:

### Privacy
- Household ontologies encode sensitive personal data: ages, health conditions, allergies, accessibility needs, and behavioral patterns
- Storage and transmission of this data must comply with applicable privacy regulations (e.g., GDPR, COPPA for child profiles)
- Children's data requires heightened protection; any implementation must include parental consent mechanisms and appropriate data minimization

### Security
- A compromised household ontology could expose family structure, routines, and vulnerabilities (e.g., daily schedule patterns, medical conditions)
- The schema must not become an attack surface; access control and encryption at rest and in transit are necessary for any deployed version

### Consent and Agency
- Family members—particularly children and older adults—may not fully understand or consent to how their profiles are being used
- The system should support per-member transparency: each member should be able to understand what context the model has about them

### Bias and Representation
- The illustrative ontology reflects one specific household configuration; care must be taken to ensure the schema and any default values do not embed assumptions about "normal" family structures
- Non-nuclear families, blended families, households with complex care relationships, and neurodiverse members all require thoughtful schema design

### Model Behavior Risks
- Encoding explicit constraints (content filters, age-appropriate responses) creates a safety dependency on model compliance, which is not guaranteed
- A model that fails to apply a constraint (e.g., includes tree nut content in a meal suggestion for Sam) could cause real harm; this must be treated as a safety failure, not just a quality failure

---

## Relationship to the Broader Research

This concept is motivated by the same core question as the [edu-skills experiment](../../experiments/edu-skills/): *Can a compact, structured context specification reliably shift model behavior in ways that are appropriate to a specific person or audience?*

The edu-skills experiment provided early evidence that structured learner profiles are effective for educational calibration. The household ontology extends this hypothesis to a more complex, multi-person, persistent-context scenario—one that is practically important but significantly harder to validate rigorously.

If the household ontology concept is eventually validated, it would suggest that semantic contracts are viable at the household scale: a family could maintain a persistent, structured representation of their shared context that any AI assistant could use to provide appropriately calibrated, constraint-aware responses—without requiring users to re-explain themselves at every interaction.

---

## Status and Next Steps

- [ ] Design schema review: validate ontology coverage and identify gaps
- [ ] Implement baseline vs. ontology evaluation protocol
- [ ] Develop test query set covering all member types and constraint scenarios
- [ ] Recruit raters for blind evaluation
- [ ] Privacy and ethical review before any user-facing prototype

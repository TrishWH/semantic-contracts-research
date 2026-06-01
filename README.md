# Semantic Contracts Research

This repository collects research artifacts exploring **semantic contracts** as a design pattern for AI-assisted applications.

A *semantic contract* is a compact, structured specification of context—audience, constraints, goals, relationships—that is provided to a language model once and applied consistently across interactions. The premise is that explicit, declarative context encoding is more reliable, efficient, and auditable than ad-hoc natural language context management in each prompt.

---

## Repository Structure

```
semantic-contracts-research/
├── experiments/           # Things that were actually run and evaluated
│   └── edu-skills/        # Educational skill context experiment (completed)
└── concepts/              # Design hypotheses and speculative artifacts
    └── family-context/    # Household ontology concept (not yet a validated experiment)
```

### `experiments/` — Validated Work

The `experiments/` folder contains research that has been **actually run**: prompts were executed against a model, responses were collected, and outputs were evaluated according to a defined protocol. Experiments include research questions, methodology, results, and honest limitations.

| Experiment | Status | Description |
|---|---|---|
| [`edu-skills/`](experiments/edu-skills/) | ✅ Completed | Do structured student context skill files improve the age-appropriateness and vocabulary match of model responses? |

### `concepts/` — Design Hypotheses

The `concepts/` folder contains **design artifacts and speculative framing documents**: things that have been designed and described, but not yet validated through a controlled experiment. These are honest concept demonstrations—the framing explicitly notes what is claimed, what is hypothesized, and what would be required to turn the concept into a real experiment.

| Concept | Status | Description |
|---|---|---|
| [`family-context/`](concepts/family-context/) | 💡 Concept only | A household ontology as a semantic contract for multi-member family AI assistance |

---

## Research Direction

The central research question driving this work is:

> *Can a compact, structured context specification—provided once—reliably shift a language model's behavior in ways appropriate to a specific person, audience, or situation, without requiring per-query prompt engineering?*

If the answer is yes, structured context specifications (semantic contracts) offer a practical path toward AI systems that are:

- **Consistently calibrated** to their audience or domain
- **Constraint-aware** without relying on ad-hoc safety instructions
- **Token-efficient** relative to verbose natural language context management
- **Auditable and maintainable** as first-class artifacts rather than embedded prompt fragments

Early evidence from the [`edu-skills`](experiments/edu-skills/) experiment is encouraging: a skill file of ~300 tokens produced a mean +1.4 composite score improvement in response appropriateness across three student levels. The largest gains were in age-appropriateness and vocabulary match—exactly the dimensions the skill file explicitly addressed.

---

## Status and Roadmap

This is an active, early-stage research project. The current scope is small and intentionally honest about what has and has not been validated.

**Completed:**
- Educational skill context experiment (`experiments/edu-skills/`)

**In design / concept stage:**
- Household context via structured ontology (`concepts/family-context/`)

**Possible next steps:**
- Expand edu-skills evaluation (larger question set, multiple raters, inter-rater reliability)
- Formalize the household ontology into a real experiment with baseline vs. context conditions
- Explore semantic contracts for other domains: professional context, accessibility profiles, domain expertise levels

---

## Contributing and Use

This repository is a public research notebook. Artifacts are shared as-is, with the goal of being useful to others exploring structured context design for AI applications.

If you are building on this work, please distinguish clearly between the validated experiments and the concept artifacts—the distinction matters for intellectual honesty.

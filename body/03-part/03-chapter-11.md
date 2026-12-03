# Chapter 11 — Static Assurance and Review

**Plan authority.** `outline.md` §4.3, “Chapter 11 — Static Assurance and Review.” **Word target:** 9,000.

**Guiding question.** What can tools and reviewers catch before the code runs?

**Provisional claim.** Types, linters, analyzers, and review are complementary approximations. Each catches a different class of defect and creates a different kind of false confidence.

**Coverage and framing.** Static typing with `mypy` and `pyright`; linting with `ruff`; code review; dependency analysis; mutation testing; formal tools in practice; a review checklist that earns its place.

**Exclusions and companion boundary.** Undecidability and type soundness are the companion’s Chs. 4 and 7. This chapter chooses tools and a review process within those limits.

**Companion anchor.** *The Shape of Computation*, Ch. 3, “Machines, Grammars, and Languages,” Ch. 4, “Computability and Undecidability,” and Ch. 7, “Types and Type Systems.”

**Languages and environment.** Python `mypy`, `pyright`, and `ruff`; a small mutation-testing example.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Approximations; (2) Type checking in Python; (3) Linting and review; (4) Dependency and security analysis; (5) Mutation and formal tools; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A production bug that a type checker could have caught. Ask why it did not and whether the annotation or the configuration was at fault.

### Feature box

**The code.** A `mypy` error and the runtime failure it would have prevented. The box shows the exact configuration that catches it.

### Worked example

**Stage 2 plan.** A Python package with `mypy` and `ruff` configured. The example shows a type error caught before runtime and a review comment that automation cannot make.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Add types.
2. Configure the checker.
3. Fix one error.
4. Run the linter.
5. Review the diff.

### Visuals and tables

**Stage 2 plan.** No visual. No table.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 10 tested behavior; this chapter catches defects without running the system.

### Next-unit hand-off

**Stage 2 plan.** Chapter 12 asks how to diagnose the defects that still escape.

## 1. Approximations

**Stage 2 plan.** Static analysis, types, and linting are approximations. Soundness, completeness, false positives, and false negatives are the vocabulary.

## 2. Type checking in Python

**Stage 2 plan.** `mypy` and `pyright`, gradual typing, stubs, and `Any` as an escape hatch. The checker’s configuration is part of the guarantee.

## 3. Linting and review

**Stage 2 plan.** `ruff` rules, review focus, and automation versus judgment. A review checklist should name the defects it targets.

## 4. Dependency and security analysis

**Stage 2 plan.** Software composition analysis, SBOMs, and vulnerability scanning. A clean scan is not a security proof.

## 5. Mutation and formal tools

**Stage 2 plan.** Mutation testing, lightweight formal methods, and when the cost is justified.

## 6. The debate

**Stage 2 plan.** Should review be automated? Positions: tools versus humans. Lesson: each catches a different class of defect, and neither replaces the other.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Should review be automated?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Tools versus humans.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Each catches a different class of defect, and neither replaces the other.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Tools versus humans.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Add types to a module.
2. Configure `ruff`.
3. Review a diff.
4. Run a mutation test.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- The `mypy` and `ruff` documentation.
- OWASP.
- A code-review study.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 12 asks how to diagnose the defects that still escape.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch11-` prefix, is completed in Stage 3.

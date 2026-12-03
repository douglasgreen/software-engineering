# Chapter 9 — Code That Lasts

**Plan authority.** `outline.md` §4.3, “Chapter 9 — Code That Lasts.” **Word target:** 9,000.

**Guiding question.** What makes code easy to change rather than merely correct?

**Provisional claim.** Readability, naming, small units, explicit invariants, and disciplined error handling are engineering investments that reduce future change cost. Correctness without changeability is a temporary victory.

**Coverage and framing.** Naming; complexity; error handling; invariants; Pythonic idioms; style automation; refactoring; a messy function rewritten in small, tested steps.

**Exclusions and companion boundary.** Program semantics and type theory are the companion’s Chs. 5 and 7. This chapter improves code; it does not define meaning.

**Companion anchor.** *The Shape of Computation*, Ch. 5, “The Semantics of Programs,” and Ch. 11, “Algorithm Design Paradigms.”

**Languages and environment.** Python with `ruff`, `black`, and `mypy`; a small Rust or Go example for explicit error handling.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Readability as economics; (2) Small units and invariants; (3) Error handling; (4) Pythonic idioms and tooling; (5) Refactoring safely; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A function with five responsibilities and no tests. Ask which change is safe and what evidence would make it safer.

### Feature box

**The code.** A messy function refactored in tested steps. The box shows the test added before the first change.

### Worked example

**Stage 2 plan.** A messy function refactored in small steps with characterization tests. The example shows the first test added before the first change.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Name the responsibilities.
2. Add a characterization test.
3. Extract one unit.
4. Rename for the reader.
5. Rerun the suite.

### Visuals and tables

**Stage 2 plan.** `ch09-figure-01` (Figure 7): how code structure changes the cost of a future modification. No table.

The registered figure is `ch09-figure-01` (Figure 7), “The cost of a future change.” Its registered caption is “Figure 7. How code structure changes the cost of a future modification.” Its registered alt text is “Two change paths, one through a large tangled function and one through small modules, with cost labels.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Part 2 designed the boundaries; this chapter writes code that respects them.

### Next-unit hand-off

**Stage 2 plan.** Chapter 10 asks how to test what the code does.

## 1. Readability as economics

**Stage 2 plan.** Naming, structure, and comments reduce the reader’s cost. The reader is the next engineer, not the compiler.

## 2. Small units and invariants

**Stage 2 plan.** Functions, classes, assertions, and explicit state. Small units make failure and change local.

## 3. Error handling

**Stage 2 plan.** Exceptions, result types, and boundaries. Fail fast at programming errors; recover only where the policy is known.

## 4. Pythonic idioms and tooling

**Stage 2 plan.** `ruff`, `black`, type hints, and consistency. Idioms are a shared vocabulary, not a personality.

## 5. Refactoring safely

**Stage 2 plan.** Characterization tests, small steps, and code smells. The chapter refactors a messy function without changing behavior.

## 6. The debate

**Stage 2 plan.** Is code style subjective? Positions: aesthetics versus economics. Lesson: style is a coordination tool, and coordination has a cost.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is code style subjective?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Aesthetics versus economics.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Style is a coordination tool, and coordination has a cost.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Aesthetics versus economics.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Refactor a function.
2. Add tests.
3. Review a style decision.
4. Debug an error-handling bug.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Martin.
- Fowler.
- Kernighan and Plauger.
- The Python style guide.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 10 asks how to test what the code does.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch09-` prefix, is completed in Stage 3.

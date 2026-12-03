# Chapter 5 — Modular Design

**Plan authority.** `outline.md` §4.2, “Chapter 5 — Modular Design.” **Word target:** 9,000.

**Guiding question.** What makes a module a good boundary?

**Provisional claim.** Good modularity hides decisions behind stable interfaces and minimizes the cost of change. Cohesion, coupling, and dependency direction are the measurable consequences.

**Coverage and framing.** Information hiding; interfaces; cohesion and coupling; dependency inversion; package design; Python packages and import boundaries; a refactoring from a tangled module to a clean one.

**Exclusions and companion boundary.** Type theory and semantics are the companion’s Chs. 5 and 7. This chapter designs boundaries; it does not define type soundness.

**Companion anchor.** *The Shape of Computation*, Ch. 7, “Types and Type Systems.”

**Languages and environment.** Python packages and protocols; a TypeScript interface for contrast.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Boundaries and change; (2) Cohesion and coupling; (3) Dependency direction; (4) Packages and modules in Python; (5) Refactoring to boundaries; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A small change that requires edits in six files. Ask where the boundary failed and what a better interface would have hidden.

### Feature box

**The code.** A refactor from a god module to two modules with a protocol. The box shows the test that stays green during the change.

### Worked example

**Stage 2 plan.** A tangled module split into two packages behind a protocol. The example keeps the tests green and shows the dependency arrow that changed.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Map dependencies.
2. Identify the seam.
3. Define the interface.
4. Move one responsibility.
5. Rerun the tests.

### Visuals and tables

**Stage 2 plan.** `ch05-figure-01` (Figure 3): a tangled dependency graph beside a refactored boundary. Table 1: coupling and cohesion symptoms.

The registered figure is `ch05-figure-01` (Figure 3), “A tangled graph and a refactored boundary.” Its registered caption is “Figure 3. A tangled dependency graph and a refactored module boundary.” Its registered alt text is “Two dependency graphs, one tangled and one with dependencies pointing toward a stable core.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Part 2 begins after the engineering frame; this chapter sets the smallest design boundary.

### Next-unit hand-off

**Stage 2 plan.** Chapter 6 asks how those boundaries compose into an architecture.

## 1. Boundaries and change

**Stage 2 plan.** The cost of change is the real design objective. Information hiding and stable interfaces make change local.

## 2. Cohesion and coupling

**Stage 2 plan.** Types of cohesion and coupling; symptoms and measures. The chapter treats metrics as clues, not targets.

## 3. Dependency direction

**Stage 2 plan.** Acyclic dependencies, dependency inversion, and stable abstractions. Arrows reveal what a change will break.

## 4. Packages and modules in Python

**Stage 2 plan.** Packages, imports, `__all__`, protocols, and layering. Python’s flexibility makes discipline more important.

## 5. Refactoring to boundaries

**Stage 2 plan.** A tangled module split into two, with tests and a migration path. The refactor is planned in small, reversible steps.

## 6. The debate

**Stage 2 plan.** Is DRY always right? Positions: reuse versus duplication. Lesson: coupling is the cost of reuse, and duplication can be cheaper.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is DRY always right?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Reuse versus duplication.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Coupling is the cost of reuse, and duplication can be cheaper.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Reuse versus duplication.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Measure coupling.
2. Refactor a module.
3. Design an interface.
4. Test a boundary.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Parnas.
- Martin.
- Fowler.
- Evans.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 6 asks how those boundaries compose into an architecture.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch05-` prefix, is completed in Stage 3.

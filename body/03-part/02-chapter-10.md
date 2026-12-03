# Chapter 10 — Testing Strategy

**Plan authority.** `outline.md` §4.3, “Chapter 10 — Testing Strategy.” **Word target:** 9,000.

**Guiding question.** How much testing is enough, and at which level?

**Provisional claim.** Tests are evidence, not proof. A portfolio of unit, integration, contract, property-based, and end-to-end tests balances feedback speed against confidence, and every level has a characteristic blind spot.

**Coverage and framing.** The test pyramid and its critiques; unit and integration tests; contract tests; property-based testing; fuzzing; test doubles; coverage limits; flaky tests; a `pytest` and Hypothesis example.

**Exclusions and companion boundary.** Verification and proof are the companion’s Ch. 8. This chapter chooses a testing portfolio; it does not compare formal assurance methods.

**Companion anchor.** *The Shape of Computation*, Ch. 6, “Logic and Specification,” and Ch. 8, “Verification and Proof.”

**Languages and environment.** Python `pytest`, `coverage`, and Hypothesis; a small property-based test.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Evidence, not proof; (2) Test levels; (3) Test design; (4) Coverage and mutation; (5) Flaky tests and maintenance; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A suite with 90 percent coverage that misses a production bug. Ask what the coverage measured and what the missing test would have asserted.

### Feature box

**The code.** A property-based test with Hypothesis that finds a counterexample. The box shows the shrinking step and the minimal failing input.

### Worked example

**Stage 2 plan.** A test portfolio for one endpoint: unit, contract, and end-to-end tests. The example shows the failure each level catches and the cost it adds.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. List the risks.
2. Choose the levels.
3. Write one test per level.
4. Add a property.
5. Remove a redundant test.

### Visuals and tables

**Stage 2 plan.** `ch10-figure-01` (Figure 8): a test portfolio balancing feedback speed and confidence. No table.

The registered figure is `ch10-figure-01` (Figure 8), “A test portfolio.” Its registered caption is “Figure 8. A test portfolio balancing feedback speed and confidence.” Its registered alt text is “A layered diagram of unit, integration, contract, and end-to-end tests with speed and confidence axes.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 9 made the code changeable; this chapter supplies evidence that it works.

### Next-unit hand-off

**Stage 2 plan.** Chapter 11 asks what tools and reviewers can catch before the tests run.

## 1. Evidence, not proof

**Stage 2 plan.** What a test can establish; the oracle problem; the difference between a passing suite and correctness.

## 2. Test levels

**Stage 2 plan.** Unit, integration, contract, and end-to-end tests. Each level catches a different failure at a different cost.

## 3. Test design

**Stage 2 plan.** Equivalence classes, boundaries, property-based tests, fixtures, and doubles. A test is a designed experiment.

## 4. Coverage and mutation

**Stage 2 plan.** Line and branch coverage, mutation testing, and the gaps both leave. Coverage measures execution, not confidence.

## 5. Flaky tests and maintenance

**Stage 2 plan.** Determinism, time, concurrency, and quarantine. A flaky test destroys trust in the suite.

## 6. The debate

**Stage 2 plan.** Is the test pyramid obsolete? Positions: pyramid, trophy, and honeycomb. Lesson: optimize for feedback speed and the risk being covered.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is the test pyramid obsolete?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Pyramid, trophy, and honeycomb.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Optimize for feedback speed and the risk being covered.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Pyramid, trophy, and honeycomb.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Write tests at each level.
2. Design properties.
3. Run mutation testing.
4. Repair a flaky test.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Beck.
- Meszaros.
- Osherove.
- The Hypothesis documentation.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 11 asks what tools and reviewers can catch before the tests run.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch10-` prefix, is completed in Stage 3.

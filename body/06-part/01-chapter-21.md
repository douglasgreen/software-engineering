# Chapter 21 — Maintenance and Legacy Systems

**Plan authority.** `outline.md` §4.6, “Chapter 21 — Maintenance and Legacy Systems.” **Word target:** 9,000.

**Guiding question.** How do we change software that we did not write and cannot stop running?

**Provisional claim.** Maintenance is the dominant cost of software. Refactoring, characterization tests, the strangler-fig pattern, and deprecation make change possible without a rewrite.

**Coverage and framing.** Technical debt; refactoring; legacy code; characterization tests; strangler fig; deprecation; migration; a legacy Python module modernized incrementally.

**Exclusions and companion boundary.** Semantics and verification theory are the companion’s Chs. 5 and 8. This chapter changes a system safely; it does not prove a semantic equivalence.

**Companion anchor.** *The Shape of Computation*, Ch. 5, “The Semantics of Programs,” and Ch. 8, “Verification and Proof.”

**Languages and environment.** Python with `pytest` characterization tests; a shell or SQL migration.

**Roadmap.** The chapter proceeds through six numbered sections: (1) The maintenance economy; (2) Understanding legacy code; (3) Refactoring and the strangler fig; (4) Deprecation and migration; (5) Technical debt; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A legacy module with no tests and a critical bug. Ask where to start and what evidence would make the first change safe.

### Feature box

**The code.** Characterization tests around a legacy function, then a refactor. The box shows the behavior that was preserved.

### Worked example

**Stage 2 plan.** A legacy module wrapped in characterization tests and migrated behind a strangler fig. The example shows the behavior preserved at each step.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Capture behavior.
2. Find seams.
3. Route one path.
4. Migrate data.
5. Remove the old path.

### Visuals and tables

**Stage 2 plan.** `ch21-figure-01` (Figure 13): a strangler-fig migration from a legacy system to a new service. No table.

The registered figure is `ch21-figure-01` (Figure 13), “A strangler-fig migration.” Its registered caption is “Figure 13. A strangler-fig migration from a legacy system to a new service.” Its registered alt text is “A legacy system beside a new service, with traffic gradually routed to the new path.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Part 5 operated the system; this chapter changes it without stopping it.

### Next-unit hand-off

**Stage 2 plan.** Chapter 22 asks how to preserve the knowledge the system depends on.

## 1. The maintenance economy

**Stage 2 plan.** Most cost arrives after launch. Corrective, adaptive, perfective, and preventive maintenance are different jobs.

## 2. Understanding legacy code

**Stage 2 plan.** Characterization tests, seams, and dependency breaking. The first task is to make behavior visible.

## 3. Refactoring and the strangler fig

**Stage 2 plan.** Incremental replacement, routing, and dual writes. A rewrite is a risk, not a reset.

## 4. Deprecation and migration

**Stage 2 plan.** Versions, communication, removal, and data migration. Deprecation is a product decision with a schedule.

## 5. Technical debt

**Stage 2 plan.** Visibility, interest, repayment, and the point at which debt becomes a blocker. The metaphor is useful only when it changes a decision.

## 6. The debate

**Stage 2 plan.** Rewrite or refactor? Positions: clean slate versus preserved behavior. Lesson: preserve behavior and reduce risk in slices.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Rewrite or refactor?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Clean slate versus preserved behavior.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Preserve behavior and reduce risk in slices.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Clean slate versus preserved behavior.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Add characterization tests.
2. Identify seams.
3. Plan a strangler fig.
4. Measure debt.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Feathers.
- Fowler.
- Tornhill.
- A site-reliability text.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 22 asks how to preserve the knowledge the system depends on.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch21-` prefix, is completed in Stage 3.

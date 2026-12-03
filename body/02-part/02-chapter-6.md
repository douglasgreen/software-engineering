# Chapter 6 — Architecture and Quality Attributes

**Plan authority.** `outline.md` §4.2, “Chapter 6 — Architecture and Quality Attributes.” **Word target:** 9,000.

**Guiding question.** How do we choose an architecture when every choice trades one quality for another?

**Provisional claim.** Architecture is the set of decisions that are expensive to change. Quality-attribute scenarios, explicit boundaries, and fitness functions make the tradeoffs visible before they become incidents.

**Coverage and framing.** Architectural styles; boundaries; quality attributes; tradeoff analysis; architecture decision records; fitness functions; C4 diagrams; a small service architecture.

**Exclusions and companion boundary.** Verification theory is the companion’s Ch. 8; concurrency semantics is its Ch. 17. This chapter chooses a structure and records the decision.

**Companion anchor.** *The Shape of Computation*, Ch. 8, “Verification and Proof,” and Ch. 17, “Concurrency and Its Semantics.”

**Languages and environment.** Python service example; a diagram in C4 notation; no cloud-specific product endorsement.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Architecture as expensive decisions; (2) Quality-attribute scenarios; (3) Styles and tradeoffs; (4) Documenting decisions; (5) Evaluating architecture; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A service split that doubles end-to-end latency. Ask which quality attribute was ignored and which boundary caused the extra hop.

### Feature box

**The tradeoff.** An ADR for a modular monolith. The box records the context, the decision, and the consequences that would trigger a revisit.

### Worked example

**Stage 2 plan.** An ADR for a modular monolith with one quality-attribute scenario. The example records the context, decision, consequences, and the trigger for revisiting.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. List the quality attributes.
2. Write one scenario.
3. Compare two styles.
4. Record the decision.
5. Define a fitness function.

### Visuals and tables

**Stage 2 plan.** `ch06-figure-01` (Figure 4): a C4-style view of a small service and its external boundaries. Table 1: a quality-attribute scenario template.

The registered figure is `ch06-figure-01` (Figure 4), “A C4-style boundary view.” Its registered caption is “Figure 4. A C4-style view of a small service and its external boundaries.” Its registered alt text is “A context diagram with a service in the center and users, a database, and an external API at the edges.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 5 set module boundaries; this chapter composes them into a system.

### Next-unit hand-off

**Stage 2 plan.** Chapter 7 asks how the system stores and changes its state.

## 1. Architecture as expensive decisions

**Stage 2 plan.** Boundaries, quality attributes, and constraints. The chapter defines architecture by the cost of change, not by the diagram.

## 2. Quality-attribute scenarios

**Stage 2 plan.** Stimulus, response, and measure. Availability, latency, security, and modifiability become testable when written as scenarios.

## 3. Styles and tradeoffs

**Stage 2 plan.** Layered, hexagonal, microservices, and the modular monolith. Each style buys one quality at the cost of another.

## 4. Documenting decisions

**Stage 2 plan.** Architecture decision records, C4 views, and fitness functions. A decision record preserves the context that a diagram loses.

## 5. Evaluating architecture

**Stage 2 plan.** Scenarios, prototypes, risk, and review. Evaluation is a search for the decision that will hurt most later.

## 6. The debate

**Stage 2 plan.** Monolith or microservices? Positions: deployment independence versus operational simplicity. Lesson: boundaries and team topology matter more than the label.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Monolith or microservices?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Deployment independence versus operational simplicity.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Boundaries and team topology matter more than the label.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Deployment independence versus operational simplicity.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Write quality scenarios.
2. Draft an ADR.
3. Evaluate a design.
4. Test a fitness function.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Bass, Clements, and Kazman.
- Richards and Ford.
- Newman.
- Evans.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 7 asks how the system stores and changes its state.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch06-` prefix, is completed in Stage 3.

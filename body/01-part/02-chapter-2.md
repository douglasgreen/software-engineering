# Chapter 2 — Requirements and Discovery

**Plan authority.** `outline.md` §4.1, “Chapter 2 — Requirements and Discovery.” **Word target:** 9,000.

**Guiding question.** How do we learn what to build before building it?

**Provisional claim.** Requirements are discovered and negotiated, not collected. Explicit acceptance criteria, a record of assumptions, and a willingness to revise reduce the cost of being wrong.

**Coverage and framing.** Elicitation; interviews and observation; jobs to be done; user stories; acceptance criteria; prioritization; ambiguity and conflict; a requirements brief.

**Exclusions and companion boundary.** Formal specification and logic are the companion’s Ch. 6. This chapter discovers intent; the companion formalizes a contract.

**Companion anchor.** *The Shape of Computation*, Ch. 6, “Logic and Specification.”

**Languages and environment.** Python/FastAPI example; Gherkin-style acceptance criteria.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Discovery, not collection; (2) Framing the need; (3) Acceptance criteria; (4) Prioritization and conflict; (5) Recording uncertainty; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A feature request that names a solution rather than a need. Ask what problem the requester is trying to solve and what evidence would settle it.

### Feature box

**The code.** Acceptance criteria turned into a `pytest` test. The box shows the ambiguity that survives until an example is written.

### Worked example

**Stage 2 plan.** A feature request that names a solution is turned into a user story, three acceptance criteria, and an automated test. The example shows the ambiguity that remains until the criteria are written.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Interview for the need.
2. Write the outcome.
3. Add acceptance criteria.
4. Resolve one conflict.
5. Record the open assumption.

### Visuals and tables

**Stage 2 plan.** `ch02-figure-01` (Figure 2): from a stakeholder need to acceptance criteria and a test. Table 1: requirements artifacts and the questions they answer.

The registered figure is `ch02-figure-01` (Figure 2), “From need to acceptance criteria.” Its registered caption is “Figure 2. From a stakeholder need to acceptance criteria and a test.” Its registered alt text is “A chain from stakeholder need to user story, acceptance criteria, and an automated test.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 1 framed the engineering context; this chapter fills it with a real need.

### Next-unit hand-off

**Stage 2 plan.** Chapter 3 plans the work that follows from the requirements.

## 1. Discovery, not collection

**Stage 2 plan.** Stakeholders, interviews, observation, and existing systems. A requirement is discovered through contact with the problem, not gathered from a form.

## 2. Framing the need

**Stage 2 plan.** Jobs, outcomes, user stories, and use cases. Avoid solution language; separate the need from the proposed feature.

## 3. Acceptance criteria

**Stage 2 plan.** Testable conditions, examples, edge cases, and Given/When/Then. The criterion is the bridge to testing.

## 4. Prioritization and conflict

**Stage 2 plan.** MoSCoW, cost of delay, Kano, and negotiation. Priorities are decisions under scarcity, not labels.

## 5. Recording uncertainty

**Stage 2 plan.** Assumptions, open questions, decision logs, and prototypes. A requirement with no recorded uncertainty is probably underspecified.

## 6. The debate

**Stage 2 plan.** Are user stories enough? Positions: stories versus specifications. Lesson: the artifact must support the decision it informs.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Are user stories enough?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Stories versus specifications.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: The artifact must support the decision it informs.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Stories versus specifications.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Role-play a stakeholder interview.
2. Write acceptance criteria.
3. Resolve a priority conflict.
4. Test a requirement.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Wiegers.
- Patton.
- Cohn.
- Evans on domain language.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 3 plans the work that follows from the requirements.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch02-` prefix, is completed in Stage 3.

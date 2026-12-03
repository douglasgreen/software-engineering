# Chapter 1 — From Program to Product

**Plan authority.** `outline.md` §4.1, “Chapter 1 — From Program to Product.” **Word target:** 9,000.

**Guiding question.** When does writing code become software engineering?

**Provisional claim.** Software engineering begins when a program must satisfy other people, survive change, and operate under constraints. The unit of work is the sociotechnical system — code, people, process, and operations — not the source file alone.

**Coverage and framing.** The lifecycle; stakeholders; value and constraints; technical work versus engineering responsibility; the difference between a script, a product, and a service; a small Python service as a running case.

**Exclusions and companion boundary.** Models of computation and formal semantics are the companion’s Chs. 1–8. This chapter defines the engineering context, not the theory of the program.

**Companion anchor.** *The Shape of Computation*, Ch. 1, “What Computation Is,” and Ch. 2, “Models of Computation.”

**Languages and environment.** Python for the running example; a short shell script for contrast.

**Roadmap.** The chapter proceeds through six numbered sections: (1) The engineering gap; (2) The sociotechnical system; (3) Value and constraints; (4) Lifecycle models; (5) The running case; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A Python script that works on a laptop but fails for its first external user. Ask what changed and which decision was never made.

### Feature box

**The tradeoff.** A script-versus-service decision: what the team gains, what it takes on, and what it can defer.

### Worked example

**Stage 2 plan.** A composite running case: a working script becomes a small service. The example maps users, constraints, lifecycle, and the first operational decision, and labels the case as constructed.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Name the users.
2. List the constraints.
3. Define the service boundary.
4. Choose the lifecycle.
5. Record the first risk.

### Visuals and tables

**Stage 2 plan.** `ch01-figure-01` (Figure 1): the engineering feedback loop from requirement to operation. No table.

The registered figure is `ch01-figure-01` (Figure 1), “The engineering feedback loop.” Its registered caption is “Figure 1. The engineering feedback loop from requirement to operation.” Its registered alt text is “A circular loop linking requirement, design, build, test, deploy, operate, and learn.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Opens the book; no previous unit.

### Next-unit hand-off

**Stage 2 plan.** Chapter 2 asks how to discover what the service should actually do.

## 1. The engineering gap

**Stage 2 plan.** A program that works for its author versus a product that works for users. Stakeholders, constraints, and the lifecycle turn a program into an engineering object.

## 2. The sociotechnical system

**Stage 2 plan.** Code, people, process, and operations. The chapter introduces the running case: a small Python service with real users and an on-call rotation.

## 3. Value and constraints

**Stage 2 plan.** Functional and quality requirements; cost, time, and risk. Engineering is the art of making the tradeoff explicit.

## 4. Lifecycle models

**Stage 2 plan.** Waterfall, iterative, and continuous delivery as different ways of managing risk. The model is a risk-management choice, not a tribe.

## 5. The running case

**Stage 2 plan.** A script becomes a service. Identify the decisions, owners, and evidence at each transition.

## 6. The debate

**Stage 2 plan.** Is software engineering just programming with meetings? Positions: craft versus discipline. Lesson: responsibility for change and operation defines the discipline.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is software engineering just programming with meetings?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Craft versus discipline.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Responsibility for change and operation defines the discipline.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Craft versus discipline.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Map stakeholders.
2. Classify constraints.
3. Write a lifecycle plan.
4. Test the service’s first failure mode.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Brooks.
- McConnell.
- Sommerville.
- A site-reliability source for operations.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 2 asks how to discover what the service should actually do.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch01-` prefix, is completed in Stage 3.

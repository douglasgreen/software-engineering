# Chapter 12 — Debugging and Diagnosis

**Plan authority.** `outline.md` §4.3, “Chapter 12 — Debugging and Diagnosis.” **Word target:** 9,000.

**Guiding question.** How do we find the cause of a failure instead of guessing?

**Provisional claim.** Debugging is hypothesis-driven investigation. Reproduction, observation, bisection, and instrumentation turn a symptom into a testable cause.

**Coverage and framing.** Scientific debugging; minimal reproductions; `git bisect`; debuggers; profilers; logs and traces; postmortems; a production-like bug diagnosed step by step.

**Exclusions and companion boundary.** Machine models and performance theory are the companion’s Ch. 23; incident response is this book’s Ch. 20. This chapter diagnoses a defect; it does not run an incident.

**Companion anchor.** *The Shape of Computation*, Ch. 23, “Machines and Performance Models.”

**Languages and environment.** Python `pdb`, `py-spy`, and `logging`; a shell example for process inspection.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Scientific debugging; (2) Reproduction; (3) Bisection and instrumentation; (4) Distributed diagnosis; (5) Postmortems; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A bug that appears only in production under load. Ask what evidence is missing and what reproduction would need to capture.

### Feature box

**The code.** A minimal reproduction and a `git bisect` run. The box shows the commit that introduced the defect and the test that now guards it.

### Worked example

**Stage 2 plan.** A production-only bug reproduced with a minimal case and bisected to a commit. The example shows the evidence captured before the fix.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Capture the environment.
2. Minimize the input.
3. Bisect the history.
4. Instrument the boundary.
5. Write the regression test.

### Visuals and tables

**Stage 2 plan.** No visual. No table.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 11 caught static defects; this chapter diagnoses the dynamic ones.

### Next-unit hand-off

**Stage 2 plan.** Part 4 asks how to keep the system reliable, fast, secure, and responsible.

## 1. Scientific debugging

**Stage 2 plan.** Observe, hypothesize, experiment, and conclude. Guess-and-check is replaced by a loop that produces evidence.

## 2. Reproduction

**Stage 2 plan.** Minimal cases, environment capture, determinism, and input recording. A bug that cannot be reproduced is a bug that cannot be fixed confidently.

## 3. Bisection and instrumentation

**Stage 2 plan.** `git bisect`, logging, debuggers, and profilers. The tool follows the hypothesis.

## 4. Distributed diagnosis

**Stage 2 plan.** Logs, traces, correlation IDs, and service boundaries. The failure may be in the interaction, not the code.

## 5. Postmortems

**Stage 2 plan.** Timeline, causes, contributing factors, and action items. The review is about the system, not the person.

## 6. The debate

**Stage 2 plan.** Is debugging a skill or a process? Positions: intuition versus method. Lesson: process makes skill reproducible and teachable.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is debugging a skill or a process?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Intuition versus method.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Process makes skill reproducible and teachable.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Intuition versus method.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Reproduce a bug.
2. Bisect a history.
3. Add instrumentation.
4. Write a postmortem.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Zeller.
- Agans.
- Spinellis.
- A site-reliability text.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Part 4 asks how to keep the system reliable, fast, secure, and responsible.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch12-` prefix, is completed in Stage 3.

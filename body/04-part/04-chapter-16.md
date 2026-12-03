# Chapter 16 — Privacy, Safety, and Responsible Software

**Plan authority.** `outline.md` §4.4, “Chapter 16 — Privacy, Safety, and Responsible Software.” **Word target:** 9,000.

**Guiding question.** What responsibilities come with collecting data and deploying automated decisions?

**Provisional claim.** Privacy, accessibility, safety, and fairness are engineering requirements with legal and ethical consequences. They must be designed and tested, not asserted in a policy.

**Coverage and framing.** Data protection principles; data minimization; consent and retention; accessibility (WCAG); AI governance and disclosure; risk assessment; regulation; a data-flow review for a feature.

**Exclusions and companion boundary.** Learning theory and statistical guarantees are the companion’s Ch. 16. This chapter governs a product; it does not derive a generalization bound.

**Companion anchor.** *The Shape of Computation*, Ch. 16, “Computational Learning Theory.”

**Languages and environment.** Python for a data-minimization check; HTML/ARIA examples for accessibility.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Data lifecycle; (2) Privacy engineering; (3) Accessibility; (4) AI and automated decisions; (5) Safety and fairness; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A feature that logs user data “for debugging” and never deletes it. Ask which obligation was missed and who owns the fix.

### Feature box

**The measure.** A data-flow review for a feature. The box follows one field from collection to deletion and marks the gaps.

### Worked example

**Stage 2 plan.** A data-flow and accessibility review for one feature. The example follows a field from collection to deletion and checks the keyboard path.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Map the data.
2. Minimize collection.
3. Check retention.
4. Test keyboard access.
5. Record the residual risk.

### Visuals and tables

**Stage 2 plan.** No visual. No table.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 15 secured the system; this chapter broadens responsibility to privacy, access, and safety.

### Next-unit hand-off

**Stage 2 plan.** Part 5 asks how to deliver and operate the system without losing these qualities.

## 1. Data lifecycle

**Stage 2 plan.** Collection, purpose, retention, and deletion. Data minimization is an engineering requirement, not a policy slogan.

## 2. Privacy engineering

**Stage 2 plan.** Consent, anonymization, access control, and the basics of GDPR and CCPA. The chapter gives jurisdiction and year.

## 3. Accessibility

**Stage 2 plan.** WCAG, semantic HTML, keyboard access, and screen-reader testing. Accessibility is a quality attribute with legal force.

## 4. AI and automated decisions

**Stage 2 plan.** Disclosure, evaluation, human oversight, and risk. The model is part of a sociotechnical system.

## 5. Safety and fairness

**Stage 2 plan.** Harms, affected groups, red lines, and incident response. The chapter uses a documented case, not a hypothetical.

## 6. The debate

**Stage 2 plan.** Is ethics outside engineering? Positions: separate values versus engineering requirements. Lesson: obligations become requirements, tests, and release gates.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is ethics outside engineering?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Separate values versus engineering requirements.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Obligations become requirements, tests, and release gates.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Separate values versus engineering requirements.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Map a data flow.
2. Run an accessibility check.
3. Assess an AI feature.
4. Test deletion.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- GDPR.
- WCAG.
- The NIST AI Risk Management Framework.
- A responsible-software text.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Part 5 asks how to deliver and operate the system without losing these qualities.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch16-` prefix, is completed in Stage 3.

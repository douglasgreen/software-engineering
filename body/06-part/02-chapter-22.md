# Chapter 22 — Documentation and Knowledge

**Plan authority.** `outline.md` §4.6, “Chapter 22 — Documentation and Knowledge.” **Word target:** 9,000.

**Guiding question.** What documentation does a team actually need, and how does it stay true?

**Provisional claim.** Documentation is part of the system. Docs-as-code, architecture decision records, runbooks, and onboarding paths preserve decisions and reduce bus factor.

**Coverage and framing.** READMEs; architecture decision records; runbooks; API docs; diagrams; onboarding; docs-as-code; documentation review; a small documentation set for the running example.

**Exclusions and companion boundary.** Formal specification is the companion’s Ch. 6. This chapter documents decisions and operations; it does not formalize a contract.

**Companion anchor.** *The Shape of Computation*, Ch. 6, “Logic and Specification.”

**Languages and environment.** Markdown, MkDocs or Sphinx, and a docs-as-code pipeline.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Documentation as a system; (2) Decision records; (3) Operational documentation; (4) API and onboarding documentation; (5) Knowledge transfer; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A runbook that fails during an incident because it is stale. Ask how freshness is tested and who owns the update.

### Feature box

**The code.** An ADR and a docs-as-code check. The box shows a broken link or stale command caught by CI.

### Worked example

**Stage 2 plan.** An ADR and a tested runbook for the running service. The example shows a stale command caught by a docs check.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Name the audience.
2. Write the decision.
3. Test the runbook.
4. Link the code.
5. Set a review date.

### Visuals and tables

**Stage 2 plan.** No visual. No table.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 21 changed the system; this chapter preserves the knowledge needed to change it again.

### Next-unit hand-off

**Stage 2 plan.** Chapter 23 asks how teams and processes shape the system.

## 1. Documentation as a system

**Stage 2 plan.** Audience, purpose, and freshness. Documentation that is not maintained is a liability with good formatting.

## 2. Decision records

**Stage 2 plan.** ADRs; context, decision, consequences, and supersession. The record explains why, not only what.

## 3. Operational documentation

**Stage 2 plan.** Runbooks, dashboards, alerts, and tested procedures. A runbook is code for a human under stress.

## 4. API and onboarding documentation

**Stage 2 plan.** Reference versus tutorial; examples; documentation tests. The reader’s task decides the form.

## 5. Knowledge transfer

**Stage 2 plan.** Bus factor, pairing, ownership, and diagrams. Documentation is one part of a larger knowledge system.

## 6. The debate

**Stage 2 plan.** Is documentation a tax? Positions: writing versus building. Lesson: undocumented decisions are liabilities, and docs-as-code makes them testable.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is documentation a tax?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Writing versus building.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Undocumented decisions are liabilities, and docs-as-code makes them testable.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Writing versus building.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Write an ADR.
2. Test a runbook.
3. Create an onboarding path.
4. Review documentation.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Nygard.
- Procida.
- Google’s developer-documentation guide.
- Evans.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 23 asks how teams and processes shape the system.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch22-` prefix, is completed in Stage 3.

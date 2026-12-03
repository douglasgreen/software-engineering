# Chapter 20 — Observability and Incident Response

**Plan authority.** `outline.md` §4.5, “Chapter 20 — Observability and Incident Response.” **Word target:** 9,000.

**Guiding question.** How do we know what a production system is doing, and what do we do when it fails?

**Provisional claim.** Observability is the ability to ask new questions of a system. Logs, metrics, traces, SLOs, and incident practice turn production behavior into evidence and recovery into a repeatable process.

**Coverage and framing.** Logs, metrics, and traces; OpenTelemetry; SLOs and error budgets; alerting; on-call; incident command; postmortems; a small incident timeline and review.

**Exclusions and companion boundary.** Process calculi and concurrent verification are the companion’s Ch. 18; consistency theory is its Ch. 20. This chapter observes and responds to a running system.

**Companion anchor.** *The Shape of Computation*, Ch. 18, “Process Calculi and Concurrent Verification,” and Ch. 20, “Consistency, Time, and Replication.”

**Languages and environment.** Python with OpenTelemetry; Prometheus query examples; a postmortem template.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Signals; (2) SLOs and alerting; (3) Instrumentation; (4) Incident response; (5) Postmortems; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** An outage detected by customers before the dashboards. Ask which signal was missing and why the alert did not fire.

### Feature box

**The code.** A trace through two services and an SLO burn-rate alert. The box connects one slow span to the user-visible symptom.

### Worked example

**Stage 2 plan.** A trace through two services and an SLO burn-rate alert. The example connects one slow span to the user-visible symptom.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Define the SLI.
2. Set the SLO.
3. Instrument the path.
4. Write the alert.
5. Run an incident drill.

### Visuals and tables

**Stage 2 plan.** `ch20-figure-01` (Figure 12): an incident timeline from detection to recovery and review. No table.

The registered figure is `ch20-figure-01` (Figure 12), “The incident timeline.” Its registered caption is “Figure 12. An incident timeline from detection to recovery and review.” Its registered alt text is “A horizontal timeline marking detection, acknowledgement, mitigation, recovery, and postmortem.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 19 deployed the system; this chapter makes its behavior visible.

### Next-unit hand-off

**Stage 2 plan.** Part 6 asks how to keep the system and the team healthy over years.

## 1. Signals

**Stage 2 plan.** Logs, metrics, and traces; structured events; correlation. Each signal answers a different question.

## 2. SLOs and alerting

**Stage 2 plan.** Service-level indicators, objectives, error budgets, and burn rates. An alert should be actionable.

## 3. Instrumentation

**Stage 2 plan.** OpenTelemetry, spans, cardinality, and privacy. Instrumentation is part of the design.

## 4. Incident response

**Stage 2 plan.** Roles, communication, mitigation before cause, and timelines. The first job is to reduce harm.

## 5. Postmortems

**Stage 2 plan.** Blameless review, contributing factors, and action tracking. The output is a changed system.

## 6. The debate

**Stage 2 plan.** Is observability just monitoring? Positions: known questions versus unknown questions. Lesson: design for questions you have not asked yet.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is observability just monitoring?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Known questions versus unknown questions.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Design for questions you have not asked yet.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Known questions versus unknown questions.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Instrument a service.
2. Define SLOs.
3. Run an incident drill.
4. Write a postmortem.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- A site-reliability text.
- Majors et al.
- OpenTelemetry documentation.
- Allspaw.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Part 6 asks how to keep the system and the team healthy over years.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch20-` prefix, is completed in Stage 3.

# Chapter 4 — Measurement and Evidence

**Plan authority.** `outline.md` §4.1, “Chapter 4 — Measurement and Evidence.” **Word target:** 9,000.

**Guiding question.** Which numbers help a software team make better decisions, and which mislead?

**Provisional claim.** Measurement is useful only when it is tied to a decision, a comparison, and a theory of behavior. Vanity metrics and Goodhart effects are design failures, not reporting accidents.

**Coverage and framing.** DORA and flow metrics; quality metrics; baselines; experiments; decision records; dashboards; the limits of benchmarks and surveys; how to stop measuring.

**Exclusions and companion boundary.** Computational benchmarks and complexity measures are the companion’s Chs. 9 and 12. This chapter measures team and system outcomes, not algorithmic cost.

**Companion anchor.** *The Shape of Computation*, Ch. 12, “Hardness in Practice,” and Ch. 9, “Measuring Computation.”

**Languages and environment.** Python for a small metric calculation and a reproducibility check; SQL for a delivery query.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Decision-first measurement; (2) Delivery and flow metrics; (3) Quality metrics; (4) Experiments and baselines; (5) Metrics that mislead; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A dashboard that improves while customer complaints rise. Ask what the metric measured and what it missed.

### Feature box

**The measure.** A lead-time distribution with a misleading average. The box shows the tail that the average hides.

### Worked example

**Stage 2 plan.** A lead-time distribution for one team. The example shows an improving average while the tail worsens, and the decision the metric should inform.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Name the decision.
2. Define the metric.
3. Collect a baseline.
4. Inspect the distribution.
5. Record the countermetric.

### Visuals and tables

**Stage 2 plan.** No visual. Table 1: measurement frameworks, their decisions, and their failure modes.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 3 planned the work; this chapter supplies evidence about the plan.

### Next-unit hand-off

**Stage 2 plan.** Part 2 asks how to shape the system the measurements describe.

## 1. Decision-first measurement

**Stage 2 plan.** What decision will the metric inform? What comparison is being made? What behavior might the metric change?

## 2. Delivery and flow metrics

**Stage 2 plan.** Lead time, cycle time, throughput, work in progress, and the DORA measures. Each has a definition and a failure mode.

## 3. Quality metrics

**Stage 2 plan.** Defects, change failure rate, recovery time, and countermetrics. A quality metric that rewards hiding defects is a design error.

## 4. Experiments and baselines

**Stage 2 plan.** A/B tests, before-and-after comparisons, confounders, and statistical caution. A dashboard is not an experiment.

## 5. Metrics that mislead

**Stage 2 plan.** Goodhart effects, vanity metrics, aggregation, and gaming. The chapter includes a dashboard that improves while customers complain.

## 6. The debate

**Stage 2 plan.** Should teams be measured by metrics? Positions: evidence versus surveillance. Lesson: measure for learning and decisions, not for judgment.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Should teams be measured by metrics?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Evidence versus surveillance.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Measure for learning and decisions, not for judgment.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Evidence versus surveillance.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Design a metric.
2. Analyze a dashboard.
3. Run a small experiment.
4. Test a metric for gaming.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Forsgren et al.
- Humble and Farley.
- Deming.
- A statistical-process-control source.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Part 2 asks how to shape the system the measurements describe.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch04-` prefix, is completed in Stage 3.

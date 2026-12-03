# Chapter 14 — Performance Engineering

**Plan authority.** `outline.md` §4.4, “Chapter 14 — Performance Engineering.” **Word target:** 9,000.

**Guiding question.** How do we make software faster without making it worse?

**Provisional claim.** Performance work starts with a workload, a measurement, and a budget. Profiling and benchmarking identify the bottleneck before optimization changes the design.

**Coverage and framing.** Latency and throughput; workload modeling; profiling; benchmarking; caching; database performance; capacity planning; performance budgets; a slow Python endpoint improved by measurement.

**Exclusions and companion boundary.** Complexity theory and machine models are the companion’s Chs. 9 and 23. This chapter measures and tunes a real system; it does not derive asymptotic bounds.

**Companion anchor.** *The Shape of Computation*, Ch. 9, “Measuring Computation,” Ch. 10, “Complexity Classes and Hardness,” Ch. 12, “Hardness in Practice,” and Ch. 23, “Machines and Performance Models.”

**Languages and environment.** Python `cProfile`, `py-spy`, and `pytest-benchmark`; SQL query plans; a C extension only if the measurement justifies it.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Workload and budget; (2) Profiling; (3) Benchmarking; (4) Optimization; (5) Capacity; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** An endpoint that is fast on average but slow for the 99th percentile. Ask which metric matters and which user experiences the tail.

### Feature box

**The measure.** A profile of a Python endpoint and the one change that matters. The box shows the before-and-after distribution, not only the mean.

### Worked example

**Stage 2 plan.** A slow Python endpoint profiled and optimized against a latency budget. The example shows the tail before and after the change.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Define the workload.
2. Set a budget.
3. Profile.
4. Change one bottleneck.
5. Re-measure the tail.

### Visuals and tables

**Stage 2 plan.** No visual. No table.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 13 kept failure contained; this chapter keeps performance within budget.

### Next-unit hand-off

**Stage 2 plan.** Chapter 15 asks how to keep the system secure under realistic threats.

## 1. Workload and budget

**Stage 2 plan.** Latency and throughput; percentiles; service-level objectives; the workload model. “Fast” is meaningless without a target.

## 2. Profiling

**Stage 2 plan.** CPU, memory, and I/O; sampling versus instrumentation; flame graphs. Profile before optimizing.

## 3. Benchmarking

**Stage 2 plan.** Repetitions, variance, environment, and micro versus macro workloads. A benchmark is an experiment with a validity claim.

## 4. Optimization

**Stage 2 plan.** Caching, batching, indexing, and concurrency. Every optimization trades one resource for another.

## 5. Capacity

**Stage 2 plan.** Queues, utilization, scaling, and cost per request. Capacity planning is applied queueing theory.

## 6. The debate

**Stage 2 plan.** Optimize early or late? Positions: design for performance versus measure first. Lesson: measure against a budget, and let the budget decide when.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Optimize early or late?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Design for performance versus measure first.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Measure against a budget, and let the budget decide when.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Design for performance versus measure first.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Profile an endpoint.
2. Design a benchmark.
3. Optimize a query.
4. Test a capacity model.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Gregg.
- Kleppmann.
- A site-reliability text.
- A queueing-theory primer.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 15 asks how to keep the system secure under realistic threats.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch14-` prefix, is completed in Stage 3.

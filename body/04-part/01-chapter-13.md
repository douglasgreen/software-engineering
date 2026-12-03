# Chapter 13 — Designing for Failure

**Plan authority.** `outline.md` §4.4, “Chapter 13 — Designing for Failure.” **Word target:** 9,000.

**Guiding question.** How should a system behave when its dependencies fail?

**Provisional claim.** Failure is normal. Timeouts, retries with backoff, circuit breakers, bulkheads, idempotency, and graceful degradation are design decisions, not emergency patches.

**Coverage and framing.** Failure modes; timeouts; retries and backoff; circuit breakers; bulkheads; graceful degradation; idempotency; chaos engineering; a small Python service with a failing dependency.

**Exclusions and companion boundary.** Distributed impossibility and consistency theory are the companion’s Chs. 19–20. This chapter designs a response; it does not prove what is impossible.

**Companion anchor.** *The Shape of Computation*, Ch. 8, “Verification and Proof,” Ch. 17, “Concurrency and Its Semantics,” and Ch. 19, “Distributed Computing Theory.”

**Languages and environment.** Python with `httpx` and a retry library; a fault-injection test.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Failure modes; (2) Timeouts and retries; (3) Circuit breakers and bulkheads; (4) Testing failure; (5) Recovery; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A retry loop that turns a slow dependency into an outage. Ask what the timeout budget was and who owned it.

### Feature box

**The code.** A retry with backoff and jitter, plus a test that simulates failure. The box shows the load multiplier and the budget.

### Worked example

**Stage 2 plan.** A failing dependency protected by a timeout, a bounded retry, and a circuit breaker. The example shows the load multiplier and the user-visible degradation.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Set a timeout budget.
2. Bound retries.
3. Add jitter.
4. Add a breaker.
5. Test the fallback.

### Visuals and tables

**Stage 2 plan.** `ch13-figure-01` (Figure 9): failure-response patterns along a request path. Table 1: failure patterns, their costs, and their failure modes.

The registered figure is `ch13-figure-01` (Figure 9), “Failure-response patterns.” Its registered caption is “Figure 9. Failure-response patterns along a request path.” Its registered alt text is “A request path with timeout, retry, circuit breaker, and bulkhead marked where each one acts.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Part 3 built and tested the code; this chapter designs for its failure.

### Next-unit hand-off

**Stage 2 plan.** Chapter 14 asks how to make the system fast enough without making it fragile.

## 1. Failure modes

**Stage 2 plan.** Crash, timeout, slowness, partial failure, and Byzantine behavior. Each needs a different response.

## 2. Timeouts and retries

**Stage 2 plan.** Budgets, backoff, jitter, and retry storms. Retries multiply load and must be bounded.

## 3. Circuit breakers and bulkheads

**Stage 2 plan.** Isolation, load shedding, and degradation. The goal is to contain failure, not to hide it.

## 4. Testing failure

**Stage 2 plan.** Fault injection, chaos experiments, and game days. The blast radius is part of the test design.

## 5. Recovery

**Stage 2 plan.** Fallbacks, queues, reconciliation, and graceful degradation. Recovery is a user-visible behavior.

## 6. The debate

**Stage 2 plan.** Should systems fail fast or degrade? Positions: predictability versus partial service. Lesson: choose the user-visible behavior before choosing the pattern.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Should systems fail fast or degrade?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Predictability versus partial service.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Choose the user-visible behavior before choosing the pattern.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Predictability versus partial service.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Add timeouts.
2. Design a circuit breaker.
3. Inject a fault.
4. Test recovery.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Nygard.
- A site-reliability text.
- Kleppmann.
- A cloud reliability framework.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 14 asks how to make the system fast enough without making it fragile.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch13-` prefix, is completed in Stage 3.

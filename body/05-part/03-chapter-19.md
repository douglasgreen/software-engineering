# Chapter 19 — Deployment and Infrastructure

**Plan authority.** `outline.md` §4.5, “Chapter 19 — Deployment and Infrastructure.” **Word target:** 9,000.

**Guiding question.** How do we run software reliably on infrastructure we do not fully control?

**Provisional claim.** Infrastructure is code and configuration under version control. Environments, secrets, migrations, and rollback plans determine whether deployment is repeatable and whether recovery is possible.

**Coverage and framing.** Infrastructure as code; containers and orchestration; configuration; secrets; environments; database migrations in production; cloud and on-premises tradeoffs; a deployment plan and rollback.

**Exclusions and companion boundary.** Distributed theory and consistency are the companion’s Chs. 19–20. This chapter operates infrastructure; it does not prove a consensus protocol.

**Companion anchor.** *The Shape of Computation*, Ch. 19, “Distributed Computing Theory,” and Ch. 20, “Consistency, Time, and Replication.”

**Languages and environment.** Terraform or Pulumi; Docker; SQL migration; shell.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Environments; (2) Infrastructure as code; (3) Deployment strategies; (4) Database changes; (5) Operational readiness; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A deployment that succeeds but breaks a database migration. Ask what the rollback plan covered and what it did not.

### Feature box

**The code.** An infrastructure plan and a migration plan. The box shows the sequence that keeps both old and new code working.

### Worked example

**Stage 2 plan.** A deployment plan with an expand/contract migration and a rollback limit. The example shows the sequence that keeps old and new code working.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Write the IaC change.
2. Plan the migration.
3. Test rollback.
4. Write the readiness checklist.
5. Name the owner.

### Visuals and tables

**Stage 2 plan.** No visual. No table.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 18 delivered the artifact; this chapter places it in an environment.

### Next-unit hand-off

**Stage 2 plan.** Chapter 20 asks how to see what the running system is doing.

## 1. Environments

**Stage 2 plan.** Development, staging, and production; parity; configuration; secrets. An environment is a set of assumptions, not a server name.

## 2. Infrastructure as code

**Stage 2 plan.** Terraform or Pulumi; state; review; drift. Infrastructure changes are code changes and need the same gates.

## 3. Deployment strategies

**Stage 2 plan.** Recreate, rolling, blue-green, and canary. Each trades speed, cost, and rollback complexity.

## 4. Database changes

**Stage 2 plan.** Expand/contract, backfills, and rollback limits. A database migration is the hardest part of many deployments.

## 5. Operational readiness

**Stage 2 plan.** Runbooks, capacity, on-call, and a launch checklist. Readiness is evidence, not optimism.

## 6. The debate

**Stage 2 plan.** Should developers own production? Positions: “you build it, you run it” versus platform teams. Lesson: accountability and support must match.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Should developers own production?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: “you build it, you run it” versus platform teams.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Accountability and support must match.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: “you build it, you run it” versus platform teams.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Write infrastructure as code.
2. Plan a migration.
3. Test rollback.
4. Write a readiness checklist.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Humble and Farley.
- A site-reliability text.
- Terraform documentation.
- A database text.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 20 asks how to see what the running system is doing.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch19-` prefix, is completed in Stage 3.

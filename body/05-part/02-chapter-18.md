# Chapter 18 — Continuous Integration and Delivery

**Plan authority.** `outline.md` §4.5, “Chapter 18 — Continuous Integration and Delivery.” **Word target:** 9,000.

**Guiding question.** How do we shorten the path from commit to production without losing control?

**Provisional claim.** CI/CD is a feedback system. Small batches, automated gates, trunk-based development, and progressive delivery reduce risk by reducing batch size and time to evidence.

**Coverage and framing.** Pipeline stages; test and quality gates; trunk-based development; feature flags; canary and blue-green deployment; rollback; a GitHub Actions pipeline.

**Exclusions and companion boundary.** Verification theory is the companion’s Ch. 8. This chapter automates a delivery process; it does not prove the correctness of the gates.

**Companion anchor.** *The Shape of Computation*, Ch. 8, “Verification and Proof.”

**Languages and environment.** Python project with GitHub Actions; YAML pipeline; a feature-flag example.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Feedback loops; (2) Gates; (3) Trunk-based development; (4) Progressive delivery; (5) Pipeline security; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A pipeline that takes 90 minutes and is routinely bypassed. Ask which gate earned its cost and which was ritual.

### Feature box

**The code.** A GitHub Actions workflow with a test matrix and a deploy gate. The box shows the failure that stops the pipeline.

### Worked example

**Stage 2 plan.** A CI/CD pipeline with a test matrix, a quality gate, and a rollback path. The example shows the failure that stops the pipeline and the gate that earns its latency.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Define the gates.
2. Measure pipeline time.
3. Add a deploy gate.
4. Test rollback.
5. Remove a ritual gate.

### Visuals and tables

**Stage 2 plan.** `ch18-figure-01` (Figure 11): a CI/CD pipeline with quality gates and rollback. Table 1: CI/CD gates, evidence, and latency cost.

The registered figure is `ch18-figure-01` (Figure 11), “The delivery pipeline.” Its registered caption is “Figure 11. A CI/CD pipeline with quality gates and rollback.” Its registered alt text is “A pipeline from commit through tests, build, deploy, and verify, with a rollback path.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 17 made the artifact reproducible; this chapter automates the path to production.

### Next-unit hand-off

**Stage 2 plan.** Chapter 19 asks how to run the artifact on real infrastructure.

## 1. Feedback loops

**Stage 2 plan.** Commit-to-deploy time, batch size, and pipeline stages. The pipeline is an economic system for evidence.

## 2. Gates

**Stage 2 plan.** Tests, types, security, and review. Each gate buys evidence at a cost in latency.

## 3. Trunk-based development

**Stage 2 plan.** Short-lived branches, merge queues, and feature flags. Small batches reduce integration risk.

## 4. Progressive delivery

**Stage 2 plan.** Canary, blue-green, and feature flags. The rollout is part of the test.

## 5. Pipeline security

**Stage 2 plan.** Secrets, permissions, and supply-chain attacks. The pipeline is production infrastructure.

## 6. The debate

**Stage 2 plan.** How much should CI gate? Positions: fast merge versus exhaustive gates. Lesson: optimize for learning speed and the risk being controlled.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: How much should CI gate?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Fast merge versus exhaustive gates.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Optimize for learning speed and the risk being controlled.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Fast merge versus exhaustive gates.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Design a pipeline.
2. Add a gate.
3. Test rollback.
4. Secure secrets.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Humble and Farley.
- Forsgren et al.
- GitHub Actions documentation.
- The SLSA specification.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 19 asks how to run the artifact on real infrastructure.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch18-` prefix, is completed in Stage 3.

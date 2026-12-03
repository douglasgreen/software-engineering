# Chapter 17 — Builds, Packages, and Environments

**Plan authority.** `outline.md` §4.5, “Chapter 17 — Builds, Packages, and Environments.” **Word target:** 9,000.

**Guiding question.** How do we make a build reproducible and a dependency update safe?

**Provisional claim.** Reproducibility is a property of pinned inputs, isolated environments, and recorded provenance. Without it, “it works on my machine” is the only guarantee.

**Coverage and framing.** Python packaging with `pyproject.toml`; `uv` and `pip`; lockfiles; virtual environments; containers; SBOMs; supply-chain provenance; reproducible builds; a small project packaged and rebuilt.

**Exclusions and companion boundary.** Compiler implementation and language semantics are the companion’s Ch. 21. This chapter ships an artifact; it does not build a compiler.

**Companion anchor.** *The Shape of Computation*, Ch. 13, “Information and Coding,” and Ch. 21, “Programming Language Implementation.”

**Languages and environment.** Python `pyproject.toml`, `uv`, Docker; a shell script for the build.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Reproducibility; (2) Python packaging; (3) Containers; (4) Provenance; (5) Build failures; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A build that works locally but fails in CI. Ask which input differed and why the local environment hid it.

### Feature box

**The code.** A `pyproject.toml` and a locked build. The box shows the dependency that changed between the two environments.

### Worked example

**Stage 2 plan.** A Python project packaged with a lockfile and a container. The example reproduces the build on a second machine and identifies the unstated input.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Declare dependencies.
2. Lock them.
3. Build an image.
4. Record provenance.
5. Rebuild from clean.

### Visuals and tables

**Stage 2 plan.** No visual. No table.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Part 4 set the quality bar; this chapter makes the artifact reproducible.

### Next-unit hand-off

**Stage 2 plan.** Chapter 18 turns the build into a delivery pipeline.

## 1. Reproducibility

**Stage 2 plan.** Inputs, environments, lockfiles, and deterministic builds. A build is reproducible when another machine can recreate it.

## 2. Python packaging

**Stage 2 plan.** `pyproject.toml`, `uv` and `pip`, wheels, virtual environments, and dependency groups. The chapter packages the running example.

## 3. Containers

**Stage 2 plan.** Images, layers, reproducibility, and size. Containers isolate inputs; they do not guarantee reproducibility by themselves.

## 4. Provenance

**Stage 2 plan.** SBOMs, signing, checksums, and supply-chain levels. Provenance answers “what exactly is in this artifact?”

## 5. Build failures

**Stage 2 plan.** Cache, platform, native dependencies, and debugging. The failure is often an unstated input.

## 6. The debate

**Stage 2 plan.** Are containers always the answer? Positions: isolation versus portability and complexity. Lesson: isolate inputs, not just processes.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Are containers always the answer?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Isolation versus portability and complexity.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Isolate inputs, not just processes.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Isolation versus portability and complexity.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Pin dependencies.
2. Build a wheel.
3. Write a Dockerfile.
4. Test reproducibility.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- The Python Packaging User Guide.
- A reproducible-build source.
- The SLSA specification.
- Container documentation.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 18 turns the build into a delivery pipeline.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch17-` prefix, is completed in Stage 3.

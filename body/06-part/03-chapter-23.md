# Chapter 23 — Teams, Process, and Organization

**Plan authority.** `outline.md` §4.6, “Chapter 23 — Teams, Process, and Organization.” **Word target:** 9,000.

**Guiding question.** How do team structure and process shape the software that gets built?

**Provisional claim.** Conway’s law is a design constraint. Team boundaries, flow, and communication paths influence architecture and delivery more than any single methodology.

**Coverage and framing.** Agile and Lean; Scrum and Kanban; flow; team topologies; Conway’s law; code-review culture; distributed teams; a team-interaction design for the running example.

**Exclusions and companion boundary.** No direct theoretical counterpart. The nearest material is the companion’s Ch. 19 on coordination under failure, but the analogy is limited and is not used as evidence.

**Companion anchor.** No direct counterpart; this chapter is intentionally practice-only. The companion’s Ch. 19 is not a model of team behavior.

**Languages and environment.** No code required; a team-interaction diagram.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Conway’s law; (2) Team topologies; (3) Flow and process; (4) Communication; (5) Scaling; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** Two teams that deploy independently but share a database. Ask what architecture their communication produced and what it now prevents.

### Feature box

**The tradeoff.** A team-interaction design for a shared service. The box shows the communication path the design creates.

### Worked example

**Stage 2 plan.** A team-interaction design for a shared service. The example shows the communication path the design creates and the architecture it encourages.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Map communication.
2. Choose interaction modes.
3. Reduce a dependency.
4. Set ownership.
5. Review the topology.

### Visuals and tables

**Stage 2 plan.** `ch23-figure-01` (Figure 14): team interaction modes and the communication paths they create. No table.

The registered figure is `ch23-figure-01` (Figure 14), “Team interaction modes.” Its registered caption is “Figure 14. Team interaction modes and the communication paths they create.” Its registered alt text is “Three team boxes with collaboration, service, and platform interaction arrows.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 22 preserved knowledge; this chapter organizes the people who use it.

### Next-unit hand-off

**Stage 2 plan.** Chapter 24 asks what professional judgment requires of the individual engineer.

## 1. Conway’s law

**Stage 2 plan.** Architecture mirrors communication. The inverse Conway maneuver uses team design as an architectural tool.

## 2. Team topologies

**Stage 2 plan.** Stream-aligned, platform, enabling, and complicated-subsystem teams; interaction modes. The topology is a hypothesis about coordination cost.

## 3. Flow and process

**Stage 2 plan.** Agile and Lean, Kanban, work-in-progress limits, and batch size. Process is a control system for flow.

## 4. Communication

**Stage 2 plan.** Code review, pairing, RFCs, and decision rights. Synchronous and asynchronous communication solve different problems.

## 5. Scaling

**Stage 2 plan.** Team size, cognitive load, ownership, and platform teams. Scaling is about reducing coordination, not adding meetings.

## 6. The debate

**Stage 2 plan.** Is process the problem or the solution? Positions: discipline versus bureaucracy. Lesson: process should reduce coordination cost, and be removed when it does not.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is process the problem or the solution?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Discipline versus bureaucracy.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Process should reduce coordination cost, and be removed when it does not.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Discipline versus bureaucracy.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Map communication paths.
2. Design a team topology.
3. Analyze a process.
4. Run a retrospective.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Conway.
- Skelton and Pais.
- Forsgren et al.
- Reinertsen.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 24 asks what professional judgment requires of the individual engineer.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch23-` prefix, is completed in Stage 3.

# Chapter 7 — Data and State

**Plan authority.** `outline.md` §4.2, “Chapter 7 — Data and State.” **Word target:** 9,000.

**Guiding question.** How should an application represent and change its state?

**Provisional claim.** Data design outlives code. Schema, transactions, and consistency choices determine what the system can safely do, and migrations determine whether it can change.

**Coverage and framing.** Relational modeling; normalization and denormalization; schema migrations; transactions and isolation; ORMs; event sourcing; data retention; a PostgreSQL/SQLAlchemy example.

**Exclusions and companion boundary.** Relational algebra, query complexity, and consistency theory are the companion’s Chs. 20 and 22. This chapter makes a data design; it does not derive the model.

**Companion anchor.** *The Shape of Computation*, Ch. 13, “Information and Coding,” Ch. 20, “Consistency, Time, and Replication,” and Ch. 22, “Data and Query Models.”

**Languages and environment.** Python with SQLAlchemy and PostgreSQL; SQL for the queries.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Modeling state; (2) Schema evolution; (3) Transactions and isolation; (4) Consistency choices; (5) ORM limits; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A migration that locks a production table. Ask what the schema change assumed about traffic and rollback.

### Feature box

**The code.** An expand/contract migration with a backfill and a cleanup step. The box shows each deployable state.

### Worked example

**Stage 2 plan.** An expand/contract migration on a live schema. The example shows the old and new code both working during the backfill.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Model the invariant.
2. Plan expand.
3. Backfill.
4. Switch reads.
5. Contract and remove.

### Visuals and tables

**Stage 2 plan.** `ch07-figure-01` (Figure 5): a data model with its transaction and consistency boundaries. No table.

The registered figure is `ch07-figure-01` (Figure 5), “Data and transaction boundaries.” Its registered caption is “Figure 5. A data model with its transaction and consistency boundaries.” Its registered alt text is “A schema diagram with tables and a shaded boundary showing which writes commit together.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 6 set the architecture; this chapter designs its persistent state.

### Next-unit hand-off

**Stage 2 plan.** Chapter 8 connects the data to other systems through APIs.

## 1. Modeling state

**Stage 2 plan.** Entities, relationships, and invariants. Relational and document models answer different questions.

## 2. Schema evolution

**Stage 2 plan.** Migrations, backward compatibility, and expand/contract. A schema change is a deployment in disguise.

## 3. Transactions and isolation

**Stage 2 plan.** ACID, anomalies, and isolation levels. The level is a correctness decision, not a performance knob.

## 4. Consistency choices

**Stage 2 plan.** Strong versus eventual consistency, read models, and caching. The application must know which contract it has.

## 5. ORM limits

**Stage 2 plan.** SQLAlchemy, the unit of work, N+1 queries, and the point where SQL is clearer. The ORM is a tool, not the model.

## 6. The debate

**Stage 2 plan.** Normalize or denormalize? Positions: integrity versus read performance. Lesson: query patterns and invariants decide, and both can be tested.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Normalize or denormalize?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Integrity versus read performance.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Query patterns and invariants decide, and both can be tested.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Integrity versus read performance.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Design a schema.
2. Write a migration.
3. Test isolation behavior.
4. Optimize a query.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Kleppmann.
- Fowler.
- A database-systems text.
- The PostgreSQL documentation.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 8 connects the data to other systems through APIs.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch07-` prefix, is completed in Stage 3.

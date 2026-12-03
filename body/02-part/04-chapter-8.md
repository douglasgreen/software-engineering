# Chapter 8 — APIs and Integration

**Plan authority.** `outline.md` §4.2, “Chapter 8 — APIs and Integration.” **Word target:** 9,000.

**Guiding question.** How do we connect systems without coupling their failures?

**Provisional claim.** An API is a contract with a lifecycle. Versioning, idempotency, explicit failure semantics, and backward compatibility matter more than protocol fashion.

**Coverage and framing.** REST, gRPC, and event-driven integration; contracts; versioning; idempotency; retries; backward and forward compatibility; OpenAPI; a FastAPI service and a consumer.

**Exclusions and companion boundary.** Distributed consistency and consensus are the companion’s Chs. 19–20. This chapter designs the contract and the client behavior.

**Companion anchor.** *The Shape of Computation*, Ch. 20, “Consistency, Time, and Replication.”

**Languages and environment.** Python/FastAPI; a TypeScript client; protobuf for the gRPC contrast.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Contracts; (2) Protocols; (3) Versioning; (4) Failure semantics; (5) Testing contracts; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A client retries a payment and charges the customer twice. Ask what the API promised and what the client assumed.

### Feature box

**The code.** An idempotent FastAPI endpoint with an idempotency key. The box shows the duplicate request and the stored response.

### Worked example

**Stage 2 plan.** An idempotent payment endpoint. The example shows a duplicate request returning the stored response instead of charging twice.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. Define the contract.
2. Add an idempotency key.
3. Store the result.
4. Test a duplicate.
5. Document the failure semantics.

### Visuals and tables

**Stage 2 plan.** `ch08-figure-01` (Figure 6): the lifecycle of an API contract from introduction to retirement. No table.

The registered figure is `ch08-figure-01` (Figure 6), “The API lifecycle.” Its registered caption is “Figure 6. The lifecycle of an API contract from introduction to retirement.” Its registered alt text is “A timeline from API introduction through versions and deprecation to retirement, with client impact notes.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 7 designed the data; this chapter exposes it safely.

### Next-unit hand-off

**Stage 2 plan.** Part 3 builds and verifies the code inside these boundaries.

## 1. Contracts

**Stage 2 plan.** Resources, operations, errors, and idempotency. An API is a promise to consumers who cannot see the implementation.

## 2. Protocols

**Stage 2 plan.** REST, gRPC, and events. Each fits a different interaction pattern and failure model.

## 3. Versioning

**Stage 2 plan.** Backward and forward compatibility, deprecation, and the limits of semantic versioning. A version is a communication tool.

## 4. Failure semantics

**Stage 2 plan.** Retries, timeouts, and idempotency keys. At-least-once delivery is the default; exactly-once is a design achievement.

## 5. Testing contracts

**Stage 2 plan.** Consumer-driven contracts, OpenAPI, schema validation, and fuzzing. The contract is tested from both sides.

## 6. The debate

**Stage 2 plan.** REST, gRPC, or events? Positions: simplicity, performance, and decoupling. Lesson: the interaction pattern decides, not fashion.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: REST, gRPC, or events?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: Simplicity, performance, and decoupling.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: The interaction pattern decides, not fashion.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: Simplicity, performance, and decoupling.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Design an API.
2. Write a contract test.
3. Evolve a schema.
4. Test retries and idempotency.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- Richardson.
- The OpenAPI specification.
- GRPC documentation.
- Fowler on contracts.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Part 3 builds and verifies the code inside these boundaries.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch08-` prefix, is completed in Stage 3.

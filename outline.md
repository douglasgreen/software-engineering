# The Craft of Software Engineering — Book Outline

**Status:** Stage 0 basic plan. The title, author, genre, part structure, chapter grid, back matter, and budget are fixed. Each chapter entry is a planning brief, not a Stage 1 section plan. No manuscript files are seeded. Stage 1 expands the entries without changing the companion boundary in §1.7.

**Authority.** This file is the book plan. [`status.md`](status.md) is the current state. [`visuals.md`](visuals.md) is the visual register. The invariant process is [`docs/writing-process.md`](docs/writing-process.md).

**Contents.** [Overview](#1-book-overview) · [Structure](#2-structure-at-a-glance) · [Front matter](#3-front-matter) · [Parts and chapters](#4-parts-and-chapters) · [Back matter](#5-back-matter) · [Tables and data](#6-tables-and-data) · [Visuals](#7-visuals) · [Budget](#8-length-and-budget) · [Conventions](#9-conventions-and-terminology) · [Manifest](#10-manuscript-manifest)

---

## 1. Book Overview

### 1.1 Guiding question

How do professional developers turn uncertain requirements into software that can be designed, verified, delivered, operated, and changed without losing control?

### 1.2 Provisional thesis

Software engineering is the discipline of making and sustaining decisions under uncertainty. Durable practice rests on a small set of engineering habits: explicit requirements, modular design, testing at the right level, reproducible delivery, observability, security by design, and deliberate evolution. Those habits can be learned, measured, and improved. Theory explains why they work; this book shows how to apply them with Python and common tools.

### 1.3 Audience

Professional software developers, technical leads, and engineers moving from writing code to taking engineering responsibility. The reader is fluent in Python, has worked on a team, and has felt the pain of a system that is hard to change. The book does not assume a formal computer science background; where a theoretical result matters, it names the companion volume’s chapter instead of re-deriving it.

### 1.4 Scope and cutoff

- **Scope:** practical issues in software engineering, presented for working developers.
- **Included:** requirements and discovery, planning under uncertainty, measurement, modular design, architecture, data and state, APIs, code quality, testing, static assurance, debugging, reliability, performance, security, privacy, builds, continuous delivery, deployment, observability, incidents, maintenance, documentation, teams, and professional practice.
- **Excluded:** formal semantics, computability, complexity theory, cryptographic definitions, learning theory, and distributed impossibility proofs. Those belong to the companion volume, *The Shape of Computation*.
- **Also excluded:** general management, human resources, finance, and legal advice. The book stays within engineering decisions and the constraints that shape them.
- **Research cutoff:** November 30, 2026. Tool and version claims name the version. Later changes are historical.
- **Primary language:** Python 3.12 or later. TypeScript, Go, SQL, Rust, C, and shell appear where they make a practical point clearer.

### 1.5 Through-lines

1. **Decisions under uncertainty.** Good engineering makes assumptions visible, chooses reversible steps, and updates when evidence arrives.
2. **Feedback loops.** Fast, trustworthy feedback is the core economic advantage of modern software practice.
3. **Boundaries and interfaces.** Most design quality is the quality of the boundaries: modules, services, teams, and contracts.
4. **Failure is normal.** Systems fail in expected and unexpected ways; reliability is designed, not asserted.
5. **Change over time.** Code is read, modified, and operated far longer than it is first written.
6. **People and responsibility.** Software is made by people for people; process, communication, accessibility, privacy, and ethics are engineering concerns.
7. **Companion discipline.** The two volumes divide coverage explicitly; this book cites theory rather than re-teaching it.

### 1.6 Genre and required modules

The dominant genre is **computing**, as defined in [`docs/genres/computing.md`](docs/genres/computing.md). Every chapter uses the genre’s required modules: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, and notes when the chapter makes sourced claims. Visuals and tables are used where they carry the argument.

Because the book is practical, each chapter also adds a **worked example** and an **action checklist**. These are additional modules, not replacements: the debate is a real engineering tradeoff, the implications state what follows for practice, and the exercises are field exercises that ask the reader to apply, debug, analyze, and test. The answer key is Appendix B. There is no preface and no index.

### 1.7 Companion volume and division of coverage

**Companion volume:** *The Shape of Computation: A Theoretical Foundation for Software Developers*.

This volume owns the practical question — what a team should do, in what order, with which artifacts, under which constraints. The companion owns the theoretical question — what computation is, what programs mean, what is possible, and at what cost.

| Shared theme | This book owns | The companion owns |
|---|---|---|
| Foundations | Engineering context, requirements, planning, measurement | Models of computation, computability, formal languages, undecidability |
| Meaning and design | Modular design, architecture, data design, APIs | Semantics, specification, type theory, verification |
| Cost and construction | Code quality, testing practice, static assurance, debugging | Algorithm analysis, complexity, hardness, design paradigms |
| Information and assurance | Reliability, security engineering, performance engineering, privacy | Information theory, randomness, cryptographic definitions, learning theory |
| Concurrency and operations | Failure design, delivery, deployment, observability, incidents | Concurrency semantics, process calculi, distributed computability, consistency theory |
| Implementation and evolution | Maintenance, documentation, teams, professional practice | Language implementation, data and query theory, machine models, frontiers |

**Boundary rules.**

1. **Practice owns decisions, process, artifacts, tooling, operational procedures, team organization, and engineering judgment.** Theory owns definitions, models, proofs, asymptotic and impossibility results, and semantic foundations.
2. **No chapter re-teaches the other volume’s core.** This book cites a theoretical result rather than deriving it; the companion uses code only as an illustration of a definition or result.
3. **Shared examples may appear in both volumes, but from different angles.** This book analyzes the engineering decision; the companion analyzes the model. The same system may be used in both, with a different question.
4. **Cross-references name the companion chapter, not a page.** A cross-book reference is editorial guidance, not a dependency the reader must resolve to understand the argument.
5. **Every chapter has a companion anchor or an explicit “no direct counterpart” statement.** Stage 1 must fill this field and must not leave it blank.

**Topic ownership ledger.** This ledger is the working test for duplication. If a proposed section falls outside its owner, move it or cut it.

| Topic | Owner in this pair | Boundary note |
|---|---|---|
| Requirements, planning, process, measurement | This book, Chs. 1–4 | The companion formalizes a specification; it does not discover or schedule one. |
| Architecture, APIs, data design | This book, Chs. 5–8 | The companion supplies type and consistency theory; this book makes the design. |
| Code quality, testing, static assurance, debugging | This book, Chs. 9–12 | The companion proves properties; this book chooses evidence and workflow. |
| Reliability, security, performance, privacy | This book, Chs. 13–16 | The companion supplies guarantees and impossibility results. |
| Delivery, deployment, observability, incidents | This book, Chs. 17–20 | The companion supplies distributed and concurrency theory. |
| Maintenance, documentation, teams, professionalism | This book, Chs. 21–24 | The companion has no direct counterpart except the closing limits chapter. |
| Models of computation, automata, grammars | The companion, Chs. 1–4 | This book does not teach formal language theory. |
| Semantics, logic, types, verification | The companion, Chs. 5–8 | This book uses type checkers and tests; it does not derive soundness. |
| Algorithm analysis, complexity, hardness | The companion, Chs. 9–12 | This book profiles and benchmarks; it does not prove complexity classes. |
| Information, randomness, cryptography, learning theory | The companion, Chs. 13–16 | This book applies security and privacy practice; it does not define cryptographic security. |
| Concurrency and distributed theory | The companion, Chs. 17–20 | This book designs for failure and operates systems; it does not prove impossibility results. |
| Language implementation, data/query theory, machine models | The companion, Chs. 21–23 | This book packages, builds, and ships; it does not build a compiler. |

**Reading the pair.** The two volumes can be read in three orders: *paired* (read each part of this book with the matching part of the companion), *practice first* (read this book, then the companion for the theory behind the practices), or *theory first* (read the companion, then return here for the decisions it enables). The part pairing is: 1↔1, 2↔2, 3↔3, 4↔4, 5↔5, 6↔6. The chapter-level companion anchors below make the paired path usable without a second table of contents.

**Stage 1 instruction.** Before sealing the detailed outline, read the companion outline’s chapter grid and topic ledger. For every chapter, write the companion anchor and a one-line “do not duplicate” note. If a section cannot be assigned to one owner, split it: state the practical decision here and the theoretical result there. Do not solve an overlap by writing the same explanation twice.

---

## 2. Structure at a Glance

| Unit | Files | Words | Text pages | Purpose |
|---|---|---:|---:|---|
| **Introduction** | 1 | 10,000 | 20 | State the problem, thesis, method, scope, and route. |
| **Part 1 Introduction** | 1 | 1,000 | 2 | Frame the engineering context. |
| **Chapters 1–4** | 4 | 36,000 | 72 | Product, requirements, planning, measurement. |
| **Part 1 Conclusion** | 1 | 500 | 1 | Harvest the part and bridge to design. |
| **Part 2 Introduction** | 1 | 1,000 | 2 | Frame design and architecture. |
| **Chapters 5–8** | 4 | 36,000 | 72 | Modules, architecture, data, APIs. |
| **Part 2 Conclusion** | 1 | 500 | 1 | Harvest the part and bridge to construction. |
| **Part 3 Introduction** | 1 | 1,000 | 2 | Frame construction and verification. |
| **Chapters 9–12** | 4 | 36,000 | 72 | Code quality, testing, static assurance, debugging. |
| **Part 3 Conclusion** | 1 | 500 | 1 | Harvest the part and bridge to reliability. |
| **Part 4 Introduction** | 1 | 1,000 | 2 | Frame reliability, security, and performance. |
| **Chapters 13–16** | 4 | 36,000 | 72 | Failure, performance, security, responsibility. |
| **Part 4 Conclusion** | 1 | 500 | 1 | Harvest the part and bridge to delivery. |
| **Part 5 Introduction** | 1 | 1,000 | 2 | Frame delivery and operations. |
| **Chapters 17–20** | 4 | 36,000 | 72 | Builds, CI/CD, deployment, observability. |
| **Part 5 Conclusion** | 1 | 500 | 1 | Harvest the part and bridge to evolution. |
| **Part 6 Introduction** | 1 | 1,000 | 2 | Frame evolution and professional practice. |
| **Chapters 21–24** | 4 | 36,000 | 72 | Maintenance, documentation, teams, professionalism. |
| **Part 6 Conclusion** | 1 | 500 | 1 | Harvest the book and close without a bridge. |
| **Appendices A–D** | 4 | 24,000 | 48 | Templates, solutions, case study, toolchain. |
| **Glossary** | 1 | 3,000 | 6 | Define the book’s specialized terms. |
| **Further reading** | 1 | 3,000 | 6 | Annotated reader’s guide. |
| **Front/back matter** | — | — | 10 | Generated title, rights, and contents pages. |
| **Total** | 43 | 265,000 | 540 | Planning allowance, not a measured PDF count. |

The plan is **Medium** by the template’s length bands: 24 chapters in six parts. Every part has a visible introduction and conclusion. The appendices and glossary are reference matter, not chapters. No preface and no index are used.

---

## 3. Front Matter

### 3.1 Preface (absent)

**Decision:** no preface. The Introduction does the framing work, and a preface would duplicate the companion note and delay the practical argument. The Introduction remains `front/00-introduction.md`; no renumbering is needed.

### 3.2 Introduction

**File:** `front/00-introduction.md`

**Purpose.** State the book’s problem, thesis, method, scope, and route; establish the practical voice; and explain how the companion volume is used.

**Contents:**

1. **The problem.** Most developers learn engineering practice by accident, from the failures of one team, and inherit habits without the evidence or theory that explains when they work.
2. **The thesis.** Software engineering is decision-making under uncertainty; durable habits make assumptions visible, shorten feedback loops, and preserve the ability to change.
3. **The method.** For each topic: state the reader’s problem, give the method, show a worked example, state the strongest objection and the limits, and end with a testable checklist.
4. **Scope and cutoff.** What the book covers, what belongs to the companion, and why the boundary falls where it does.
5. **Sources and limits.** The book uses specifications, documented practice, incident reports, open-source code, and tested examples. It does not claim that one team’s experience generalizes without stated conditions.
6. **Language and terms.** Python 3.12+ as the working language; other languages where they clarify a point. Key terms are defined at first use and collected in the glossary.
7. **The reader’s route.** A linear path through Parts 1–6; a “current problem” path that starts with requirements, testing, delivery, or security; and a reference path through the appendices and glossary. The companion volume is named where theory takes over.
8. **Notes.** One combined list at the end.

**Word target:** 10,000.

**Visuals/data:** none.

**Stage 1 to add:** section and subsection plan; the exact opening problem; the source strategy; the reader’s-route diagram or table if it earns its place.

---

## 4. Parts and Chapters

Each entry below is a Stage 0 planning brief. It fixes the chapter’s question, claim, coverage, companion anchor, and word target. Stage 1 adds the planned sections, opening, feature box, debate, implications, worked example, action checklist, exercises, further-reading plan, visuals, tables, and bridge using the protocol in §4.7.

### 4.1 Part 1 — The Engineering Frame

**Directory:** `body/01-part/`

**Purpose.** Establish what software engineering is, how requirements are discovered, how work is planned under uncertainty, and how evidence is used to make decisions. The part gives the reader a frame for every later practice.

**Chapters:** 1–4.

**Part argument:** Software engineering begins when a program must satisfy other people, survive change, and operate under constraints. The engineering frame is not paperwork; it is the set of decisions that determine whether the later work solves the right problem.

**Part introduction:** `body/01-part/00-part-introduction.md`. States the part’s question, explains why coding skill is not enough, and previews the route from product to measurement. **Word target:** 1,000.

**Part conclusion:** `body/01-part/05-part-conclusion.md`. Harvests the part’s claims and bridges to design. **Word target:** 500.

**Hand-off:** Part 2 asks how to shape a system once the problem and constraints are visible.

#### Chapter 1 — From Program to Product

**File:** `body/01-part/01-chapter-1.md`

**Guiding question:** When does writing code become software engineering?

**Provisional claim:** Software engineering begins when a program must satisfy other people, survive change, and operate under constraints. The unit of work is the sociotechnical system — code, people, process, and operations — not the source file alone.

**Coverage:** the lifecycle; stakeholders; value and constraints; technical work versus engineering responsibility; the difference between a script, a product, and a service; a small Python service as a running case.

**Exclusions / companion boundary:** models of computation and formal semantics are the companion’s Chs. 1–8. This chapter defines the engineering context, not the theory of the program.

**Companion anchor:** *The Shape of Computation*, Ch. 1, “What Computation Is.”

**Python and other languages:** Python for the running example; a short shell script for contrast.

**Word target:** 9,000.

#### Chapter 2 — Requirements and Discovery

**File:** `body/01-part/02-chapter-2.md`

**Guiding question:** How do we learn what to build before building it?

**Provisional claim:** Requirements are discovered and negotiated, not collected. Explicit acceptance criteria, a record of assumptions, and a willingness to revise reduce the cost of being wrong.

**Coverage:** elicitation; interviews and observation; jobs to be done; user stories; acceptance criteria; prioritization; ambiguity and conflict; a requirements brief.

**Exclusions / companion boundary:** formal specification and logic are the companion’s Ch. 6. This chapter discovers intent; the companion formalizes a contract.

**Companion anchor:** *The Shape of Computation*, Ch. 6, “Logic and Specification.”

**Python and other languages:** Python/FastAPI example; Gherkin-style acceptance criteria.

**Word target:** 9,000.

#### Chapter 3 — Planning and Estimation Under Uncertainty

**File:** `body/01-part/03-chapter-3.md`

**Guiding question:** How can a team plan when the work is not yet understood?

**Provisional claim:** Plans are forecasts under uncertainty. Small batches, explicit assumptions, range-based estimates, and a visible critical path outperform false precision.

**Coverage:** scope and risk; the cone of uncertainty; estimation techniques; roadmaps; incremental delivery; dependencies and critical path; the cost of delay.

**Exclusions / companion boundary:** asymptotic cost and complexity theory are the companion’s Ch. 9. This chapter estimates human and organizational work, not algorithm cost.

**Companion anchor:** *The Shape of Computation*, Ch. 9, “Measuring Computation” — the distinction between a model and a forecast.

**Python and other languages:** Python for a small Monte Carlo estimation example; no project-management tool required.

**Word target:** 9,000.

#### Chapter 4 — Measurement and Evidence

**File:** `body/01-part/04-chapter-4.md`

**Guiding question:** Which numbers help a software team make better decisions, and which mislead?

**Provisional claim:** Measurement is useful only when it is tied to a decision, a comparison, and a theory of behavior. Vanity metrics and Goodhart effects are design failures, not reporting accidents.

**Coverage:** DORA and flow metrics; quality metrics; baselines; experiments; decision records; dashboards; the limits of benchmarks and surveys; how to stop measuring.

**Exclusions / companion boundary:** computational benchmarks and complexity measures are the companion’s Chs. 9 and 12. This chapter measures team and system outcomes, not algorithmic cost.

**Companion anchor:** *The Shape of Computation*, Ch. 12, “Hardness in Practice,” and Ch. 9, “Measuring Computation.”

**Python and other languages:** Python for a small metric calculation and a reproducibility check; SQL for a delivery query.

**Word target:** 9,000.

### 4.2 Part 2 — Design and Architecture

**Directory:** `body/02-part/`

**Purpose.** Teach the design decisions that determine whether a system can change: modularity, architecture, data and state, and APIs. The part turns requirements into boundaries.

**Chapters:** 5–8.

**Part argument:** Most long-term design quality is boundary quality. Modules, services, schemas, and APIs are contracts; good contracts hide decisions, make change local, and make failure visible.

**Part introduction:** `body/02-part/00-part-introduction.md`. States the part’s question, explains why boundaries outlive code, and previews the route from modules to APIs. **Word target:** 1,000.

**Part conclusion:** `body/02-part/05-part-conclusion.md`. Harvests the part’s claims and bridges to construction. **Word target:** 500.

**Hand-off:** Part 3 asks how to build and verify the code inside those boundaries.

#### Chapter 5 — Modular Design

**File:** `body/02-part/01-chapter-5.md`

**Guiding question:** What makes a module a good boundary?

**Provisional claim:** Good modularity hides decisions behind stable interfaces and minimizes the cost of change. Cohesion, coupling, and dependency direction are the measurable consequences.

**Coverage:** information hiding; interfaces; cohesion and coupling; dependency inversion; package design; Python packages and import boundaries; a refactoring from a tangled module to a clean one.

**Exclusions / companion boundary:** type theory and semantics are the companion’s Chs. 5 and 7. This chapter designs boundaries; it does not define type soundness.

**Companion anchor:** *The Shape of Computation*, Ch. 7, “Types and Type Systems.”

**Python and other languages:** Python packages and protocols; a TypeScript interface for contrast.

**Word target:** 9,000.

#### Chapter 6 — Architecture and Quality Attributes

**File:** `body/02-part/02-chapter-6.md`

**Guiding question:** How do we choose an architecture when every choice trades one quality for another?

**Provisional claim:** Architecture is the set of decisions that are expensive to change. Quality-attribute scenarios, explicit boundaries, and fitness functions make the tradeoffs visible before they become incidents.

**Coverage:** architectural styles; boundaries; quality attributes; tradeoff analysis; architecture decision records; fitness functions; C4 diagrams; a small service architecture.

**Exclusions / companion boundary:** verification theory is the companion’s Ch. 8; concurrency semantics is its Ch. 17. This chapter chooses a structure and records the decision.

**Companion anchor:** *The Shape of Computation*, Ch. 8, “Verification and Proof,” and Ch. 17, “Concurrency and Its Semantics.”

**Python and other languages:** Python service example; a diagram in C4 notation; no cloud-specific product endorsement.

**Word target:** 9,000.

#### Chapter 7 — Data and State

**File:** `body/02-part/03-chapter-7.md`

**Guiding question:** How should an application represent and change its state?

**Provisional claim:** Data design outlives code. Schema, transactions, and consistency choices determine what the system can safely do, and migrations determine whether it can change.

**Coverage:** relational modeling; normalization and denormalization; schema migrations; transactions and isolation; ORMs; event sourcing; data retention; a PostgreSQL/SQLAlchemy example.

**Exclusions / companion boundary:** relational algebra, query complexity, and consistency theory are the companion’s Chs. 20 and 22. This chapter makes a data design; it does not derive the model.

**Companion anchor:** *The Shape of Computation*, Ch. 22, “Data and Query Models,” and Ch. 20, “Consistency, Time, and Replication.”

**Python and other languages:** Python with SQLAlchemy and PostgreSQL; SQL for the queries.

**Word target:** 9,000.

#### Chapter 8 — APIs and Integration

**File:** `body/02-part/04-chapter-8.md`

**Guiding question:** How do we connect systems without coupling their failures?

**Provisional claim:** An API is a contract with a lifecycle. Versioning, idempotency, explicit failure semantics, and backward compatibility matter more than protocol fashion.

**Coverage:** REST, gRPC, and event-driven integration; contracts; versioning; idempotency; retries; backward and forward compatibility; OpenAPI; a FastAPI service and a consumer.

**Exclusions / companion boundary:** distributed consistency and consensus are the companion’s Chs. 19–20. This chapter designs the contract and the client behavior.

**Companion anchor:** *The Shape of Computation*, Ch. 20, “Consistency, Time, and Replication.”

**Python and other languages:** Python/FastAPI; a TypeScript client; protobuf for the gRPC contrast.

**Word target:** 9,000.

### 4.3 Part 3 — Construction and Verification

**Directory:** `body/03-part/`

**Purpose.** Cover the daily work of turning a design into code that can be trusted and changed: code quality, testing, static assurance, and debugging.

**Chapters:** 9–12.

**Part argument:** Construction is not typing. It is the disciplined production of evidence: readable code, tests at the right level, static checks that catch what tests miss, and diagnosis that finds causes rather than symptoms.

**Part introduction:** `body/03-part/00-part-introduction.md`. States the part’s question, explains why “it compiles” is not evidence, and previews the route from code quality to debugging. **Word target:** 1,000.

**Part conclusion:** `body/03-part/05-part-conclusion.md`. Harvests the part’s claims and bridges to reliability. **Word target:** 500.

**Hand-off:** Part 4 asks how to keep the system safe, fast, and responsible once it is running.

#### Chapter 9 — Code That Lasts

**File:** `body/03-part/01-chapter-9.md`

**Guiding question:** What makes code easy to change rather than merely correct?

**Provisional claim:** Readability, naming, small units, explicit invariants, and disciplined error handling are engineering investments that reduce future change cost. Correctness without changeability is a temporary victory.

**Coverage:** naming; complexity; error handling; invariants; Pythonic idioms; style automation; refactoring; a messy function rewritten in small, tested steps.

**Exclusions / companion boundary:** program semantics and type theory are the companion’s Chs. 5 and 7. This chapter improves code; it does not define meaning.

**Companion anchor:** *The Shape of Computation*, Ch. 5, “The Semantics of Programs,” and Ch. 11, “Algorithm Design Paradigms.”

**Python and other languages:** Python with `ruff`, `black`, and `mypy`; a small Rust or Go example for explicit error handling.

**Word target:** 9,000.

#### Chapter 10 — Testing Strategy

**File:** `body/03-part/02-chapter-10.md`

**Guiding question:** How much testing is enough, and at which level?

**Provisional claim:** Tests are evidence, not proof. A portfolio of unit, integration, contract, property-based, and end-to-end tests balances feedback speed against confidence, and every level has a characteristic blind spot.

**Coverage:** the test pyramid and its critiques; unit and integration tests; contract tests; property-based testing; fuzzing; test doubles; coverage limits; flaky tests; a `pytest` and Hypothesis example.

**Exclusions / companion boundary:** verification and proof are the companion’s Ch. 8. This chapter chooses a testing portfolio; it does not compare formal assurance methods.

**Companion anchor:** *The Shape of Computation*, Ch. 8, “Verification and Proof.”

**Python and other languages:** Python `pytest`, `coverage`, and Hypothesis; a small property-based test.

**Word target:** 9,000.

#### Chapter 11 — Static Assurance and Review

**File:** `body/03-part/03-chapter-11.md`

**Guiding question:** What can tools and reviewers catch before the code runs?

**Provisional claim:** Types, linters, analyzers, and review are complementary approximations. Each catches a different class of defect and creates a different kind of false confidence.

**Coverage:** static typing with `mypy` and `pyright`; linting with `ruff`; code review; dependency analysis; mutation testing; formal tools in practice; a review checklist that earns its place.

**Exclusions / companion boundary:** undecidability and type soundness are the companion’s Chs. 4 and 7. This chapter chooses tools and a review process within those limits.

**Companion anchor:** *The Shape of Computation*, Ch. 4, “Computability and Undecidability,” and Ch. 7, “Types and Type Systems.”

**Python and other languages:** Python `mypy`, `pyright`, and `ruff`; a small mutation-testing example.

**Word target:** 9,000.

#### Chapter 12 — Debugging and Diagnosis

**File:** `body/03-part/04-chapter-12.md`

**Guiding question:** How do we find the cause of a failure instead of guessing?

**Provisional claim:** Debugging is hypothesis-driven investigation. Reproduction, observation, bisection, and instrumentation turn a symptom into a testable cause.

**Coverage:** scientific debugging; minimal reproductions; `git bisect`; debuggers; profilers; logs and traces; postmortems; a production-like bug diagnosed step by step.

**Exclusions / companion boundary:** machine models and performance theory are the companion’s Ch. 23; incident response is this book’s Ch. 20. This chapter diagnoses a defect; it does not run an incident.

**Companion anchor:** *The Shape of Computation*, Ch. 23, “Machines and Performance Models.”

**Python and other languages:** Python `pdb`, `py-spy`, and `logging`; a shell example for process inspection.

**Word target:** 9,000.

### 4.4 Part 4 — Reliability, Security, and Performance

**Directory:** `body/04-part/`

**Purpose.** Cover the qualities that determine whether a system can be trusted in operation: failure behavior, speed, security, privacy, and responsible use.

**Chapters:** 13–16.

**Part argument:** Reliability, performance, security, and privacy are not features added at the end. They are properties of the system’s design, measured against a workload, a threat model, and a set of obligations.

**Part introduction:** `body/04-part/00-part-introduction.md`. States the part’s question, explains why “it works” is not a quality claim, and previews the route from failure to responsibility. **Word target:** 1,000.

**Part conclusion:** `body/04-part/05-part-conclusion.md`. Harvests the part’s claims and bridges to delivery. **Word target:** 500.

**Hand-off:** Part 5 asks how to deliver and operate the system without losing the qualities established here.

#### Chapter 13 — Designing for Failure

**File:** `body/04-part/01-chapter-13.md`

**Guiding question:** How should a system behave when its dependencies fail?

**Provisional claim:** Failure is normal. Timeouts, retries with backoff, circuit breakers, bulkheads, idempotency, and graceful degradation are design decisions, not emergency patches.

**Coverage:** failure modes; timeouts; retries and backoff; circuit breakers; bulkheads; graceful degradation; idempotency; chaos engineering; a small Python service with a failing dependency.

**Exclusions / companion boundary:** distributed impossibility and consistency theory are the companion’s Chs. 19–20. This chapter designs a response; it does not prove what is impossible.

**Companion anchor:** *The Shape of Computation*, Ch. 17, “Concurrency and Its Semantics,” and Ch. 19, “Distributed Computing Theory.”

**Python and other languages:** Python with `httpx` and a retry library; a fault-injection test.

**Word target:** 9,000.

#### Chapter 14 — Performance Engineering

**File:** `body/04-part/02-chapter-14.md`

**Guiding question:** How do we make software faster without making it worse?

**Provisional claim:** Performance work starts with a workload, a measurement, and a budget. Profiling and benchmarking identify the bottleneck before optimization changes the design.

**Coverage:** latency and throughput; workload modeling; profiling; benchmarking; caching; database performance; capacity planning; performance budgets; a slow Python endpoint improved by measurement.

**Exclusions / companion boundary:** complexity theory and machine models are the companion’s Chs. 9 and 23. This chapter measures and tunes a real system; it does not derive asymptotic bounds.

**Companion anchor:** *The Shape of Computation*, Ch. 9, “Measuring Computation,” and Ch. 23, “Machines and Performance Models.”

**Python and other languages:** Python `cProfile`, `py-spy`, and `pytest-benchmark`; SQL query plans; a C extension only if the measurement justifies it.

**Word target:** 9,000.

#### Chapter 15 — Security Engineering

**File:** `body/04-part/03-chapter-15.md`

**Guiding question:** How do we design software that resists realistic attacks?

**Provisional claim:** Security is a property of a system under a threat model. Authentication, authorization, secrets management, dependency hygiene, and secure defaults reduce risk more reliably than bolt-on tools.

**Coverage:** threat modeling with STRIDE; authentication and authorization; session management; secrets; OWASP risks; dependency and supply-chain security; vulnerability management; a threat model for a Python web service.

**Exclusions / companion boundary:** cryptographic definitions and proofs are the companion’s Ch. 15. This chapter applies security engineering; it does not invent or certify cryptography.

**Companion anchor:** *The Shape of Computation*, Ch. 15, “Foundations of Cryptography.”

**Python and other languages:** Python with a standard auth library; an OWASP example; no production secrets in the repository.

**Word target:** 9,000.

#### Chapter 16 — Privacy, Safety, and Responsible Software

**File:** `body/04-part/04-chapter-16.md`

**Guiding question:** What responsibilities come with collecting data and deploying automated decisions?

**Provisional claim:** Privacy, accessibility, safety, and fairness are engineering requirements with legal and ethical consequences. They must be designed and tested, not asserted in a policy.

**Coverage:** data protection principles; data minimization; consent and retention; accessibility (WCAG); AI governance and disclosure; risk assessment; regulation; a data-flow review for a feature.

**Exclusions / companion boundary:** learning theory and statistical guarantees are the companion’s Ch. 16. This chapter governs a product; it does not derive a generalization bound.

**Companion anchor:** *The Shape of Computation*, Ch. 16, “Computational Learning Theory.”

**Python and other languages:** Python for a data-minimization check; HTML/ARIA examples for accessibility.

**Word target:** 9,000.

### 4.5 Part 5 — Delivery and Operations

**Directory:** `body/05-part/`

**Purpose.** Cover the path from commit to production and the practices that keep a running system observable and recoverable: builds, CI/CD, deployment, and incident response.

**Chapters:** 17–20.

**Part argument:** Delivery is a feedback system. Reproducible builds, automated gates, small batches, progressive rollout, and observability determine how quickly a team can learn and how safely it can recover.

**Part introduction:** `body/05-part/00-part-introduction.md`. States the part’s question, explains why deployment is a design problem, and previews the route from builds to incidents. **Word target:** 1,000.

**Part conclusion:** `body/05-part/05-part-conclusion.md`. Harvests the part’s claims and bridges to evolution. **Word target:** 500.

**Hand-off:** Part 6 asks how to keep the system and the team healthy over years.

#### Chapter 17 — Builds, Packages, and Environments

**File:** `body/05-part/01-chapter-17.md`

**Guiding question:** How do we make a build reproducible and a dependency update safe?

**Provisional claim:** Reproducibility is a property of pinned inputs, isolated environments, and recorded provenance. Without it, “it works on my machine” is the only guarantee.

**Coverage:** Python packaging with `pyproject.toml`; `uv` and `pip`; lockfiles; virtual environments; containers; SBOMs; supply-chain provenance; reproducible builds; a small project packaged and rebuilt.

**Exclusions / companion boundary:** compiler implementation and language semantics are the companion’s Ch. 21. This chapter ships an artifact; it does not build a compiler.

**Companion anchor:** *The Shape of Computation*, Ch. 21, “Programming Language Implementation.”

**Python and other languages:** Python `pyproject.toml`, `uv`, Docker; a shell script for the build.

**Word target:** 9,000.

#### Chapter 18 — Continuous Integration and Delivery

**File:** `body/05-part/02-chapter-18.md`

**Guiding question:** How do we shorten the path from commit to production without losing control?

**Provisional claim:** CI/CD is a feedback system. Small batches, automated gates, trunk-based development, and progressive delivery reduce risk by reducing batch size and time to evidence.

**Coverage:** pipeline stages; test and quality gates; trunk-based development; feature flags; canary and blue-green deployment; rollback; a GitHub Actions pipeline.

**Exclusions / companion boundary:** verification theory is the companion’s Ch. 8. This chapter automates a delivery process; it does not prove the correctness of the gates.

**Companion anchor:** *The Shape of Computation*, Ch. 8, “Verification and Proof.”

**Python and other languages:** Python project with GitHub Actions; YAML pipeline; a feature-flag example.

**Word target:** 9,000.

#### Chapter 19 — Deployment and Infrastructure

**File:** `body/05-part/03-chapter-19.md`

**Guiding question:** How do we run software reliably on infrastructure we do not fully control?

**Provisional claim:** Infrastructure is code and configuration under version control. Environments, secrets, migrations, and rollback plans determine whether deployment is repeatable and whether recovery is possible.

**Coverage:** infrastructure as code; containers and orchestration; configuration; secrets; environments; database migrations in production; cloud and on-premises tradeoffs; a deployment plan and rollback.

**Exclusions / companion boundary:** distributed theory and consistency are the companion’s Chs. 19–20. This chapter operates infrastructure; it does not prove a consensus protocol.

**Companion anchor:** *The Shape of Computation*, Ch. 19, “Distributed Computing Theory,” and Ch. 20, “Consistency, Time, and Replication.”

**Python and other languages:** Terraform or Pulumi; Docker; SQL migration; shell.

**Word target:** 9,000.

#### Chapter 20 — Observability and Incident Response

**File:** `body/05-part/04-chapter-20.md`

**Guiding question:** How do we know what a production system is doing, and what do we do when it fails?

**Provisional claim:** Observability is the ability to ask new questions of a system. Logs, metrics, traces, SLOs, and incident practice turn production behavior into evidence and recovery into a repeatable process.

**Coverage:** logs, metrics, and traces; OpenTelemetry; SLOs and error budgets; alerting; on-call; incident command; postmortems; a small incident timeline and review.

**Exclusions / companion boundary:** process calculi and concurrent verification are the companion’s Ch. 18; consistency theory is its Ch. 20. This chapter observes and responds to a running system.

**Companion anchor:** *The Shape of Computation*, Ch. 18, “Process Calculi and Concurrent Verification,” and Ch. 20, “Consistency, Time, and Replication.”

**Python and other languages:** Python with OpenTelemetry; Prometheus query examples; a postmortem template.

**Word target:** 9,000.

### 4.6 Part 6 — Evolution and Professional Practice

**Directory:** `body/06-part/`

**Purpose.** Cover the long life of software and the professional obligations that come with it: maintenance, documentation, teams, and judgment.

**Chapters:** 21–24.

**Part argument:** Software is mostly maintained, not greenfield. The ability to change a system depends on its code, its documentation, its team boundaries, and the judgment of the people responsible for it.

**Part introduction:** `body/06-part/00-part-introduction.md`. States the part’s question, explains why maintenance is the default state, and previews the route from legacy systems to professional responsibility. **Word target:** 1,000.

**Part conclusion:** `body/06-part/05-part-conclusion.md`. Harvests the book’s claims, states what practice can and cannot settle, and closes without a bridge to a sequel. **Word target:** 500.

**Hand-off:** The book ends with the reader’s own practice; the companion volume supplies the theory behind it.

#### Chapter 21 — Maintenance and Legacy Systems

**File:** `body/06-part/01-chapter-21.md`

**Guiding question:** How do we change software that we did not write and cannot stop running?

**Provisional claim:** Maintenance is the dominant cost of software. Refactoring, characterization tests, the strangler-fig pattern, and deprecation make change possible without a rewrite.

**Coverage:** technical debt; refactoring; legacy code; characterization tests; strangler fig; deprecation; migration; a legacy Python module modernized incrementally.

**Exclusions / companion boundary:** semantics and verification theory are the companion’s Chs. 5 and 8. This chapter changes a system safely; it does not prove a semantic equivalence.

**Companion anchor:** *The Shape of Computation*, Ch. 5, “The Semantics of Programs,” and Ch. 8, “Verification and Proof.”

**Python and other languages:** Python with `pytest` characterization tests; a shell or SQL migration.

**Word target:** 9,000.

#### Chapter 22 — Documentation and Knowledge

**File:** `body/06-part/02-chapter-22.md`

**Guiding question:** What documentation does a team actually need, and how does it stay true?

**Provisional claim:** Documentation is part of the system. Docs-as-code, architecture decision records, runbooks, and onboarding paths preserve decisions and reduce bus factor.

**Coverage:** READMEs; architecture decision records; runbooks; API docs; diagrams; onboarding; docs-as-code; documentation review; a small documentation set for the running example.

**Exclusions / companion boundary:** formal specification is the companion’s Ch. 6. This chapter documents decisions and operations; it does not formalize a contract.

**Companion anchor:** *The Shape of Computation*, Ch. 6, “Logic and Specification.”

**Python and other languages:** Markdown, MkDocs or Sphinx, and a docs-as-code pipeline.

**Word target:** 9,000.

#### Chapter 23 — Teams, Process, and Organization

**File:** `body/06-part/03-chapter-23.md`

**Guiding question:** How do team structure and process shape the software that gets built?

**Provisional claim:** Conway’s law is a design constraint. Team boundaries, flow, and communication paths influence architecture and delivery more than any single methodology.

**Coverage:** Agile and Lean; Scrum and Kanban; flow; team topologies; Conway’s law; code-review culture; distributed teams; a team-interaction design for the running example.

**Exclusions / companion boundary:** no direct theoretical counterpart. The nearest material is the companion’s Ch. 19 on coordination under failure, but the analogy is limited and is not used as evidence.

**Companion anchor:** No direct counterpart; this chapter is intentionally practice-only. The companion’s Ch. 19 is not a model of team behavior.

**Python and other languages:** no code required; a team-interaction diagram.

**Word target:** 9,000.

#### Chapter 24 — The Professional Engineer

**File:** `body/06-part/04-chapter-24.md`

**Guiding question:** What does it mean to act as a professional engineer rather than a tool user?

**Provisional claim:** Professionalism is the disciplined use of judgment under uncertainty, with responsibility for safety, honesty, mentorship, and the long-term health of the systems and people affected.

**Coverage:** judgment; ethics; licensing and professional bodies; open source and licensing; mentorship; career development; continuous learning; AI assistance and disclosure; a personal practice plan.

**Exclusions / companion boundary:** open problems in computation are the companion’s Ch. 24. This chapter addresses conduct and responsibility; it does not forecast technology.

**Companion anchor:** *The Shape of Computation*, Ch. 24, “Frontiers of Computation.”

**Python and other languages:** none required; a licensing checklist for dependencies.

**Word target:** 9,000.

### 4.7 Stage 1 chapter-entry protocol

Stage 1 turns each brief above into a complete chapter entry. Keep the fields already present and add the following, in this order:

1. **Planned sections.** Four to seven numbered sections, each with a claim and the evidence or worked example it will use.
2. **Opening.** A concrete reader problem, documented case, or tested result that makes the question urgent; label a composite if one is used.
3. **Framing.** The system, language, version, environment, and scope the chapter assumes.
4. **Roadmap.** A paragraph that matches the final numbered sections.
5. **Feature box.** A 150–250-word code walkthrough or architecture decision, led by **The code.** or **The tradeoff.**.
6. **Debate.** A real engineering disagreement with four subsections: what is settled, what is open, the lesson, and the map of positions.
7. **Implications.** What follows for practice, safety, or policy, supported by the chapter.
8. **Worked example.** A complete case with inputs, steps, output, a mistake, and its correction.
9. **Action checklist.** Five to ten testable actions, verb first, one action per item.
10. **Exercises.** Ten to twenty field exercises, graded from routine to open-ended, including implementation, debugging, analysis, and test-design tasks.
11. **Further reading.** A selective, annotated, version-aware list.
12. **Visuals and tables.** Registered IDs and display numbers, or “none.” A checklist is a list, not a table.
13. **Backward connection and next-unit hand-off.** Match the actual preceding close and the next opening.
14. **Companion anchor and do-not-duplicate note.** Keep the boundary in §1.7 explicit.

Do not add a section that belongs to the companion. If the chapter needs a theoretical result, cite the companion chapter by title and number in one sentence; do not import the derivation. Do not create manuscript files during Stage 1; the outline remains the plan.

### 4.8 Coverage audit

The chapter grid covers practical software engineering without duplicating the companion:

- **Engineering frame:** Chs. 1–4.
- **Design and architecture:** Chs. 5–8.
- **Construction and verification:** Chs. 9–12.
- **Reliability, security, performance, responsibility:** Chs. 13–16.
- **Delivery and operations:** Chs. 17–20.
- **Evolution and professional practice:** Chs. 21–24.

The companion covers models of computation, computability, semantics, types, verification theory, complexity, information, cryptography, learning theory, concurrency and distributed theory, language implementation, data/query theory, and machine models. If Stage 1 proposes a chapter on any of those topics, it belongs in the companion unless the chapter is explicitly about applying the result in practice.

---

## 5. Back Matter

Back matter contains four appendices, a glossary, and a further-reading guide. Appendices are lettered; the glossary and further-reading guide are named back matter. There is no index.

### 5.1 Appendix A — Engineering Templates and Checklists

**File:** `back/00-appendix-a.md`

**Purpose.** Give the reader a compact set of reusable artifacts that implement the book’s methods without retyping them from the chapters.

**Contents:**

- A requirements brief and acceptance-criteria template.
- An architecture decision record.
- A test plan and a test-review checklist.
- A threat-model worksheet.
- A release checklist and a rollback plan.
- A runbook and an incident-review template.

**Sizing key:** `generic` (12 pages, 6,000 words).

**Data/visual dependencies:** none. Templates are text, not screenshots.

**Word target:** 6,000.

### 5.2 Appendix B — Selected Exercise Solutions

**File:** `back/01-appendix-b.md`

**Purpose.** Provide worked solutions for selected exercises from every chapter. The appendix is an answer key for self-study, not a complete solution manual.

**Contents:**

- A note on the answer-key policy: selected solutions, not all exercises.
- Worked solutions grouped by chapter, with the exercise number and the reasoning.
- Tested Python code and the environment for code-based solutions.
- A short rubric for open-ended practice tasks.

**Sizing key:** `exercises` (12 pages, 6,000 words).

**Data/visual dependencies:** none.

**Word target:** 6,000.

### 5.3 Appendix C — Worked Case Study: From Requirements to Operations

**File:** `back/02-appendix-c.md`

**Purpose.** Integrate the book’s practices in one complete case: a small Python service carried from a fuzzy request to a running, observable system.

**Contents:**

- The request and the discovery notes.
- The requirements brief and acceptance criteria.
- The architecture and data design.
- The test strategy and CI pipeline.
- The deployment plan and rollback.
- The observability plan, a simulated incident, and the retrospective.
- What would change at ten times the scale.

**Sizing key:** `generic` (16 pages, 8,000 words).

**Data/visual dependencies:** none external. All code and configuration are authored for the book and tested in the stated environment.

**Word target:** 8,000.

### 5.4 Appendix D — Toolchain and Environment Guide

**File:** `back/03-appendix-d.md`

**Purpose.** Record the tools, versions, and commands used in the book so a reader can reproduce the examples without guessing.

**Contents:**

- Python version and environment management.
- Packaging and dependency tools.
- Test, lint, and type-check commands.
- Container and CI examples.
- Observability and database versions.
- A table of tool, version, purpose, and chapter.

**Sizing key:** `methodology` (8 pages, 4,000 words).

**Data/visual dependencies:** none. A version table with source lines; no external dataset.

**Word target:** 4,000.

### 5.5 Glossary

**File:** `back/04-glossary.md`

**Purpose.** Define the book’s specialized terms in a reader-facing reference. The glossary is named back matter, not an appendix.

**Contents:**

- A table of terms with a definition, the chapter where the term is introduced, and a related term where useful.
- A note on terms that different teams use differently.

**Sizing key:** `glossary` (6 pages, 3,000 words).

**Data/visual dependencies:** none.

**Word target:** 3,000.

### 5.6 Further Reading

**File:** `back/05-further-reading.md`

**Purpose.** Provide a selective, annotated guide to the works a reader should consult next. It is a reader’s guide, not a second citation list; claim citations stay in each chapter’s combined notes.

**Contents:**

- Foundational works on software engineering, design, testing, delivery, security, and organizations.
- Standards and specifications that reward direct reading.
- A short note on each work’s value and limits.
- A version or edition for every entry.

**Sizing key:** `further-reading` (6 pages, 3,000 words).

**Data/visual dependencies:** none.

**Word target:** 3,000.

### 5.7 Index decision

**Decision:** no index. The book is argument-led and reflowable; the table of contents, search, and the glossary are sufficient. No `back/NN-index.md` is planned.

---

## 6. Tables and Data

The table program is provisional. Stage 1 assigns display numbers, captions, and owners; Stage 5 creates a `data/<owner>/` record for any table that presents measured values. A table that summarizes the book’s own methods still needs a caption and a source line, but it does not need an external dataset.

| Candidate table | Owner | Claim | Data dependency |
|---|---|---|---|
| **Requirements artifacts** | Ch. 2 | Different requirement artifacts answer different questions. | None; summary of the chapter. |
| **Measurement frameworks** | Ch. 4 | A metric is useful only when tied to a decision. | None; summary; external series would need a data record. |
| **Coupling and cohesion** | Ch. 5 | Boundary quality can be assessed by stated symptoms. | None; summary of the chapter. |
| **Quality-attribute scenarios** | Ch. 6 | Architecture tradeoffs become testable when expressed as scenarios. | None; summary of the chapter. |
| **Failure patterns** | Ch. 13 | Each failure response has a cost and a failure mode. | None; summary of the chapter. |
| **Threat-model worksheet** | Ch. 15 | A threat model organizes assets, adversaries, and controls. | None; template. |
| **CI/CD gates** | Ch. 18 | Each gate buys evidence at a cost in latency. | None; summary of the chapter. |
| **Toolchain matrix** | Appendix D | The book’s examples share a reproducible tool set. | None; version table with source lines. |

No external dataset is planned at Stage 0. If a chapter needs a table of survey results, incident data, or benchmark measurements, it must have a data record, a verified source, and a caption with a source line before the table is drafted.

---

## 7. Visuals

No interior visual is registered or promised at Stage 0. [`visuals.md`](visuals.md) contains the empty register and the production rules.

**Candidate figures for Stage 1** (not promises):

- The engineering feedback loop from requirement to operation (Ch. 1).
- A requirements-to-acceptance-criteria trace (Ch. 2).
- A module and dependency diagram (Ch. 5).
- A C4-style architecture boundary diagram (Ch. 6).
- A deployment pipeline with gates and rollback (Ch. 18).
- An incident timeline with detection, mitigation, and recovery (Ch. 20).
- A threat-model boundary diagram (Ch. 15).
- A team-interaction and Conway’s-law diagram (Ch. 23).

Each candidate must pass the six-question test in [`docs/visuals.md`](docs/visuals.md) before it is promised. The visual program is deliberately small: a few diagrams that carry a decision, not a gallery. Every promised visual needs a register row, a caption, alt text, a source line, and a rights basis. No AI-generated diagram is presented as verified evidence.

---

## 8. Length and Budget

**Measure:** 500 words per text page (body words only), the template’s calibrated default for a 10.5–11 pt serif on US Letter with the project’s PDF stylesheet. Recheck the measure after layout changes. Text pages are a planning allowance, not a PDF page count: each line is `ceil(body words ÷ 500)`, and the total adds the fixed front/back allowance. Images, captions, and combined note lists are outside the measure.

**Assumptions:** 24 chapters at 9,000 words (18 pages) each; six parts with a 1,000-word introduction and a 500-word conclusion per part; a 10,000-word Introduction; four appendices totaling 48 pages; a glossary and further-reading guide totaling 12 pages; 10 pages of generated front/back matter. The estimator was run with:

```text
python3 tools/estimate_book.py --chapters 24 --parts 6 \
  --appendices "generic:12,exercises:12,generic:16,methodology:8" \
  --back-matter "glossary,further-reading" --markdown
```

| Component | Words | Text pages | Notes |
|---|---:|---:|---|
| Introduction | 10,000 | 20 | Sizing estimate. |
| Part introductions | 6,000 | 12 | 6 parts × 2 pages. |
| Part conclusions | 3,000 | 6 | 6 parts × 1 page. |
| Chapters | 216,000 | 432 | 24 chapters × 18 pages. |
| Appendices | 24,000 | 48 | A templates (12), B exercises (12), C case study (16), D methodology (8). |
| Back matter | 6,000 | 12 | Glossary (6), further reading (6). |
| Front/back matter | — | 10 | Fixed allowance; generated pages. |
| **Total** | **265,000** | **540** | Text pages exclude notes, images, and captions. |

**Interpretation.** This is a planning allowance, not a promise. The measured PDF will be longer once notes, code listings, tables, and figures are set. The worked case study in Appendix C is integration material and is budgeted as text, not as a second copy of the chapters. The chapter target is a drafting target, not a quota; reallocate space rather than padding or cutting evidence. Until the manuscript is seeded, `make budget` will report empty-aggregate warnings because no files exist to compare; that is a Stage 2 issue, not a sizing failure.

**Stage 1 instruction.** If the chapter count, part count, appendix set, or back-matter set changes, rerun the estimator and update this table, the structure table, `status.md`, and the manifest together. Do not keep two budget versions.

---

## 9. Conventions and Terminology

### 9.1 Book conventions

- **Date order:** American, for example “November 30, 2026.”
- **Number style:** spell out one through nine in prose; use figures for 10 and above and in tables.
- **Quotation style:** curly quotation marks and apostrophes; em dashes with spaces; en dashes for ranges; the ellipsis character.
- **Note keys:** `intro-`, `partNN-`, `chNN-`, `app-a-`, `app-b-`, `app-c-`, `app-d-`, `glossary-`, `further-reading-`, followed by a descriptive phrase. No numeric keys.
- **Cross-references:** “Part 3”; “Ch. 9, §2”; “App. C, Table 2”; no space after §. Cross-book references name the companion chapter by title and number, never a page.
- **Index:** no index, as recorded in §5.7.
- **Exercises:** 10–20 per chapter, graded from routine to open-ended; include implementation, debugging, analysis, and test-design tasks. Selected solutions are in Appendix B; every code answer is tested in the stated environment.
- **Code:** Python 3.12 or later unless a listing states otherwise. Fenced blocks with a language tag; short lines; tested listings; no secrets or personal data; pseudocode labeled as pseudocode.
- **Case studies:** label a composite; state the selection criteria; do not present one team’s experience as a general law. Incident data is anonymized and cited.
- **Version-sensitive claims:** name the tool, library, and version. “CI” or “Docker” without a version is not a reproducible claim.
- **Companion references:** use the companion’s chapter title and number; do not link to a page or assume the reader owns both volumes at once.
- **Research cutoff:** November 30, 2026. Later changes are historical claims.
- **AI disclosure:** disclose AI-assisted text or code as required by KDP; verify every generated claim and listing independently.

### 9.2 Terms

| Term | Meaning in this book |
|---|---|
| **Software engineering** | The discipline of making and sustaining decisions about software under uncertainty, with responsibility for the result. |
| **Requirement** | A statement of a need, constraint, or quality that the software must satisfy, with its assumptions. |
| **Architecture** | The set of design decisions that are expensive to change. |
| **Quality attribute** | A measurable property such as latency, availability, security, or modifiability. |
| **Technical debt** | A design or code choice that makes future change more expensive, whether or not it was deliberate. |
| **Idempotency** | The property that repeating an operation has the same effect as performing it once. |
| **SLO** | A service-level objective: a target for a measurable reliability or performance property. |
| **Observability** | The ability to ask new questions of a running system from its outputs. |
| **Deployment** | The process of making a version of software available in an environment. |
| **Rollback** | A planned return to a previous version or configuration after a failed change. |

### 9.3 Genre document

**Genre:** `computing`, [`docs/genres/computing.md`](docs/genres/computing.md).

**Required modules:** title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. Visuals and tables are recommended. The book uses the full set and adds a worked example and an action checklist to each chapter. There are no module exceptions.

The practical emphasis changes the evidence: documented practice, tested examples, incident reports, and versioned tools carry more weight than proofs or formal derivations. The genre’s demand for reproducible code and stated versions still applies.

### 9.4 Book-wide decisions

| Decision | This book | Notes |
|---|---|---|
| **Genre document** | `docs/genres/computing.md` | Full computing module set plus practical modules; no exceptions. |
| **Index** | No index | Argument-led book; TOC, search, and glossary suffice. |
| **Exercises and answer key** | 10–20 per chapter; selected solutions in Appendix B | Every code answer tested; open-ended answers get a rubric. |
| **Translation policy** | Quote in English; give the original in a note when meaning depends on it | Applies to non-English sources and standards. |
| **Calendar policy** | Gregorian | Dates in the text use the Gregorian calendar. |
| **Unit policy** | SI units; binary prefixes for memory; latency and throughput units defined at first use | Tables state the unit in the column header. |
| **Advice boundary** | No legal, financial, medical, or security-certification advice | The book gives engineering practice, not professional certification. |
| **Human-subject review** | Not required | No interviews or human-subjects research are planned; incident material is anonymized. |
| **Legal review** | Not required at Stage 0 | Revisit if a case study names a real organization or incident. |
| **Content notes** | None | No disturbing material is planned. |
| **Research cutoff** | November 30, 2026 | Later changes are historical. |
| **AI assistance** | Disclose as required; verify all code and claims | Applies to text and figures. |
| **Companion volume** | *The Shape of Computation* | Boundary and topic ledger in §1.7. |

### 9.5 Stage 1 planning protocol

1. **Expand every chapter entry** using §4.7. Do not leave a field blank; write “none” only when the module is genuinely not used.
2. **Keep the six-part, 24-chapter structure** unless a coverage audit shows a real gap or duplication. If the count changes, rerun the estimator and update §2, §8, §10, and `status.md` in the same change.
3. **Write the companion anchor and do-not-duplicate note** for every chapter. Read the companion outline’s chapter grid before sealing the plan.
4. **Assign sections and evidence** at the level of decisions, not topics. Each numbered section should have a claim, a worked case or documented practice, and a consequence.
5. **Plan the worked example, checklist, exercises, and answer key** with the chapter. Do not add them after drafting as an afterthought.
6. **Register visuals before promising them.** Apply the six-question test; add the row to `visuals.md`; update §7 and the chapter entry.
7. **Number tables and decide data records.** A table with measured values needs a `data/<owner>/` record; a method table needs a caption and source line.
8. **Reconcile the budget.** Use the estimator, not a hand sum; paste the aggregate table and keep one version.
9. **Freeze file names and note prefixes.** Do not rename a file later to repair a citation.
10. **Stop at the plan.** Stage 1 does not create manuscript files, draft prose, or produce assets.

---

## 10. Manuscript Manifest

The manifest is the complete Stage 2 target. Paths are shown as code until the files are seeded; Stage 2 converts each path to a link and adds the file to `status.md`. File names use a sequential two-digit prefix inside each directory; chapter numbers are global and need not match the local prefix.

| File | Unit | Notes |
|---|---|---|
| `front/00-introduction.md` | Introduction | 10,000 words; no preface. |
| `body/01-part/00-part-introduction.md` | Part 1 Introduction | 1,000 words. |
| `body/01-part/01-chapter-1.md` | Chapter 1 | From Program to Product. |
| `body/01-part/02-chapter-2.md` | Chapter 2 | Requirements and Discovery. |
| `body/01-part/03-chapter-3.md` | Chapter 3 | Planning and Estimation Under Uncertainty. |
| `body/01-part/04-chapter-4.md` | Chapter 4 | Measurement and Evidence. |
| `body/01-part/05-part-conclusion.md` | Part 1 Conclusion | 500 words. |
| `body/02-part/00-part-introduction.md` | Part 2 Introduction | 1,000 words. |
| `body/02-part/01-chapter-5.md` | Chapter 5 | Modular Design. |
| `body/02-part/02-chapter-6.md` | Chapter 6 | Architecture and Quality Attributes. |
| `body/02-part/03-chapter-7.md` | Chapter 7 | Data and State. |
| `body/02-part/04-chapter-8.md` | Chapter 8 | APIs and Integration. |
| `body/02-part/05-part-conclusion.md` | Part 2 Conclusion | 500 words. |
| `body/03-part/00-part-introduction.md` | Part 3 Introduction | 1,000 words. |
| `body/03-part/01-chapter-9.md` | Chapter 9 | Code That Lasts. |
| `body/03-part/02-chapter-10.md` | Chapter 10 | Testing Strategy. |
| `body/03-part/03-chapter-11.md` | Chapter 11 | Static Assurance and Review. |
| `body/03-part/04-chapter-12.md` | Chapter 12 | Debugging and Diagnosis. |
| `body/03-part/05-part-conclusion.md` | Part 3 Conclusion | 500 words. |
| `body/04-part/00-part-introduction.md` | Part 4 Introduction | 1,000 words. |
| `body/04-part/01-chapter-13.md` | Chapter 13 | Designing for Failure. |
| `body/04-part/02-chapter-14.md` | Chapter 14 | Performance Engineering. |
| `body/04-part/03-chapter-15.md` | Chapter 15 | Security Engineering. |
| `body/04-part/04-chapter-16.md` | Chapter 16 | Privacy, Safety, and Responsible Software. |
| `body/04-part/05-part-conclusion.md` | Part 4 Conclusion | 500 words. |
| `body/05-part/00-part-introduction.md` | Part 5 Introduction | 1,000 words. |
| `body/05-part/01-chapter-17.md` | Chapter 17 | Builds, Packages, and Environments. |
| `body/05-part/02-chapter-18.md` | Chapter 18 | Continuous Integration and Delivery. |
| `body/05-part/03-chapter-19.md` | Chapter 19 | Deployment and Infrastructure. |
| `body/05-part/04-chapter-20.md` | Chapter 20 | Observability and Incident Response. |
| `body/05-part/05-part-conclusion.md` | Part 5 Conclusion | 500 words. |
| `body/06-part/00-part-introduction.md` | Part 6 Introduction | 1,000 words. |
| `body/06-part/01-chapter-21.md` | Chapter 21 | Maintenance and Legacy Systems. |
| `body/06-part/02-chapter-22.md` | Chapter 22 | Documentation and Knowledge. |
| `body/06-part/03-chapter-23.md` | Chapter 23 | Teams, Process, and Organization. |
| `body/06-part/04-chapter-24.md` | Chapter 24 | The Professional Engineer. |
| `body/06-part/05-part-conclusion.md` | Part 6 Conclusion | 500 words; closes the book. |
| `back/00-appendix-a.md` | Appendix A | Engineering Templates and Checklists. |
| `back/01-appendix-b.md` | Appendix B | Selected Exercise Solutions. |
| `back/02-appendix-c.md` | Appendix C | Worked Case Study. |
| `back/03-appendix-d.md` | Appendix D | Toolchain and Environment Guide. |
| `back/04-glossary.md` | Glossary | Named back matter. |
| `back/05-further-reading.md` | Further Reading | Named back matter; no index. |

**Stage 2 instruction.** Create the files in this order, copy each chapter’s outline entry into its file, add the architecture headings, and add one row per file to `status.md` with status `seeded`. Do not rename a file to repair a citation; repair the citation. Do not add a preface or index without updating this outline, `status.md`, and the budget.

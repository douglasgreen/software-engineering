# The Craft of Software Engineering — Book Outline

**Status:** Stage 2 complete. The title, author, genre, part structure, chapter grid, back matter, visual program, table register, and budget are fixed. Every chapter entry includes a Stage 1 plan: numbered sections, opening, feature box, debate, worked example, action checklist, visuals and tables, exercises, further reading, and connections. All 43 manuscript files are seeded and pass `make check --strict`; they are not researched or drafted. Stage 3 begins research.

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
6. **Anchors are pointers, not a symmetric index.** A chapter names the companion chapter that supplies or uses its material; the companion chapter need not name it back. The topic ledger, not the anchor list, is the duplication test.

**Topic ownership ledger.** This ledger is the working test for duplication. If a proposed section falls outside its owner, move it or cut it.

| Topic | Owner in this pair | Boundary note |
|---|---|---|
| Requirements, planning, process, measurement | This book, Chs. 1–4 | The companion formalizes a specification; it does not discover or schedule one. |
| Architecture, APIs, data design | This book, Chs. 5–8 | The companion supplies type and consistency theory; this book makes the design. |
| Code quality, testing, static assurance, debugging | This book, Chs. 9–12 | The companion proves properties; this book chooses evidence and workflow. |
| Reliability, security, performance, privacy | This book, Chs. 13–16 | The companion supplies guarantees and impossibility results. |
| Delivery, deployment, observability, incidents | This book, Chs. 17–20 | The companion supplies distributed and concurrency theory. |
| Maintenance, documentation, teams, professionalism | This book, Chs. 21–24 | The companion has no direct counterpart; its Ch. 24 closes on open problems, not professional practice. |
| Models of computation, automata, grammars | The companion, Chs. 1–4 | This book does not teach formal language theory. |
| Semantics, logic, types, verification | The companion, Chs. 5–8 | This book uses type checkers and tests; it does not derive soundness. |
| Algorithm analysis, complexity, hardness | The companion, Chs. 9–12 | This book profiles and benchmarks; it does not prove complexity classes. |
| Information, randomness, cryptography, learning theory | The companion, Chs. 13–16 | This book applies security and privacy practice; it does not define cryptographic security. |
| Concurrency and distributed theory | The companion, Chs. 17–20 | This book designs for failure and operates systems; it does not prove impossibility results. |
| Language implementation, data/query theory, machine models | The companion, Chs. 21–23 | This book packages, builds, and ships; it does not build a compiler. |
| Open problems and frontiers | The companion, Ch. 24 | This book’s closing chapter covers professional judgment; it does not forecast technology. |

**Reading the pair.** The two volumes can be read in three orders: *paired* (read each part of this book with the matching part of the companion), *practice first* (read this book, then the companion for the theory behind the practices), or *theory first* (read the companion, then return here for the decisions it enables). Parts 1–5 pair topically: 1↔1 through 5↔5. Part 6 pairs positionally — both volumes close there — but not topically: this book’s Part 6 covers evolution and professional practice, while the companion’s covers implementation and frontiers. The chapter-level companion anchors below make the paired path usable without a second table of contents.

**Stage 1 check (complete).** The companion outline’s chapter grid and topic ledger have been read and reconciled. Every chapter has a companion anchor and a do-not-duplicate boundary. Anchors are pointers, not a symmetric index; the topic ledger is the duplication test. If a later revision cannot assign a section to one owner, split it: state the practical decision here and the theoretical result there. Do not solve an overlap by writing the same explanation twice.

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

**File:** [front/00-introduction.md](front/00-introduction.md)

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

**Stage 1 plan.** The Introduction has eight subsections: the problem, the thesis, the method, scope and cutoff, sources and limits, language and terms, the reader’s route, and notes. The opening problem is a working script that has acquired users but not engineering discipline. The source strategy pairs documented practice and incident reports with a small set of durable books; the reader’s route is a short table, not a diagram.

---

## 4. Parts and Chapters

Each entry below is a Stage 1 plan. It fixes the chapter’s question, claim, coverage, companion anchor, numbered sections, opening, feature box, debate, worked example, action checklist, visuals and tables, exercises, further reading, and connections, with a word target. The corresponding file is seeded from this entry and carries the same plan plus its architecture headings. The shared protocol is recorded in §4.7.

### 4.1 Part 1 — The Engineering Frame

**Directory:** `body/01-part/`

**Purpose.** Establish what software engineering is, how requirements are discovered, how work is planned under uncertainty, and how evidence is used to make decisions. The part gives the reader a frame for every later practice.

**Chapters:** 1–4.

**Part argument:** Software engineering begins when a program must satisfy other people, survive change, and operate under constraints. The engineering frame is not paperwork; it is the set of decisions that determine whether the later work solves the right problem.

**Part introduction:** [body/01-part/00-part-introduction.md](body/01-part/00-part-introduction.md). States the part’s question, explains why coding skill is not enough, and previews the route from product to measurement. **Word target:** 1,000.

**Part conclusion:** [body/01-part/05-part-conclusion.md](body/01-part/05-part-conclusion.md). Harvests the part’s claims and bridges to design. **Word target:** 500.

**Hand-off:** Part 2 asks how to shape a system once the problem and constraints are visible.

#### Chapter 1 — From Program to Product

**File:** [body/01-part/01-chapter-1.md](body/01-part/01-chapter-1.md)

**Guiding question:** When does writing code become software engineering?

**Provisional claim:** Software engineering begins when a program must satisfy other people, survive change, and operate under constraints. The unit of work is the sociotechnical system — code, people, process, and operations — not the source file alone.

**Coverage:** the lifecycle; stakeholders; value and constraints; technical work versus engineering responsibility; the difference between a script, a product, and a service; a small Python service as a running case.

**Exclusions / companion boundary:** models of computation and formal semantics are the companion’s Chs. 1–8. This chapter defines the engineering context, not the theory of the program.

**Companion anchor:** *The Shape of Computation*, Ch. 1, “What Computation Is,” and Ch. 2, “Models of Computation.”

**Python and other languages:** Python for the running example; a short shell script for contrast.

**Word target:** 9,000.

**Stage 1 plan.**

1. **The engineering gap.** A program that works for its author versus a product that works for users. Stakeholders, constraints, and the lifecycle turn a program into an engineering object.
2. **The sociotechnical system.** Code, people, process, and operations. The chapter introduces the running case: a small Python service with real users and an on-call rotation.
3. **Value and constraints.** Functional and quality requirements; cost, time, and risk. Engineering is the art of making the tradeoff explicit.
4. **Lifecycle models.** Waterfall, iterative, and continuous delivery as different ways of managing risk. The model is a risk-management choice, not a tribe.
5. **The running case.** A script becomes a service. Identify the decisions, owners, and evidence at each transition.
6. **The debate.** Is software engineering just programming with meetings? Positions: craft versus discipline. Lesson: responsibility for change and operation defines the discipline.

**Opening.** A Python script that works on a laptop but fails for its first external user. Ask what changed and which decision was never made.

**Feature box.** **The tradeoff.** A script-versus-service decision: what the team gains, what it takes on, and what it can defer.

**Worked example.** A composite running case: a working script becomes a small service. The example maps users, constraints, lifecycle, and the first operational decision, and labels the case as constructed.

**Action checklist.** Five actions: name the users; list the constraints; define the service boundary; choose the lifecycle; record the first risk.

**Visuals and tables.** `ch01-figure-01` (Figure 1): the engineering feedback loop from requirement to operation. No table.

**Exercises.** Map stakeholders; classify constraints; write a lifecycle plan; test the service’s first failure mode.

**Further reading.** Brooks; McConnell; Sommerville; a site-reliability source for operations. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Opens the book; no previous unit.

**Next-unit hand-off.** Chapter 2 asks how to discover what the service should actually do.

#### Chapter 2 — Requirements and Discovery

**File:** [body/01-part/02-chapter-2.md](body/01-part/02-chapter-2.md)

**Guiding question:** How do we learn what to build before building it?

**Provisional claim:** Requirements are discovered and negotiated, not collected. Explicit acceptance criteria, a record of assumptions, and a willingness to revise reduce the cost of being wrong.

**Coverage:** elicitation; interviews and observation; jobs to be done; user stories; acceptance criteria; prioritization; ambiguity and conflict; a requirements brief.

**Exclusions / companion boundary:** formal specification and logic are the companion’s Ch. 6. This chapter discovers intent; the companion formalizes a contract.

**Companion anchor:** *The Shape of Computation*, Ch. 6, “Logic and Specification.”

**Python and other languages:** Python/FastAPI example; Gherkin-style acceptance criteria.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Discovery, not collection.** Stakeholders, interviews, observation, and existing systems. A requirement is discovered through contact with the problem, not gathered from a form.
2. **Framing the need.** Jobs, outcomes, user stories, and use cases. Avoid solution language; separate the need from the proposed feature.
3. **Acceptance criteria.** Testable conditions, examples, edge cases, and Given/When/Then. The criterion is the bridge to testing.
4. **Prioritization and conflict.** MoSCoW, cost of delay, Kano, and negotiation. Priorities are decisions under scarcity, not labels.
5. **Recording uncertainty.** Assumptions, open questions, decision logs, and prototypes. A requirement with no recorded uncertainty is probably underspecified.
6. **The debate.** Are user stories enough? Positions: stories versus specifications. Lesson: the artifact must support the decision it informs.

**Opening.** A feature request that names a solution rather than a need. Ask what problem the requester is trying to solve and what evidence would settle it.

**Feature box.** **The code.** Acceptance criteria turned into a `pytest` test. The box shows the ambiguity that survives until an example is written.

**Worked example.** A feature request that names a solution is turned into a user story, three acceptance criteria, and an automated test. The example shows the ambiguity that remains until the criteria are written.

**Action checklist.** Five actions: interview for the need; write the outcome; add acceptance criteria; resolve one conflict; record the open assumption.

**Visuals and tables.** `ch02-figure-01` (Figure 2): from a stakeholder need to acceptance criteria and a test. Table 1: requirements artifacts and the questions they answer.

**Exercises.** Role-play a stakeholder interview; write acceptance criteria; resolve a priority conflict; test a requirement.

**Further reading.** Wiegers; Patton; Cohn; Evans on domain language. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 1 framed the engineering context; this chapter fills it with a real need.

**Next-unit hand-off.** Chapter 3 plans the work that follows from the requirements.

#### Chapter 3 — Planning and Estimation Under Uncertainty

**File:** [body/01-part/03-chapter-3.md](body/01-part/03-chapter-3.md)

**Guiding question:** How can a team plan when the work is not yet understood?

**Provisional claim:** Plans are forecasts under uncertainty. Small batches, explicit assumptions, range-based estimates, and a visible critical path outperform false precision.

**Coverage:** scope and risk; the cone of uncertainty; estimation techniques; roadmaps; incremental delivery; dependencies and critical path; the cost of delay.

**Exclusions / companion boundary:** asymptotic cost and complexity theory are the companion’s Ch. 9. This chapter estimates human and organizational work, not algorithm cost.

**Companion anchor:** *The Shape of Computation*, Ch. 9, “Measuring Computation” — the distinction between a model and a forecast.

**Python and other languages:** Python for a small Monte Carlo estimation example; no project-management tool required.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Forecasts under uncertainty.** Estimates are ranges, not dates. The cone of uncertainty and base rates explain why early precision is a fiction.
2. **Decomposition and sizing.** Work breakdown, story points versus time, and reference-class forecasting. The unit of estimation should match the decision.
3. **Risk and dependencies.** Critical path, buffers, integration risk, and a risk register. Dependencies are where schedules fail.
4. **Incremental delivery.** Slices, walking skeletons, and minimum viable products. The goal is learning, not a smaller waterfall.
5. **Roadmaps and commitments.** Rolling-wave planning, re-planning triggers, and communicating uncertainty. A roadmap is a forecast with a communication plan.
6. **The debate.** Are estimates harmful? Positions: commitments versus forecasts. Lesson: distinguish the estimate from the promise and make the difference visible.

**Opening.** A project plan with one date and no uncertainty. Ask what the date hides and who pays for the hidden risk.

**Feature box.** **The measure.** A Monte Carlo estimate from historical throughput. The box shows a range, a confidence level, and the assumptions behind both.

**Worked example.** A small backlog estimated with a range and a Monte Carlo check. The example shows a single-date plan beside a range-based forecast and the re-plan trigger.

**Action checklist.** Five actions: decompose the work; choose a sizing unit; estimate the range; identify the critical path; set a re-plan trigger.

**Visuals and tables.** No visual. No table.

**Exercises.** Estimate a small backlog; build a Monte Carlo model; identify a critical path; write a risk and re-plan trigger.

**Further reading.** McConnell; DeMarco and Lister; a flow/throughput text; a delivery-metrics source. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 2 produced the requirements; this chapter forecasts the work.

**Next-unit hand-off.** Chapter 4 asks how the team will know whether the plan is working.

#### Chapter 4 — Measurement and Evidence

**File:** [body/01-part/04-chapter-4.md](body/01-part/04-chapter-4.md)

**Guiding question:** Which numbers help a software team make better decisions, and which mislead?

**Provisional claim:** Measurement is useful only when it is tied to a decision, a comparison, and a theory of behavior. Vanity metrics and Goodhart effects are design failures, not reporting accidents.

**Coverage:** DORA and flow metrics; quality metrics; baselines; experiments; decision records; dashboards; the limits of benchmarks and surveys; how to stop measuring.

**Exclusions / companion boundary:** computational benchmarks and complexity measures are the companion’s Chs. 9 and 12. This chapter measures team and system outcomes, not algorithmic cost.

**Companion anchor:** *The Shape of Computation*, Ch. 12, “Hardness in Practice,” and Ch. 9, “Measuring Computation.”

**Python and other languages:** Python for a small metric calculation and a reproducibility check; SQL for a delivery query.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Decision-first measurement.** What decision will the metric inform? What comparison is being made? What behavior might the metric change?
2. **Delivery and flow metrics.** Lead time, cycle time, throughput, work in progress, and the DORA measures. Each has a definition and a failure mode.
3. **Quality metrics.** Defects, change failure rate, recovery time, and countermetrics. A quality metric that rewards hiding defects is a design error.
4. **Experiments and baselines.** A/B tests, before-and-after comparisons, confounders, and statistical caution. A dashboard is not an experiment.
5. **Metrics that mislead.** Goodhart effects, vanity metrics, aggregation, and gaming. The chapter includes a dashboard that improves while customers complain.
6. **The debate.** Should teams be measured by metrics? Positions: evidence versus surveillance. Lesson: measure for learning and decisions, not for judgment.

**Opening.** A dashboard that improves while customer complaints rise. Ask what the metric measured and what it missed.

**Feature box.** **The measure.** A lead-time distribution with a misleading average. The box shows the tail that the average hides.

**Worked example.** A lead-time distribution for one team. The example shows an improving average while the tail worsens, and the decision the metric should inform.

**Action checklist.** Five actions: name the decision; define the metric; collect a baseline; inspect the distribution; record the countermetric.

**Visuals and tables.** No visual. Table 1: measurement frameworks, their decisions, and their failure modes.

**Exercises.** Design a metric; analyze a dashboard; run a small experiment; test a metric for gaming.

**Further reading.** Forsgren et al.; Humble and Farley; Deming; a statistical-process-control source. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 3 planned the work; this chapter supplies evidence about the plan.

**Next-unit hand-off.** Part 2 asks how to shape the system the measurements describe.

### 4.2 Part 2 — Design and Architecture

**Directory:** `body/02-part/`

**Purpose.** Teach the design decisions that determine whether a system can change: modularity, architecture, data and state, and APIs. The part turns requirements into boundaries.

**Chapters:** 5–8.

**Part argument:** Most long-term design quality is boundary quality. Modules, services, schemas, and APIs are contracts; good contracts hide decisions, make change local, and make failure visible.

**Part introduction:** [body/02-part/00-part-introduction.md](body/02-part/00-part-introduction.md). States the part’s question, explains why boundaries outlive code, and previews the route from modules to APIs. **Word target:** 1,000.

**Part conclusion:** [body/02-part/05-part-conclusion.md](body/02-part/05-part-conclusion.md). Harvests the part’s claims and bridges to construction. **Word target:** 500.

**Hand-off:** Part 3 asks how to build and verify the code inside those boundaries.

#### Chapter 5 — Modular Design

**File:** [body/02-part/01-chapter-5.md](body/02-part/01-chapter-5.md)

**Guiding question:** What makes a module a good boundary?

**Provisional claim:** Good modularity hides decisions behind stable interfaces and minimizes the cost of change. Cohesion, coupling, and dependency direction are the measurable consequences.

**Coverage:** information hiding; interfaces; cohesion and coupling; dependency inversion; package design; Python packages and import boundaries; a refactoring from a tangled module to a clean one.

**Exclusions / companion boundary:** type theory and semantics are the companion’s Chs. 5 and 7. This chapter designs boundaries; it does not define type soundness.

**Companion anchor:** *The Shape of Computation*, Ch. 7, “Types and Type Systems.”

**Python and other languages:** Python packages and protocols; a TypeScript interface for contrast.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Boundaries and change.** The cost of change is the real design objective. Information hiding and stable interfaces make change local.
2. **Cohesion and coupling.** Types of cohesion and coupling; symptoms and measures. The chapter treats metrics as clues, not targets.
3. **Dependency direction.** Acyclic dependencies, dependency inversion, and stable abstractions. Arrows reveal what a change will break.
4. **Packages and modules in Python.** Packages, imports, `__all__`, protocols, and layering. Python’s flexibility makes discipline more important.
5. **Refactoring to boundaries.** A tangled module split into two, with tests and a migration path. The refactor is planned in small, reversible steps.
6. **The debate.** Is DRY always right? Positions: reuse versus duplication. Lesson: coupling is the cost of reuse, and duplication can be cheaper.

**Opening.** A small change that requires edits in six files. Ask where the boundary failed and what a better interface would have hidden.

**Feature box.** **The code.** A refactor from a god module to two modules with a protocol. The box shows the test that stays green during the change.

**Worked example.** A tangled module split into two packages behind a protocol. The example keeps the tests green and shows the dependency arrow that changed.

**Action checklist.** Five actions: map dependencies; identify the seam; define the interface; move one responsibility; rerun the tests.

**Visuals and tables.** `ch05-figure-01` (Figure 3): a tangled dependency graph beside a refactored boundary. Table 1: coupling and cohesion symptoms.

**Exercises.** Measure coupling; refactor a module; design an interface; test a boundary.

**Further reading.** Parnas; Martin; Fowler; Evans. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Part 2 begins after the engineering frame; this chapter sets the smallest design boundary.

**Next-unit hand-off.** Chapter 6 asks how those boundaries compose into an architecture.

#### Chapter 6 — Architecture and Quality Attributes

**File:** [body/02-part/02-chapter-6.md](body/02-part/02-chapter-6.md)

**Guiding question:** How do we choose an architecture when every choice trades one quality for another?

**Provisional claim:** Architecture is the set of decisions that are expensive to change. Quality-attribute scenarios, explicit boundaries, and fitness functions make the tradeoffs visible before they become incidents.

**Coverage:** architectural styles; boundaries; quality attributes; tradeoff analysis; architecture decision records; fitness functions; C4 diagrams; a small service architecture.

**Exclusions / companion boundary:** verification theory is the companion’s Ch. 8; concurrency semantics is its Ch. 17. This chapter chooses a structure and records the decision.

**Companion anchor:** *The Shape of Computation*, Ch. 8, “Verification and Proof,” and Ch. 17, “Concurrency and Its Semantics.”

**Python and other languages:** Python service example; a diagram in C4 notation; no cloud-specific product endorsement.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Architecture as expensive decisions.** Boundaries, quality attributes, and constraints. The chapter defines architecture by the cost of change, not by the diagram.
2. **Quality-attribute scenarios.** Stimulus, response, and measure. Availability, latency, security, and modifiability become testable when written as scenarios.
3. **Styles and tradeoffs.** Layered, hexagonal, microservices, and the modular monolith. Each style buys one quality at the cost of another.
4. **Documenting decisions.** Architecture decision records, C4 views, and fitness functions. A decision record preserves the context that a diagram loses.
5. **Evaluating architecture.** Scenarios, prototypes, risk, and review. Evaluation is a search for the decision that will hurt most later.
6. **The debate.** Monolith or microservices? Positions: deployment independence versus operational simplicity. Lesson: boundaries and team topology matter more than the label.

**Opening.** A service split that doubles end-to-end latency. Ask which quality attribute was ignored and which boundary caused the extra hop.

**Feature box.** **The tradeoff.** An ADR for a modular monolith. The box records the context, the decision, and the consequences that would trigger a revisit.

**Worked example.** An ADR for a modular monolith with one quality-attribute scenario. The example records the context, decision, consequences, and the trigger for revisiting.

**Action checklist.** Five actions: list the quality attributes; write one scenario; compare two styles; record the decision; define a fitness function.

**Visuals and tables.** `ch06-figure-01` (Figure 4): a C4-style view of a small service and its external boundaries. Table 1: a quality-attribute scenario template.

**Exercises.** Write quality scenarios; draft an ADR; evaluate a design; test a fitness function.

**Further reading.** Bass, Clements, and Kazman; Richards and Ford; Newman; Evans. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 5 set module boundaries; this chapter composes them into a system.

**Next-unit hand-off.** Chapter 7 asks how the system stores and changes its state.

#### Chapter 7 — Data and State

**File:** [body/02-part/03-chapter-7.md](body/02-part/03-chapter-7.md)

**Guiding question:** How should an application represent and change its state?

**Provisional claim:** Data design outlives code. Schema, transactions, and consistency choices determine what the system can safely do, and migrations determine whether it can change.

**Coverage:** relational modeling; normalization and denormalization; schema migrations; transactions and isolation; ORMs; event sourcing; data retention; a PostgreSQL/SQLAlchemy example.

**Exclusions / companion boundary:** relational algebra, query complexity, and consistency theory are the companion’s Chs. 20 and 22. This chapter makes a data design; it does not derive the model.

**Companion anchor:** *The Shape of Computation*, Ch. 13, “Information and Coding,” Ch. 20, “Consistency, Time, and Replication,” and Ch. 22, “Data and Query Models.”

**Python and other languages:** Python with SQLAlchemy and PostgreSQL; SQL for the queries.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Modeling state.** Entities, relationships, and invariants. Relational and document models answer different questions.
2. **Schema evolution.** Migrations, backward compatibility, and expand/contract. A schema change is a deployment in disguise.
3. **Transactions and isolation.** ACID, anomalies, and isolation levels. The level is a correctness decision, not a performance knob.
4. **Consistency choices.** Strong versus eventual consistency, read models, and caching. The application must know which contract it has.
5. **ORM limits.** SQLAlchemy, the unit of work, N+1 queries, and the point where SQL is clearer. The ORM is a tool, not the model.
6. **The debate.** Normalize or denormalize? Positions: integrity versus read performance. Lesson: query patterns and invariants decide, and both can be tested.

**Opening.** A migration that locks a production table. Ask what the schema change assumed about traffic and rollback.

**Feature box.** **The code.** An expand/contract migration with a backfill and a cleanup step. The box shows each deployable state.

**Worked example.** An expand/contract migration on a live schema. The example shows the old and new code both working during the backfill.

**Action checklist.** Five actions: model the invariant; plan expand; backfill; switch reads; contract and remove.

**Visuals and tables.** `ch07-figure-01` (Figure 5): a data model with its transaction and consistency boundaries. No table.

**Exercises.** Design a schema; write a migration; test isolation behavior; optimize a query.

**Further reading.** Kleppmann; Fowler; a database-systems text; the PostgreSQL documentation. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 6 set the architecture; this chapter designs its persistent state.

**Next-unit hand-off.** Chapter 8 connects the data to other systems through APIs.

#### Chapter 8 — APIs and Integration

**File:** [body/02-part/04-chapter-8.md](body/02-part/04-chapter-8.md)

**Guiding question:** How do we connect systems without coupling their failures?

**Provisional claim:** An API is a contract with a lifecycle. Versioning, idempotency, explicit failure semantics, and backward compatibility matter more than protocol fashion.

**Coverage:** REST, gRPC, and event-driven integration; contracts; versioning; idempotency; retries; backward and forward compatibility; OpenAPI; a FastAPI service and a consumer.

**Exclusions / companion boundary:** distributed consistency and consensus are the companion’s Chs. 19–20. This chapter designs the contract and the client behavior.

**Companion anchor:** *The Shape of Computation*, Ch. 20, “Consistency, Time, and Replication.”

**Python and other languages:** Python/FastAPI; a TypeScript client; protobuf for the gRPC contrast.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Contracts.** Resources, operations, errors, and idempotency. An API is a promise to consumers who cannot see the implementation.
2. **Protocols.** REST, gRPC, and events. Each fits a different interaction pattern and failure model.
3. **Versioning.** Backward and forward compatibility, deprecation, and the limits of semantic versioning. A version is a communication tool.
4. **Failure semantics.** Retries, timeouts, and idempotency keys. At-least-once delivery is the default; exactly-once is a design achievement.
5. **Testing contracts.** Consumer-driven contracts, OpenAPI, schema validation, and fuzzing. The contract is tested from both sides.
6. **The debate.** REST, gRPC, or events? Positions: simplicity, performance, and decoupling. Lesson: the interaction pattern decides, not fashion.

**Opening.** A client retries a payment and charges the customer twice. Ask what the API promised and what the client assumed.

**Feature box.** **The code.** An idempotent FastAPI endpoint with an idempotency key. The box shows the duplicate request and the stored response.

**Worked example.** An idempotent payment endpoint. The example shows a duplicate request returning the stored response instead of charging twice.

**Action checklist.** Five actions: define the contract; add an idempotency key; store the result; test a duplicate; document the failure semantics.

**Visuals and tables.** `ch08-figure-01` (Figure 6): the lifecycle of an API contract from introduction to retirement. No table.

**Exercises.** Design an API; write a contract test; evolve a schema; test retries and idempotency.

**Further reading.** Richardson; the OpenAPI specification; gRPC documentation; Fowler on contracts. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 7 designed the data; this chapter exposes it safely.

**Next-unit hand-off.** Part 3 builds and verifies the code inside these boundaries.

### 4.3 Part 3 — Construction and Verification

**Directory:** `body/03-part/`

**Purpose.** Cover the daily work of turning a design into code that can be trusted and changed: code quality, testing, static assurance, and debugging.

**Chapters:** 9–12.

**Part argument:** Construction is not typing. It is the disciplined production of evidence: readable code, tests at the right level, static checks that catch what tests miss, and diagnosis that finds causes rather than symptoms.

**Part introduction:** [body/03-part/00-part-introduction.md](body/03-part/00-part-introduction.md). States the part’s question, explains why “it compiles” is not evidence, and previews the route from code quality to debugging. **Word target:** 1,000.

**Part conclusion:** [body/03-part/05-part-conclusion.md](body/03-part/05-part-conclusion.md). Harvests the part’s claims and bridges to reliability. **Word target:** 500.

**Hand-off:** Part 4 asks how to keep the system safe, fast, and responsible once it is running.

#### Chapter 9 — Code That Lasts

**File:** [body/03-part/01-chapter-9.md](body/03-part/01-chapter-9.md)

**Guiding question:** What makes code easy to change rather than merely correct?

**Provisional claim:** Readability, naming, small units, explicit invariants, and disciplined error handling are engineering investments that reduce future change cost. Correctness without changeability is a temporary victory.

**Coverage:** naming; complexity; error handling; invariants; Pythonic idioms; style automation; refactoring; a messy function rewritten in small, tested steps.

**Exclusions / companion boundary:** program semantics and type theory are the companion’s Chs. 5 and 7. This chapter improves code; it does not define meaning.

**Companion anchor:** *The Shape of Computation*, Ch. 5, “The Semantics of Programs,” and Ch. 11, “Algorithm Design Paradigms.”

**Python and other languages:** Python with `ruff`, `black`, and `mypy`; a small Rust or Go example for explicit error handling.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Readability as economics.** Naming, structure, and comments reduce the reader’s cost. The reader is the next engineer, not the compiler.
2. **Small units and invariants.** Functions, classes, assertions, and explicit state. Small units make failure and change local.
3. **Error handling.** Exceptions, result types, and boundaries. Fail fast at programming errors; recover only where the policy is known.
4. **Pythonic idioms and tooling.** `ruff`, `black`, type hints, and consistency. Idioms are a shared vocabulary, not a personality.
5. **Refactoring safely.** Characterization tests, small steps, and code smells. The chapter refactors a messy function without changing behavior.
6. **The debate.** Is code style subjective? Positions: aesthetics versus economics. Lesson: style is a coordination tool, and coordination has a cost.

**Opening.** A function with five responsibilities and no tests. Ask which change is safe and what evidence would make it safer.

**Feature box.** **The code.** A messy function refactored in tested steps. The box shows the test added before the first change.

**Worked example.** A messy function refactored in small steps with characterization tests. The example shows the first test added before the first change.

**Action checklist.** Five actions: name the responsibilities; add a characterization test; extract one unit; rename for the reader; rerun the suite.

**Visuals and tables.** `ch09-figure-01` (Figure 7): how code structure changes the cost of a future modification. No table.

**Exercises.** Refactor a function; add tests; review a style decision; debug an error-handling bug.

**Further reading.** Martin; Fowler; Kernighan and Plauger; the Python style guide. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Part 2 designed the boundaries; this chapter writes code that respects them.

**Next-unit hand-off.** Chapter 10 asks how to test what the code does.

#### Chapter 10 — Testing Strategy

**File:** [body/03-part/02-chapter-10.md](body/03-part/02-chapter-10.md)

**Guiding question:** How much testing is enough, and at which level?

**Provisional claim:** Tests are evidence, not proof. A portfolio of unit, integration, contract, property-based, and end-to-end tests balances feedback speed against confidence, and every level has a characteristic blind spot.

**Coverage:** the test pyramid and its critiques; unit and integration tests; contract tests; property-based testing; fuzzing; test doubles; coverage limits; flaky tests; a `pytest` and Hypothesis example.

**Exclusions / companion boundary:** verification and proof are the companion’s Ch. 8. This chapter chooses a testing portfolio; it does not compare formal assurance methods.

**Companion anchor:** *The Shape of Computation*, Ch. 6, “Logic and Specification,” and Ch. 8, “Verification and Proof.”

**Python and other languages:** Python `pytest`, `coverage`, and Hypothesis; a small property-based test.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Evidence, not proof.** What a test can establish; the oracle problem; the difference between a passing suite and correctness.
2. **Test levels.** Unit, integration, contract, and end-to-end tests. Each level catches a different failure at a different cost.
3. **Test design.** Equivalence classes, boundaries, property-based tests, fixtures, and doubles. A test is a designed experiment.
4. **Coverage and mutation.** Line and branch coverage, mutation testing, and the gaps both leave. Coverage measures execution, not confidence.
5. **Flaky tests and maintenance.** Determinism, time, concurrency, and quarantine. A flaky test destroys trust in the suite.
6. **The debate.** Is the test pyramid obsolete? Positions: pyramid, trophy, and honeycomb. Lesson: optimize for feedback speed and the risk being covered.

**Opening.** A suite with 90 percent coverage that misses a production bug. Ask what the coverage measured and what the missing test would have asserted.

**Feature box.** **The code.** A property-based test with Hypothesis that finds a counterexample. The box shows the shrinking step and the minimal failing input.

**Worked example.** A test portfolio for one endpoint: unit, contract, and end-to-end tests. The example shows the failure each level catches and the cost it adds.

**Action checklist.** Five actions: list the risks; choose the levels; write one test per level; add a property; remove a redundant test.

**Visuals and tables.** `ch10-figure-01` (Figure 8): a test portfolio balancing feedback speed and confidence. No table.

**Exercises.** Write tests at each level; design properties; run mutation testing; repair a flaky test.

**Further reading.** Beck; Meszaros; Osherove; the Hypothesis documentation. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 9 made the code changeable; this chapter supplies evidence that it works.

**Next-unit hand-off.** Chapter 11 asks what tools and reviewers can catch before the tests run.

#### Chapter 11 — Static Assurance and Review

**File:** [body/03-part/03-chapter-11.md](body/03-part/03-chapter-11.md)

**Guiding question:** What can tools and reviewers catch before the code runs?

**Provisional claim:** Types, linters, analyzers, and review are complementary approximations. Each catches a different class of defect and creates a different kind of false confidence.

**Coverage:** static typing with `mypy` and `pyright`; linting with `ruff`; code review; dependency analysis; mutation testing; formal tools in practice; a review checklist that earns its place.

**Exclusions / companion boundary:** undecidability and type soundness are the companion’s Chs. 4 and 7. This chapter chooses tools and a review process within those limits.

**Companion anchor:** *The Shape of Computation*, Ch. 3, “Machines, Grammars, and Languages,” Ch. 4, “Computability and Undecidability,” and Ch. 7, “Types and Type Systems.”

**Python and other languages:** Python `mypy`, `pyright`, and `ruff`; a small mutation-testing example.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Approximations.** Static analysis, types, and linting are approximations. Soundness, completeness, false positives, and false negatives are the vocabulary.
2. **Type checking in Python.** `mypy` and `pyright`, gradual typing, stubs, and `Any` as an escape hatch. The checker’s configuration is part of the guarantee.
3. **Linting and review.** `ruff` rules, review focus, and automation versus judgment. A review checklist should name the defects it targets.
4. **Dependency and security analysis.** Software composition analysis, SBOMs, and vulnerability scanning. A clean scan is not a security proof.
5. **Mutation and formal tools.** Mutation testing, lightweight formal methods, and when the cost is justified.
6. **The debate.** Should review be automated? Positions: tools versus humans. Lesson: each catches a different class of defect, and neither replaces the other.

**Opening.** A production bug that a type checker could have caught. Ask why it did not and whether the annotation or the configuration was at fault.

**Feature box.** **The code.** A `mypy` error and the runtime failure it would have prevented. The box shows the exact configuration that catches it.

**Worked example.** A Python package with `mypy` and `ruff` configured. The example shows a type error caught before runtime and a review comment that automation cannot make.

**Action checklist.** Five actions: add types; configure the checker; fix one error; run the linter; review the diff.

**Visuals and tables.** No visual. No table.

**Exercises.** Add types to a module; configure `ruff`; review a diff; run a mutation test.

**Further reading.** The `mypy` and `ruff` documentation; OWASP; a code-review study. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 10 tested behavior; this chapter catches defects without running the system.

**Next-unit hand-off.** Chapter 12 asks how to diagnose the defects that still escape.

#### Chapter 12 — Debugging and Diagnosis

**File:** [body/03-part/04-chapter-12.md](body/03-part/04-chapter-12.md)

**Guiding question:** How do we find the cause of a failure instead of guessing?

**Provisional claim:** Debugging is hypothesis-driven investigation. Reproduction, observation, bisection, and instrumentation turn a symptom into a testable cause.

**Coverage:** scientific debugging; minimal reproductions; `git bisect`; debuggers; profilers; logs and traces; postmortems; a production-like bug diagnosed step by step.

**Exclusions / companion boundary:** machine models and performance theory are the companion’s Ch. 23; incident response is this book’s Ch. 20. This chapter diagnoses a defect; it does not run an incident.

**Companion anchor:** *The Shape of Computation*, Ch. 23, “Machines and Performance Models.”

**Python and other languages:** Python `pdb`, `py-spy`, and `logging`; a shell example for process inspection.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Scientific debugging.** Observe, hypothesize, experiment, and conclude. Guess-and-check is replaced by a loop that produces evidence.
2. **Reproduction.** Minimal cases, environment capture, determinism, and input recording. A bug that cannot be reproduced is a bug that cannot be fixed confidently.
3. **Bisection and instrumentation.** `git bisect`, logging, debuggers, and profilers. The tool follows the hypothesis.
4. **Distributed diagnosis.** Logs, traces, correlation IDs, and service boundaries. The failure may be in the interaction, not the code.
5. **Postmortems.** Timeline, causes, contributing factors, and action items. The review is about the system, not the person.
6. **The debate.** Is debugging a skill or a process? Positions: intuition versus method. Lesson: process makes skill reproducible and teachable.

**Opening.** A bug that appears only in production under load. Ask what evidence is missing and what reproduction would need to capture.

**Feature box.** **The code.** A minimal reproduction and a `git bisect` run. The box shows the commit that introduced the defect and the test that now guards it.

**Worked example.** A production-only bug reproduced with a minimal case and bisected to a commit. The example shows the evidence captured before the fix.

**Action checklist.** Five actions: capture the environment; minimize the input; bisect the history; instrument the boundary; write the regression test.

**Visuals and tables.** No visual. No table.

**Exercises.** Reproduce a bug; bisect a history; add instrumentation; write a postmortem.

**Further reading.** Zeller; Agans; Spinellis; a site-reliability text. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 11 caught static defects; this chapter diagnoses the dynamic ones.

**Next-unit hand-off.** Part 4 asks how to keep the system reliable, fast, secure, and responsible.

### 4.4 Part 4 — Reliability, Security, and Performance

**Directory:** `body/04-part/`

**Purpose.** Cover the qualities that determine whether a system can be trusted in operation: failure behavior, speed, security, privacy, and responsible use.

**Chapters:** 13–16.

**Part argument:** Reliability, performance, security, and privacy are not features added at the end. They are properties of the system’s design, measured against a workload, a threat model, and a set of obligations.

**Part introduction:** [body/04-part/00-part-introduction.md](body/04-part/00-part-introduction.md). States the part’s question, explains why “it works” is not a quality claim, and previews the route from failure to responsibility. **Word target:** 1,000.

**Part conclusion:** [body/04-part/05-part-conclusion.md](body/04-part/05-part-conclusion.md). Harvests the part’s claims and bridges to delivery. **Word target:** 500.

**Hand-off:** Part 5 asks how to deliver and operate the system without losing the qualities established here.

#### Chapter 13 — Designing for Failure

**File:** [body/04-part/01-chapter-13.md](body/04-part/01-chapter-13.md)

**Guiding question:** How should a system behave when its dependencies fail?

**Provisional claim:** Failure is normal. Timeouts, retries with backoff, circuit breakers, bulkheads, idempotency, and graceful degradation are design decisions, not emergency patches.

**Coverage:** failure modes; timeouts; retries and backoff; circuit breakers; bulkheads; graceful degradation; idempotency; chaos engineering; a small Python service with a failing dependency.

**Exclusions / companion boundary:** distributed impossibility and consistency theory are the companion’s Chs. 19–20. This chapter designs a response; it does not prove what is impossible.

**Companion anchor:** *The Shape of Computation*, Ch. 8, “Verification and Proof,” Ch. 17, “Concurrency and Its Semantics,” and Ch. 19, “Distributed Computing Theory.”

**Python and other languages:** Python with `httpx` and a retry library; a fault-injection test.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Failure modes.** Crash, timeout, slowness, partial failure, and Byzantine behavior. Each needs a different response.
2. **Timeouts and retries.** Budgets, backoff, jitter, and retry storms. Retries multiply load and must be bounded.
3. **Circuit breakers and bulkheads.** Isolation, load shedding, and degradation. The goal is to contain failure, not to hide it.
4. **Testing failure.** Fault injection, chaos experiments, and game days. The blast radius is part of the test design.
5. **Recovery.** Fallbacks, queues, reconciliation, and graceful degradation. Recovery is a user-visible behavior.
6. **The debate.** Should systems fail fast or degrade? Positions: predictability versus partial service. Lesson: choose the user-visible behavior before choosing the pattern.

**Opening.** A retry loop that turns a slow dependency into an outage. Ask what the timeout budget was and who owned it.

**Feature box.** **The code.** A retry with backoff and jitter, plus a test that simulates failure. The box shows the load multiplier and the budget.

**Worked example.** A failing dependency protected by a timeout, a bounded retry, and a circuit breaker. The example shows the load multiplier and the user-visible degradation.

**Action checklist.** Five actions: set a timeout budget; bound retries; add jitter; add a breaker; test the fallback.

**Visuals and tables.** `ch13-figure-01` (Figure 9): failure-response patterns along a request path. Table 1: failure patterns, their costs, and their failure modes.

**Exercises.** Add timeouts; design a circuit breaker; inject a fault; test recovery.

**Further reading.** Nygard; a site-reliability text; Kleppmann; a cloud reliability framework. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Part 3 built and tested the code; this chapter designs for its failure.

**Next-unit hand-off.** Chapter 14 asks how to make the system fast enough without making it fragile.

#### Chapter 14 — Performance Engineering

**File:** [body/04-part/02-chapter-14.md](body/04-part/02-chapter-14.md)

**Guiding question:** How do we make software faster without making it worse?

**Provisional claim:** Performance work starts with a workload, a measurement, and a budget. Profiling and benchmarking identify the bottleneck before optimization changes the design.

**Coverage:** latency and throughput; workload modeling; profiling; benchmarking; caching; database performance; capacity planning; performance budgets; a slow Python endpoint improved by measurement.

**Exclusions / companion boundary:** complexity theory and machine models are the companion’s Chs. 9 and 23. This chapter measures and tunes a real system; it does not derive asymptotic bounds.

**Companion anchor:** *The Shape of Computation*, Ch. 9, “Measuring Computation,” Ch. 10, “Complexity Classes and Hardness,” Ch. 12, “Hardness in Practice,” and Ch. 23, “Machines and Performance Models.”

**Python and other languages:** Python `cProfile`, `py-spy`, and `pytest-benchmark`; SQL query plans; a C extension only if the measurement justifies it.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Workload and budget.** Latency and throughput; percentiles; service-level objectives; the workload model. “Fast” is meaningless without a target.
2. **Profiling.** CPU, memory, and I/O; sampling versus instrumentation; flame graphs. Profile before optimizing.
3. **Benchmarking.** Repetitions, variance, environment, and micro versus macro workloads. A benchmark is an experiment with a validity claim.
4. **Optimization.** Caching, batching, indexing, and concurrency. Every optimization trades one resource for another.
5. **Capacity.** Queues, utilization, scaling, and cost per request. Capacity planning is applied queueing theory.
6. **The debate.** Optimize early or late? Positions: design for performance versus measure first. Lesson: measure against a budget, and let the budget decide when.

**Opening.** An endpoint that is fast on average but slow for the 99th percentile. Ask which metric matters and which user experiences the tail.

**Feature box.** **The measure.** A profile of a Python endpoint and the one change that matters. The box shows the before-and-after distribution, not only the mean.

**Worked example.** A slow Python endpoint profiled and optimized against a latency budget. The example shows the tail before and after the change.

**Action checklist.** Five actions: define the workload; set a budget; profile; change one bottleneck; re-measure the tail.

**Visuals and tables.** No visual. No table.

**Exercises.** Profile an endpoint; design a benchmark; optimize a query; test a capacity model.

**Further reading.** Gregg; Kleppmann; a site-reliability text; a queueing-theory primer. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 13 kept failure contained; this chapter keeps performance within budget.

**Next-unit hand-off.** Chapter 15 asks how to keep the system secure under realistic threats.

#### Chapter 15 — Security Engineering

**File:** [body/04-part/03-chapter-15.md](body/04-part/03-chapter-15.md)

**Guiding question:** How do we design software that resists realistic attacks?

**Provisional claim:** Security is a property of a system under a threat model. Authentication, authorization, secrets management, dependency hygiene, and secure defaults reduce risk more reliably than bolt-on tools.

**Coverage:** threat modeling with STRIDE; authentication and authorization; session management; secrets; OWASP risks; dependency and supply-chain security; vulnerability management; a threat model for a Python web service.

**Exclusions / companion boundary:** cryptographic definitions and proofs are the companion’s Ch. 15. This chapter applies security engineering; it does not invent or certify cryptography.

**Companion anchor:** *The Shape of Computation*, Ch. 14, “Randomness and Probabilistic Computation,” and Ch. 15, “Foundations of Cryptography.”

**Python and other languages:** Python with a standard auth library; an OWASP example; no production secrets in the repository.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Threat modeling.** Assets, adversaries, trust boundaries, and STRIDE. A control without a threat is security theater.
2. **Authentication and authorization.** Sessions, OAuth/OIDC, RBAC, and ABAC. Least privilege is a design principle, not a setting.
3. **Secrets and configuration.** Vaults, rotation, environment variables, and the rule against secrets in git. The chapter includes a leaked-key incident.
4. **Input and output.** Injection, XSS, SSRF, and deserialization. Validation and encoding are different defenses.
5. **Dependencies and supply chain.** SBOMs, pinning, provenance, and vulnerability response. A dependency is code you did not write but still ship.
6. **The debate.** Is security a feature or a property? Positions: user-visible control versus system-wide property. Lesson: start with the threat model.

**Opening.** A service that trusts an internal header and is exposed through a proxy. Ask where the trust boundary actually is.

**Feature box.** **The code.** A threat model for a FastAPI endpoint, with controls mapped to threats. The box shows one control that does not address the stated threat.

**Worked example.** A threat model for a FastAPI service. The example maps assets, entry points, threats, and controls, and shows one control that does not address its stated threat.

**Action checklist.** Five actions: list assets; draw boundaries; name adversaries; map threats; test one control.

**Visuals and tables.** `ch15-figure-01` (Figure 10): a threat-model boundary diagram for a web service. Table 1: a threat-model worksheet.

**Exercises.** Threat model a feature; test authorization; scan dependencies; fix an injection.

**Further reading.** OWASP ASVS; Shostack; the NIST SSDF; Anderson. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 14 tuned performance; this chapter constrains it with security.

**Next-unit hand-off.** Chapter 16 asks what obligations accompany the data and decisions the system handles.

#### Chapter 16 — Privacy, Safety, and Responsible Software

**File:** [body/04-part/04-chapter-16.md](body/04-part/04-chapter-16.md)

**Guiding question:** What responsibilities come with collecting data and deploying automated decisions?

**Provisional claim:** Privacy, accessibility, safety, and fairness are engineering requirements with legal and ethical consequences. They must be designed and tested, not asserted in a policy.

**Coverage:** data protection principles; data minimization; consent and retention; accessibility (WCAG); AI governance and disclosure; risk assessment; regulation; a data-flow review for a feature.

**Exclusions / companion boundary:** learning theory and statistical guarantees are the companion’s Ch. 16. This chapter governs a product; it does not derive a generalization bound.

**Companion anchor:** *The Shape of Computation*, Ch. 16, “Computational Learning Theory.”

**Python and other languages:** Python for a data-minimization check; HTML/ARIA examples for accessibility.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Data lifecycle.** Collection, purpose, retention, and deletion. Data minimization is an engineering requirement, not a policy slogan.
2. **Privacy engineering.** Consent, anonymization, access control, and the basics of GDPR and CCPA. The chapter gives jurisdiction and year.
3. **Accessibility.** WCAG, semantic HTML, keyboard access, and screen-reader testing. Accessibility is a quality attribute with legal force.
4. **AI and automated decisions.** Disclosure, evaluation, human oversight, and risk. The model is part of a sociotechnical system.
5. **Safety and fairness.** Harms, affected groups, red lines, and incident response. The chapter uses a documented case, not a hypothetical.
6. **The debate.** Is ethics outside engineering? Positions: separate values versus engineering requirements. Lesson: obligations become requirements, tests, and release gates.

**Opening.** A feature that logs user data “for debugging” and never deletes it. Ask which obligation was missed and who owns the fix.

**Feature box.** **The measure.** A data-flow review for a feature. The box follows one field from collection to deletion and marks the gaps.

**Worked example.** A data-flow and accessibility review for one feature. The example follows a field from collection to deletion and checks the keyboard path.

**Action checklist.** Five actions: map the data; minimize collection; check retention; test keyboard access; record the residual risk.

**Visuals and tables.** No visual. No table.

**Exercises.** Map a data flow; run an accessibility check; assess an AI feature; test deletion.

**Further reading.** GDPR; WCAG; the NIST AI Risk Management Framework; a responsible-software text. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 15 secured the system; this chapter broadens responsibility to privacy, access, and safety.

**Next-unit hand-off.** Part 5 asks how to deliver and operate the system without losing these qualities.

### 4.5 Part 5 — Delivery and Operations

**Directory:** `body/05-part/`

**Purpose.** Cover the path from commit to production and the practices that keep a running system observable and recoverable: builds, CI/CD, deployment, and incident response.

**Chapters:** 17–20.

**Part argument:** Delivery is a feedback system. Reproducible builds, automated gates, small batches, progressive rollout, and observability determine how quickly a team can learn and how safely it can recover.

**Part introduction:** [body/05-part/00-part-introduction.md](body/05-part/00-part-introduction.md). States the part’s question, explains why deployment is a design problem, and previews the route from builds to incidents. **Word target:** 1,000.

**Part conclusion:** [body/05-part/05-part-conclusion.md](body/05-part/05-part-conclusion.md). Harvests the part’s claims and bridges to evolution. **Word target:** 500.

**Hand-off:** Part 6 asks how to keep the system and the team healthy over years.

#### Chapter 17 — Builds, Packages, and Environments

**File:** [body/05-part/01-chapter-17.md](body/05-part/01-chapter-17.md)

**Guiding question:** How do we make a build reproducible and a dependency update safe?

**Provisional claim:** Reproducibility is a property of pinned inputs, isolated environments, and recorded provenance. Without it, “it works on my machine” is the only guarantee.

**Coverage:** Python packaging with `pyproject.toml`; `uv` and `pip`; lockfiles; virtual environments; containers; SBOMs; supply-chain provenance; reproducible builds; a small project packaged and rebuilt.

**Exclusions / companion boundary:** compiler implementation and language semantics are the companion’s Ch. 21. This chapter ships an artifact; it does not build a compiler.

**Companion anchor:** *The Shape of Computation*, Ch. 13, “Information and Coding,” and Ch. 21, “Programming Language Implementation.”

**Python and other languages:** Python `pyproject.toml`, `uv`, Docker; a shell script for the build.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Reproducibility.** Inputs, environments, lockfiles, and deterministic builds. A build is reproducible when another machine can recreate it.
2. **Python packaging.** `pyproject.toml`, `uv` and `pip`, wheels, virtual environments, and dependency groups. The chapter packages the running example.
3. **Containers.** Images, layers, reproducibility, and size. Containers isolate inputs; they do not guarantee reproducibility by themselves.
4. **Provenance.** SBOMs, signing, checksums, and supply-chain levels. Provenance answers “what exactly is in this artifact?”
5. **Build failures.** Cache, platform, native dependencies, and debugging. The failure is often an unstated input.
6. **The debate.** Are containers always the answer? Positions: isolation versus portability and complexity. Lesson: isolate inputs, not just processes.

**Opening.** A build that works locally but fails in CI. Ask which input differed and why the local environment hid it.

**Feature box.** **The code.** A `pyproject.toml` and a locked build. The box shows the dependency that changed between the two environments.

**Worked example.** A Python project packaged with a lockfile and a container. The example reproduces the build on a second machine and identifies the unstated input.

**Action checklist.** Five actions: declare dependencies; lock them; build an image; record provenance; rebuild from clean.

**Visuals and tables.** No visual. No table.

**Exercises.** Pin dependencies; build a wheel; write a Dockerfile; test reproducibility.

**Further reading.** The Python Packaging User Guide; a reproducible-build source; the SLSA specification; container documentation. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Part 4 set the quality bar; this chapter makes the artifact reproducible.

**Next-unit hand-off.** Chapter 18 turns the build into a delivery pipeline.

#### Chapter 18 — Continuous Integration and Delivery

**File:** [body/05-part/02-chapter-18.md](body/05-part/02-chapter-18.md)

**Guiding question:** How do we shorten the path from commit to production without losing control?

**Provisional claim:** CI/CD is a feedback system. Small batches, automated gates, trunk-based development, and progressive delivery reduce risk by reducing batch size and time to evidence.

**Coverage:** pipeline stages; test and quality gates; trunk-based development; feature flags; canary and blue-green deployment; rollback; a GitHub Actions pipeline.

**Exclusions / companion boundary:** verification theory is the companion’s Ch. 8. This chapter automates a delivery process; it does not prove the correctness of the gates.

**Companion anchor:** *The Shape of Computation*, Ch. 8, “Verification and Proof.”

**Python and other languages:** Python project with GitHub Actions; YAML pipeline; a feature-flag example.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Feedback loops.** Commit-to-deploy time, batch size, and pipeline stages. The pipeline is an economic system for evidence.
2. **Gates.** Tests, types, security, and review. Each gate buys evidence at a cost in latency.
3. **Trunk-based development.** Short-lived branches, merge queues, and feature flags. Small batches reduce integration risk.
4. **Progressive delivery.** Canary, blue-green, and feature flags. The rollout is part of the test.
5. **Pipeline security.** Secrets, permissions, and supply-chain attacks. The pipeline is production infrastructure.
6. **The debate.** How much should CI gate? Positions: fast merge versus exhaustive gates. Lesson: optimize for learning speed and the risk being controlled.

**Opening.** A pipeline that takes 90 minutes and is routinely bypassed. Ask which gate earned its cost and which was ritual.

**Feature box.** **The code.** A GitHub Actions workflow with a test matrix and a deploy gate. The box shows the failure that stops the pipeline.

**Worked example.** A CI/CD pipeline with a test matrix, a quality gate, and a rollback path. The example shows the failure that stops the pipeline and the gate that earns its latency.

**Action checklist.** Five actions: define the gates; measure pipeline time; add a deploy gate; test rollback; remove a ritual gate.

**Visuals and tables.** `ch18-figure-01` (Figure 11): a CI/CD pipeline with quality gates and rollback. Table 1: CI/CD gates, evidence, and latency cost.

**Exercises.** Design a pipeline; add a gate; test rollback; secure secrets.

**Further reading.** Humble and Farley; Forsgren et al.; GitHub Actions documentation; the SLSA specification. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 17 made the artifact reproducible; this chapter automates the path to production.

**Next-unit hand-off.** Chapter 19 asks how to run the artifact on real infrastructure.

#### Chapter 19 — Deployment and Infrastructure

**File:** [body/05-part/03-chapter-19.md](body/05-part/03-chapter-19.md)

**Guiding question:** How do we run software reliably on infrastructure we do not fully control?

**Provisional claim:** Infrastructure is code and configuration under version control. Environments, secrets, migrations, and rollback plans determine whether deployment is repeatable and whether recovery is possible.

**Coverage:** infrastructure as code; containers and orchestration; configuration; secrets; environments; database migrations in production; cloud and on-premises tradeoffs; a deployment plan and rollback.

**Exclusions / companion boundary:** distributed theory and consistency are the companion’s Chs. 19–20. This chapter operates infrastructure; it does not prove a consensus protocol.

**Companion anchor:** *The Shape of Computation*, Ch. 19, “Distributed Computing Theory,” and Ch. 20, “Consistency, Time, and Replication.”

**Python and other languages:** Terraform or Pulumi; Docker; SQL migration; shell.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Environments.** Development, staging, and production; parity; configuration; secrets. An environment is a set of assumptions, not a server name.
2. **Infrastructure as code.** Terraform or Pulumi; state; review; drift. Infrastructure changes are code changes and need the same gates.
3. **Deployment strategies.** Recreate, rolling, blue-green, and canary. Each trades speed, cost, and rollback complexity.
4. **Database changes.** Expand/contract, backfills, and rollback limits. A database migration is the hardest part of many deployments.
5. **Operational readiness.** Runbooks, capacity, on-call, and a launch checklist. Readiness is evidence, not optimism.
6. **The debate.** Should developers own production? Positions: “you build it, you run it” versus platform teams. Lesson: accountability and support must match.

**Opening.** A deployment that succeeds but breaks a database migration. Ask what the rollback plan covered and what it did not.

**Feature box.** **The code.** An infrastructure plan and a migration plan. The box shows the sequence that keeps both old and new code working.

**Worked example.** A deployment plan with an expand/contract migration and a rollback limit. The example shows the sequence that keeps old and new code working.

**Action checklist.** Five actions: write the IaC change; plan the migration; test rollback; write the readiness checklist; name the owner.

**Visuals and tables.** No visual. No table.

**Exercises.** Write infrastructure as code; plan a migration; test rollback; write a readiness checklist.

**Further reading.** Humble and Farley; a site-reliability text; Terraform documentation; a database text. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 18 delivered the artifact; this chapter places it in an environment.

**Next-unit hand-off.** Chapter 20 asks how to see what the running system is doing.

#### Chapter 20 — Observability and Incident Response

**File:** [body/05-part/04-chapter-20.md](body/05-part/04-chapter-20.md)

**Guiding question:** How do we know what a production system is doing, and what do we do when it fails?

**Provisional claim:** Observability is the ability to ask new questions of a system. Logs, metrics, traces, SLOs, and incident practice turn production behavior into evidence and recovery into a repeatable process.

**Coverage:** logs, metrics, and traces; OpenTelemetry; SLOs and error budgets; alerting; on-call; incident command; postmortems; a small incident timeline and review.

**Exclusions / companion boundary:** process calculi and concurrent verification are the companion’s Ch. 18; consistency theory is its Ch. 20. This chapter observes and responds to a running system.

**Companion anchor:** *The Shape of Computation*, Ch. 18, “Process Calculi and Concurrent Verification,” and Ch. 20, “Consistency, Time, and Replication.”

**Python and other languages:** Python with OpenTelemetry; Prometheus query examples; a postmortem template.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Signals.** Logs, metrics, and traces; structured events; correlation. Each signal answers a different question.
2. **SLOs and alerting.** Service-level indicators, objectives, error budgets, and burn rates. An alert should be actionable.
3. **Instrumentation.** OpenTelemetry, spans, cardinality, and privacy. Instrumentation is part of the design.
4. **Incident response.** Roles, communication, mitigation before cause, and timelines. The first job is to reduce harm.
5. **Postmortems.** Blameless review, contributing factors, and action tracking. The output is a changed system.
6. **The debate.** Is observability just monitoring? Positions: known questions versus unknown questions. Lesson: design for questions you have not asked yet.

**Opening.** An outage detected by customers before the dashboards. Ask which signal was missing and why the alert did not fire.

**Feature box.** **The code.** A trace through two services and an SLO burn-rate alert. The box connects one slow span to the user-visible symptom.

**Worked example.** A trace through two services and an SLO burn-rate alert. The example connects one slow span to the user-visible symptom.

**Action checklist.** Five actions: define the SLI; set the SLO; instrument the path; write the alert; run an incident drill.

**Visuals and tables.** `ch20-figure-01` (Figure 12): an incident timeline from detection to recovery and review. No table.

**Exercises.** Instrument a service; define SLOs; run an incident drill; write a postmortem.

**Further reading.** A site-reliability text; Majors et al.; OpenTelemetry documentation; Allspaw. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 19 deployed the system; this chapter makes its behavior visible.

**Next-unit hand-off.** Part 6 asks how to keep the system and the team healthy over years.

### 4.6 Part 6 — Evolution and Professional Practice

**Directory:** `body/06-part/`

**Purpose.** Cover the long life of software and the professional obligations that come with it: maintenance, documentation, teams, and judgment.

**Chapters:** 21–24.

**Part argument:** Software is mostly maintained, not greenfield. The ability to change a system depends on its code, its documentation, its team boundaries, and the judgment of the people responsible for it.

**Part introduction:** [body/06-part/00-part-introduction.md](body/06-part/00-part-introduction.md). States the part’s question, explains why maintenance is the default state, and previews the route from legacy systems to professional responsibility. **Word target:** 1,000.

**Part conclusion:** [body/06-part/05-part-conclusion.md](body/06-part/05-part-conclusion.md). Harvests the book’s claims, states what practice can and cannot settle, and closes without a bridge to a sequel. **Word target:** 500.

**Hand-off:** The book ends with the reader’s own practice; the companion volume supplies the theory behind it.

#### Chapter 21 — Maintenance and Legacy Systems

**File:** [body/06-part/01-chapter-21.md](body/06-part/01-chapter-21.md)

**Guiding question:** How do we change software that we did not write and cannot stop running?

**Provisional claim:** Maintenance is the dominant cost of software. Refactoring, characterization tests, the strangler-fig pattern, and deprecation make change possible without a rewrite.

**Coverage:** technical debt; refactoring; legacy code; characterization tests; strangler fig; deprecation; migration; a legacy Python module modernized incrementally.

**Exclusions / companion boundary:** semantics and verification theory are the companion’s Chs. 5 and 8. This chapter changes a system safely; it does not prove a semantic equivalence.

**Companion anchor:** *The Shape of Computation*, Ch. 5, “The Semantics of Programs,” and Ch. 8, “Verification and Proof.”

**Python and other languages:** Python with `pytest` characterization tests; a shell or SQL migration.

**Word target:** 9,000.

**Stage 1 plan.**

1. **The maintenance economy.** Most cost arrives after launch. Corrective, adaptive, perfective, and preventive maintenance are different jobs.
2. **Understanding legacy code.** Characterization tests, seams, and dependency breaking. The first task is to make behavior visible.
3. **Refactoring and the strangler fig.** Incremental replacement, routing, and dual writes. A rewrite is a risk, not a reset.
4. **Deprecation and migration.** Versions, communication, removal, and data migration. Deprecation is a product decision with a schedule.
5. **Technical debt.** Visibility, interest, repayment, and the point at which debt becomes a blocker. The metaphor is useful only when it changes a decision.
6. **The debate.** Rewrite or refactor? Positions: clean slate versus preserved behavior. Lesson: preserve behavior and reduce risk in slices.

**Opening.** A legacy module with no tests and a critical bug. Ask where to start and what evidence would make the first change safe.

**Feature box.** **The code.** Characterization tests around a legacy function, then a refactor. The box shows the behavior that was preserved.

**Worked example.** A legacy module wrapped in characterization tests and migrated behind a strangler fig. The example shows the behavior preserved at each step.

**Action checklist.** Five actions: capture behavior; find seams; route one path; migrate data; remove the old path.

**Visuals and tables.** `ch21-figure-01` (Figure 13): a strangler-fig migration from a legacy system to a new service. No table.

**Exercises.** Add characterization tests; identify seams; plan a strangler fig; measure debt.

**Further reading.** Feathers; Fowler; Tornhill; a site-reliability text. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Part 5 operated the system; this chapter changes it without stopping it.

**Next-unit hand-off.** Chapter 22 asks how to preserve the knowledge the system depends on.

#### Chapter 22 — Documentation and Knowledge

**File:** [body/06-part/02-chapter-22.md](body/06-part/02-chapter-22.md)

**Guiding question:** What documentation does a team actually need, and how does it stay true?

**Provisional claim:** Documentation is part of the system. Docs-as-code, architecture decision records, runbooks, and onboarding paths preserve decisions and reduce bus factor.

**Coverage:** READMEs; architecture decision records; runbooks; API docs; diagrams; onboarding; docs-as-code; documentation review; a small documentation set for the running example.

**Exclusions / companion boundary:** formal specification is the companion’s Ch. 6. This chapter documents decisions and operations; it does not formalize a contract.

**Companion anchor:** *The Shape of Computation*, Ch. 6, “Logic and Specification.”

**Python and other languages:** Markdown, MkDocs or Sphinx, and a docs-as-code pipeline.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Documentation as a system.** Audience, purpose, and freshness. Documentation that is not maintained is a liability with good formatting.
2. **Decision records.** ADRs; context, decision, consequences, and supersession. The record explains why, not only what.
3. **Operational documentation.** Runbooks, dashboards, alerts, and tested procedures. A runbook is code for a human under stress.
4. **API and onboarding documentation.** Reference versus tutorial; examples; documentation tests. The reader’s task decides the form.
5. **Knowledge transfer.** Bus factor, pairing, ownership, and diagrams. Documentation is one part of a larger knowledge system.
6. **The debate.** Is documentation a tax? Positions: writing versus building. Lesson: undocumented decisions are liabilities, and docs-as-code makes them testable.

**Opening.** A runbook that fails during an incident because it is stale. Ask how freshness is tested and who owns the update.

**Feature box.** **The code.** An ADR and a docs-as-code check. The box shows a broken link or stale command caught by CI.

**Worked example.** An ADR and a tested runbook for the running service. The example shows a stale command caught by a docs check.

**Action checklist.** Five actions: name the audience; write the decision; test the runbook; link the code; set a review date.

**Visuals and tables.** No visual. No table.

**Exercises.** Write an ADR; test a runbook; create an onboarding path; review documentation.

**Further reading.** Nygard; Procida; Google’s developer-documentation guide; Evans. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 21 changed the system; this chapter preserves the knowledge needed to change it again.

**Next-unit hand-off.** Chapter 23 asks how teams and processes shape the system.

#### Chapter 23 — Teams, Process, and Organization

**File:** [body/06-part/03-chapter-23.md](body/06-part/03-chapter-23.md)

**Guiding question:** How do team structure and process shape the software that gets built?

**Provisional claim:** Conway’s law is a design constraint. Team boundaries, flow, and communication paths influence architecture and delivery more than any single methodology.

**Coverage:** Agile and Lean; Scrum and Kanban; flow; team topologies; Conway’s law; code-review culture; distributed teams; a team-interaction design for the running example.

**Exclusions / companion boundary:** no direct theoretical counterpart. The nearest material is the companion’s Ch. 19 on coordination under failure, but the analogy is limited and is not used as evidence.

**Companion anchor:** No direct counterpart; this chapter is intentionally practice-only. The companion’s Ch. 19 is not a model of team behavior.

**Python and other languages:** no code required; a team-interaction diagram.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Conway’s law.** Architecture mirrors communication. The inverse Conway maneuver uses team design as an architectural tool.
2. **Team topologies.** Stream-aligned, platform, enabling, and complicated-subsystem teams; interaction modes. The topology is a hypothesis about coordination cost.
3. **Flow and process.** Agile and Lean, Kanban, work-in-progress limits, and batch size. Process is a control system for flow.
4. **Communication.** Code review, pairing, RFCs, and decision rights. Synchronous and asynchronous communication solve different problems.
5. **Scaling.** Team size, cognitive load, ownership, and platform teams. Scaling is about reducing coordination, not adding meetings.
6. **The debate.** Is process the problem or the solution? Positions: discipline versus bureaucracy. Lesson: process should reduce coordination cost, and be removed when it does not.

**Opening.** Two teams that deploy independently but share a database. Ask what architecture their communication produced and what it now prevents.

**Feature box.** **The tradeoff.** A team-interaction design for a shared service. The box shows the communication path the design creates.

**Worked example.** A team-interaction design for a shared service. The example shows the communication path the design creates and the architecture it encourages.

**Action checklist.** Five actions: map communication; choose interaction modes; reduce a dependency; set ownership; review the topology.

**Visuals and tables.** `ch23-figure-01` (Figure 14): team interaction modes and the communication paths they create. No table.

**Exercises.** Map communication paths; design a team topology; analyze a process; run a retrospective.

**Further reading.** Conway; Skelton and Pais; Forsgren et al.; Reinertsen. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 22 preserved knowledge; this chapter organizes the people who use it.

**Next-unit hand-off.** Chapter 24 asks what professional judgment requires of the individual engineer.

#### Chapter 24 — The Professional Engineer

**File:** [body/06-part/04-chapter-24.md](body/06-part/04-chapter-24.md)

**Guiding question:** What does it mean to act as a professional engineer rather than a tool user?

**Provisional claim:** Professionalism is the disciplined use of judgment under uncertainty, with responsibility for safety, honesty, mentorship, and the long-term health of the systems and people affected.

**Coverage:** judgment; ethics; licensing and professional bodies; open source and licensing; mentorship; career development; continuous learning; AI assistance and disclosure; a personal practice plan.

**Exclusions / companion boundary:** open problems in computation are the companion’s Ch. 24. This chapter addresses conduct and responsibility; it does not forecast technology.

**Companion anchor:** *The Shape of Computation*, Ch. 24, “Frontiers of Computation” — the paired closing chapter; the topics differ.

**Python and other languages:** none required; a licensing checklist for dependencies.

**Word target:** 9,000.

**Stage 1 plan.**

1. **Judgment under uncertainty.** Decisions without complete information; reversibility; ethics. The chapter distinguishes a gamble from a managed risk.
2. **Responsibility.** Safety, privacy, accessibility, and honesty. Escalation is a professional skill, not a failure.
3. **Licensing and law.** Professional bodies, liability, and open-source licenses. The chapter gives engineering context, not legal advice.
4. **Mentorship and learning.** Feedback, deliberate practice, teaching, and career paths. Knowledge transfer is part of professional practice.
5. **AI assistance.** Disclosure, verification, ownership, and limits. A generated suggestion is a draft, not evidence.
6. **The debate.** Is software engineering a profession? Positions: licensing versus craft. Lesson: responsibility is the common ground, and it can be practiced before it is certified.

**Opening.** A deadline pressure to ship without a security review. Ask what a professional does, what evidence they record, and who is told.

**Feature box.** **The tradeoff.** A decision record for an ethical and technical tradeoff. The box shows the options, the stakeholders, and the consequence of each choice.

**Worked example.** A decision record for an ethical and technical tradeoff under deadline pressure. The example lists options, stakeholders, and consequences.

**Action checklist.** Five actions: name the stakeholders; list the options; state the harm; record the decision; set the review trigger.

**Visuals and tables.** No visual. No table.

**Exercises.** Write a responsibility checklist; review a license; plan a mentorship relationship; analyze a documented case.

**Further reading.** The ACM Code of Ethics; the Software Engineering Code of Ethics; Spinellis; a professionalism case collection. Select exact editions in Stage 3.

**Required modules.** Full computing genre set from §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

**Backward connection.** Chapter 23 organized the team; this chapter closes with the individual’s responsibility.

**Next-unit hand-off.** Closes the book; the companion volume supplies the theory behind the practice.

### 4.7 Stage 1 chapter-entry standard

Every chapter entry above implements this standard. A later revision must keep the fields and record the reason for any omission:

1. **Planned sections.** Four to seven numbered sections, each with a claim and the evidence or worked example it will use.
2. **Opening.** A concrete reader problem, documented case, or tested result that makes the question urgent; label a composite if one is used.
3. **Framing.** The system, language, version, environment, and scope the chapter assumes.
4. **Roadmap.** A paragraph that matches the final numbered sections.
5. **Feature box.** A 150–250-word code walkthrough, architecture decision, or measurement, led by **The code.**, **The tradeoff.**, or **The measure.**.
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

**File:** [back/00-appendix-a.md](back/00-appendix-a.md)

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

**File:** [back/01-appendix-b.md](back/01-appendix-b.md)

**Purpose.** Provide worked solutions for selected exercises from every chapter. The appendix is an answer key for self-study, not a complete solution manual.

**Contents:**

- A note on the answer-key policy: selected solutions, not all exercises.
- Worked solutions grouped by chapter, with the exercise number and the reasoning.
- Tested Python code and the environment for code-based solutions.
- A short rubric for open-ended practice tasks.

**Sizing key:** `exercises` (12 pages, 6,000 words).

**Data/visual dependencies:** none.

**Word target:** 6,000.

**Budget note.** The 12-page allowance is smaller than the theoretical volume’s 15-page key because the long worked example lives in Appendix C. It remains a selected-solution key, not a complete manual.

### 5.3 Appendix C — Worked Case Study: From Requirements to Operations

**File:** [back/02-appendix-c.md](back/02-appendix-c.md)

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

**File:** [back/03-appendix-d.md](back/03-appendix-d.md)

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

**File:** [back/04-glossary.md](back/04-glossary.md)

**Purpose.** Define the book’s specialized terms in a reader-facing reference. The glossary is named back matter, not an appendix.

**Contents:**

- A table of terms with a definition, the chapter where the term is introduced, and a related term where useful.
- A note on terms that different teams use differently.

**Sizing key:** `glossary` (6 pages, 3,000 words).

**Data/visual dependencies:** none.

**Word target:** 3,000.

### 5.6 Further Reading

**File:** [back/05-further-reading.md](back/05-further-reading.md)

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

These are the display tables planned for the book. Every table has an owner, a claim, and a source line. None uses an external dataset at Stage 1; the entries summarize methods, templates, or versioned practice. If a table later presents survey results, incident data, or benchmark measurements, it must gain a `data/<owner>/` record and be rebuilt from verified cells before drafting.

| Table | Owner | Claim | Caption and source | Data record | Status |
|---|---|---|---|---|---|
| **Ch. 2, Table 1** | Ch. 2, §2–§5 | Different requirement artifacts answer different questions. | “Table 1. Requirements artifacts and the questions they answer.” Source: the chapter’s comparison and the cited requirements text. | None; no external dataset. | `planned` |
| **Ch. 4, Table 1** | Ch. 4, §2–§5 | A metric is useful only when tied to a decision and a comparison. | “Table 1. Measurement frameworks, decisions, and failure modes.” Source: the chapter’s comparison and the cited delivery and measurement sources. | None; no external dataset. | `planned` |
| **Ch. 5, Table 1** | Ch. 5, §2 | Boundary quality can be assessed by stated symptoms of coupling and cohesion. | “Table 1. Symptoms of weak and strong module boundaries.” Source: the chapter’s synthesis and the cited design literature. | None; no external dataset. | `planned` |
| **Ch. 6, Table 1** | Ch. 6, §2 | Architecture tradeoffs become testable when expressed as quality-attribute scenarios. | “Table 1. A quality-attribute scenario template.” Source: the chapter’s template and the cited architecture text. | None; no external dataset. | `planned` |
| **Ch. 13, Table 1** | Ch. 13, §2–§5 | Each failure response has a cost and a failure mode. | “Table 1. Failure patterns, costs, and failure modes.” Source: the chapter’s comparison and the cited reliability sources. | None; no external dataset. | `planned` |
| **Ch. 15, Table 1** | Ch. 15, §1 | A threat model organizes assets, adversaries, boundaries, and controls. | “Table 1. A threat-model worksheet.” Source: the chapter’s template and the OWASP/STRIDE sources. | None; no external dataset. | `planned` |
| **Ch. 18, Table 1** | Ch. 18, §2 | Each CI/CD gate buys evidence at a cost in latency. | “Table 1. CI/CD gates, evidence, and latency cost.” Source: the chapter’s comparison and the cited delivery sources. | None; no external dataset. | `planned` |
| **App. D, Table 1** | Appendix D | The book’s examples share a reproducible tool set. | “Table 1. Toolchain matrix: tool, version, purpose, and chapter.” Source: the versions recorded during testing. | None; version table with source lines. | `planned` |

**Data register.** No `data/<owner>/` record is required at Stage 1. The tables are method summaries and templates, not measured series. If a chapter adds survey results, incident data, benchmark measurements, or a versioned comparison with external values, it must create the matching `data/<owner>/` directory in Stage 5, verify every cell, and add the table to this register before the manuscript table is drafted.

---

## 7. Visuals

The book registers **14 figures**, all original diagrams planned for the chapters. They are grayscale-safe, reflowable, and designed to remain legible at 3.5 inches. Every row in the table below has a matching row in [`visuals.md`](visuals.md), which carries the approved caption, alt text, rights basis, asset path, and production blocker. No figure is a photograph, a screenshot, or an AI-generated evidence image.

| Visual | Display | Owner | Title | Claim | Asset | Status |
|---|---|---|---|---|---|---|
| `ch01-figure-01` | Figure 1 | Ch. 1, §2 | The engineering feedback loop | Software engineering is a loop from requirement to operation and back. | `images/figures/figure-01.png` | `planned` |
| `ch02-figure-01` | Figure 2 | Ch. 2, §3 | From need to acceptance criteria | A requirement becomes testable when its acceptance criteria are explicit. | `images/figures/figure-02.png` | `planned` |
| `ch05-figure-01` | Figure 3 | Ch. 5, §2–§3 | A tangled graph and a refactored boundary | Dependency direction determines the cost of change. | `images/figures/figure-03.png` | `planned` |
| `ch06-figure-01` | Figure 4 | Ch. 6, §1 | A C4-style boundary view | Architecture is the set of boundaries that are expensive to change. | `images/figures/figure-04.png` | `planned` |
| `ch07-figure-01` | Figure 5 | Ch. 7, §3–§4 | Data and transaction boundaries | Schema and transaction boundaries determine what state changes can be atomic. | `images/figures/figure-05.png` | `planned` |
| `ch08-figure-01` | Figure 6 | Ch. 8, §3 | The API lifecycle | An API contract has a lifecycle that must be designed, not discovered. | `images/figures/figure-06.png` | `planned` |
| `ch09-figure-01` | Figure 7 | Ch. 9, §1–§2 | The cost of a future change | Readability and small units reduce the cost of future change. | `images/figures/figure-07.png` | `planned` |
| `ch10-figure-01` | Figure 8 | Ch. 10, §2 | A test portfolio | Different test levels catch different failures at different costs. | `images/figures/figure-08.png` | `planned` |
| `ch13-figure-01` | Figure 9 | Ch. 13, §2–§3 | Failure-response patterns | Timeouts, retries, circuit breakers, and bulkheads address different failure modes. | `images/figures/figure-09.png` | `planned` |
| `ch15-figure-01` | Figure 10 | Ch. 15, §1 | A threat-model boundary | A threat model names assets, adversaries, boundaries, and controls. | `images/figures/figure-10.png` | `planned` |
| `ch18-figure-01` | Figure 11 | Ch. 18, §2–§4 | The delivery pipeline | Each CI/CD gate buys evidence at a cost in latency. | `images/figures/figure-11.png` | `planned` |
| `ch20-figure-01` | Figure 12 | Ch. 20, §1–§4 | The incident timeline | Detection, mitigation, and recovery are distinct phases with different evidence. | `images/figures/figure-12.png` | `planned` |
| `ch21-figure-01` | Figure 13 | Ch. 21, §3 | A strangler-fig migration | Incremental replacement reduces the risk of a legacy migration. | `images/figures/figure-13.png` | `planned` |
| `ch23-figure-01` | Figure 14 | Ch. 23, §2–§4 | Team interaction modes | Team boundaries shape communication paths and therefore architecture. | `images/figures/figure-14.png` | `planned` |

**Visual policy.** Each figure earns its place by carrying a decision or a boundary that prose alone would make harder to follow. The program is deliberately small: one figure in most parts, with the rest concentrated where a structure or a timeline is the argument. Captions, alt text, and source lines live in [`visuals.md`](visuals.md) and will be repeated in the manuscript in Stage 2. Any figure that fails the six-question test in [`docs/visuals.md`](docs/visuals.md) is removed from both this table and the register before drafting.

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
- **Case studies:** label a composite; state the selection criteria; do not present one team’s experience as a general law. The running case is a composite, not a real organization; incident data is anonymized and cited.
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
| **Visual program** | 14 original figures, all `planned` in `visuals.md` | No third-party images are planned; every figure is produced for the book. |
| **Table program** | 8 display tables, all registered in §6 | Method summaries and templates; no external dataset is planned. |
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

### 9.5 Stage 1 completion and revision protocol

Stage 1 is complete. The 24 chapter entries, 14 visual rows, eight table entries, six parts, appendices, glossary, further reading, and budget are reconciled. The following rules govern any later revision:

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

The manifest is the complete seeded manuscript. Every path below is a link to the file; every file has a row in `status.md`. File names use a sequential two-digit prefix inside each directory; chapter numbers are global and need not match the local prefix.

| File | Unit | Notes |
|---|---|---|
| [front/00-introduction.md](front/00-introduction.md) | Introduction | 10,000 words; no preface. |
| [body/01-part/00-part-introduction.md](body/01-part/00-part-introduction.md) | Part 1 Introduction | 1,000 words. |
| [body/01-part/01-chapter-1.md](body/01-part/01-chapter-1.md) | Chapter 1 | From Program to Product. |
| [body/01-part/02-chapter-2.md](body/01-part/02-chapter-2.md) | Chapter 2 | Requirements and Discovery. |
| [body/01-part/03-chapter-3.md](body/01-part/03-chapter-3.md) | Chapter 3 | Planning and Estimation Under Uncertainty. |
| [body/01-part/04-chapter-4.md](body/01-part/04-chapter-4.md) | Chapter 4 | Measurement and Evidence. |
| [body/01-part/05-part-conclusion.md](body/01-part/05-part-conclusion.md) | Part 1 Conclusion | 500 words. |
| [body/02-part/00-part-introduction.md](body/02-part/00-part-introduction.md) | Part 2 Introduction | 1,000 words. |
| [body/02-part/01-chapter-5.md](body/02-part/01-chapter-5.md) | Chapter 5 | Modular Design. |
| [body/02-part/02-chapter-6.md](body/02-part/02-chapter-6.md) | Chapter 6 | Architecture and Quality Attributes. |
| [body/02-part/03-chapter-7.md](body/02-part/03-chapter-7.md) | Chapter 7 | Data and State. |
| [body/02-part/04-chapter-8.md](body/02-part/04-chapter-8.md) | Chapter 8 | APIs and Integration. |
| [body/02-part/05-part-conclusion.md](body/02-part/05-part-conclusion.md) | Part 2 Conclusion | 500 words. |
| [body/03-part/00-part-introduction.md](body/03-part/00-part-introduction.md) | Part 3 Introduction | 1,000 words. |
| [body/03-part/01-chapter-9.md](body/03-part/01-chapter-9.md) | Chapter 9 | Code That Lasts. |
| [body/03-part/02-chapter-10.md](body/03-part/02-chapter-10.md) | Chapter 10 | Testing Strategy. |
| [body/03-part/03-chapter-11.md](body/03-part/03-chapter-11.md) | Chapter 11 | Static Assurance and Review. |
| [body/03-part/04-chapter-12.md](body/03-part/04-chapter-12.md) | Chapter 12 | Debugging and Diagnosis. |
| [body/03-part/05-part-conclusion.md](body/03-part/05-part-conclusion.md) | Part 3 Conclusion | 500 words. |
| [body/04-part/00-part-introduction.md](body/04-part/00-part-introduction.md) | Part 4 Introduction | 1,000 words. |
| [body/04-part/01-chapter-13.md](body/04-part/01-chapter-13.md) | Chapter 13 | Designing for Failure. |
| [body/04-part/02-chapter-14.md](body/04-part/02-chapter-14.md) | Chapter 14 | Performance Engineering. |
| [body/04-part/03-chapter-15.md](body/04-part/03-chapter-15.md) | Chapter 15 | Security Engineering. |
| [body/04-part/04-chapter-16.md](body/04-part/04-chapter-16.md) | Chapter 16 | Privacy, Safety, and Responsible Software. |
| [body/04-part/05-part-conclusion.md](body/04-part/05-part-conclusion.md) | Part 4 Conclusion | 500 words. |
| [body/05-part/00-part-introduction.md](body/05-part/00-part-introduction.md) | Part 5 Introduction | 1,000 words. |
| [body/05-part/01-chapter-17.md](body/05-part/01-chapter-17.md) | Chapter 17 | Builds, Packages, and Environments. |
| [body/05-part/02-chapter-18.md](body/05-part/02-chapter-18.md) | Chapter 18 | Continuous Integration and Delivery. |
| [body/05-part/03-chapter-19.md](body/05-part/03-chapter-19.md) | Chapter 19 | Deployment and Infrastructure. |
| [body/05-part/04-chapter-20.md](body/05-part/04-chapter-20.md) | Chapter 20 | Observability and Incident Response. |
| [body/05-part/05-part-conclusion.md](body/05-part/05-part-conclusion.md) | Part 5 Conclusion | 500 words. |
| [body/06-part/00-part-introduction.md](body/06-part/00-part-introduction.md) | Part 6 Introduction | 1,000 words. |
| [body/06-part/01-chapter-21.md](body/06-part/01-chapter-21.md) | Chapter 21 | Maintenance and Legacy Systems. |
| [body/06-part/02-chapter-22.md](body/06-part/02-chapter-22.md) | Chapter 22 | Documentation and Knowledge. |
| [body/06-part/03-chapter-23.md](body/06-part/03-chapter-23.md) | Chapter 23 | Teams, Process, and Organization. |
| [body/06-part/04-chapter-24.md](body/06-part/04-chapter-24.md) | Chapter 24 | The Professional Engineer. |
| [body/06-part/05-part-conclusion.md](body/06-part/05-part-conclusion.md) | Part 6 Conclusion | 500 words; closes the book. |
| [back/00-appendix-a.md](back/00-appendix-a.md) | Appendix A | Engineering Templates and Checklists. |
| [back/01-appendix-b.md](back/01-appendix-b.md) | Appendix B | Selected Exercise Solutions. |
| [back/02-appendix-c.md](back/02-appendix-c.md) | Appendix C | Worked Case Study. |
| [back/03-appendix-d.md](back/03-appendix-d.md) | Appendix D | Toolchain and Environment Guide. |
| [back/04-glossary.md](back/04-glossary.md) | Glossary | Named back matter. |
| [back/05-further-reading.md](back/05-further-reading.md) | Further Reading | Named back matter; no index. |

**Stage 2 record.** The files were created in this order, each received its own outline entry, the chapter architecture headings, and a `seeded` row in `status.md`. Do not rename a file to repair a citation; repair the citation. Do not add a preface or index without updating this outline, `status.md`, and the budget.

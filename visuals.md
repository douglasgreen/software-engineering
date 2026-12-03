# Visual Register

**Status:** Stage 2. Fourteen interior figures are registered and planned; none is sourced or produced. The marketing cover is recorded separately in [`images/cover.md`](images/cover.md).

**Authority.** This file is the book-specific register of maps, figures, and images. The invariant visual system is [`docs/visuals.md`](docs/visuals.md). The book plan is [`outline.md`](outline.md). Data tables are recorded in the outline and in [`data/`](data/).

**Rule.** No map, figure, or image enters a part, chapter, appendix, or named back-matter file without a row here. A row is a promise; a missing asset at release is a blocker, not a detail. The marketing cover is outside this register: it is recorded in [`images/cover.md`](images/cover.md) and is not counted as an interior visual.

---

## 1. Register

| ID | Display | Type | Owner | Title | Claim | Coverage | Source keys | Rights | Asset | Caption | Alt | Status | Blocker |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ch01-figure-01` | Figure 1 | figure | Ch. 1, §2 | The engineering feedback loop | Software engineering is a loop from requirement to operation and back. | Conceptual; no data. | `ch01-feedback-loop` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-01.png` | Figure 1. The engineering feedback loop from requirement to operation. | A circular loop linking requirement, design, build, test, deploy, operate, and learn. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch02-figure-01` | Figure 2 | figure | Ch. 2, §3 | From need to acceptance criteria | A requirement becomes testable when its acceptance criteria are explicit. | Conceptual; no data. | `ch02-acceptance-trace` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-02.png` | Figure 2. From a stakeholder need to acceptance criteria and a test. | A chain from stakeholder need to user story, acceptance criteria, and an automated test. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch05-figure-01` | Figure 3 | figure | Ch. 5, §2–§3 | A tangled graph and a refactored boundary | Dependency direction determines the cost of change. | Conceptual; no data. | `ch05-boundary-refactor` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-03.png` | Figure 3. A tangled dependency graph and a refactored module boundary. | Two dependency graphs, one tangled and one with dependencies pointing toward a stable core. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch06-figure-01` | Figure 4 | figure | Ch. 6, §1 | A C4-style boundary view | Architecture is the set of boundaries that are expensive to change. | System context; conceptual. | `ch06-c4-context` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-04.png` | Figure 4. A C4-style view of a small service and its external boundaries. | A context diagram with a service in the center and users, a database, and an external API at the edges. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch07-figure-01` | Figure 5 | figure | Ch. 7, §3–§4 | Data and transaction boundaries | Schema and transaction boundaries determine what state changes can be atomic. | Conceptual; no data. | `ch07-transaction-boundary` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-05.png` | Figure 5. A data model with its transaction and consistency boundaries. | A schema diagram with tables and a shaded boundary showing which writes commit together. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch08-figure-01` | Figure 6 | figure | Ch. 8, §3 | The API lifecycle | An API contract has a lifecycle that must be designed, not discovered. | Conceptual; no data. | `ch08-api-lifecycle` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-06.png` | Figure 6. The lifecycle of an API contract from introduction to retirement. | A timeline from API introduction through versions and deprecation to retirement, with client impact notes. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch09-figure-01` | Figure 7 | figure | Ch. 9, §1–§2 | The cost of a future change | Readability and small units reduce the cost of future change. | Conceptual; no data. | `ch09-change-cost` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-07.png` | Figure 7. How code structure changes the cost of a future modification. | Two change paths, one through a large tangled function and one through small modules, with cost labels. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch10-figure-01` | Figure 8 | figure | Ch. 10, §2 | A test portfolio | Different test levels catch different failures at different costs. | Conceptual; no data. | `ch10-test-portfolio` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-08.png` | Figure 8. A test portfolio balancing feedback speed and confidence. | A layered diagram of unit, integration, contract, and end-to-end tests with speed and confidence axes. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch13-figure-01` | Figure 9 | figure | Ch. 13, §2–§3 | Failure-response patterns | Timeouts, retries, circuit breakers, and bulkheads address different failure modes. | Conceptual; no data. | `ch13-failure-patterns` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-09.png` | Figure 9. Failure-response patterns along a request path. | A request path with timeout, retry, circuit breaker, and bulkhead marked where each one acts. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch15-figure-01` | Figure 10 | figure | Ch. 15, §1 | A threat-model boundary | A threat model names assets, adversaries, boundaries, and controls. | Web service; conceptual. | `ch15-threat-model` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-10.png` | Figure 10. A threat-model boundary diagram for a web service. | A system boundary with assets inside and threats and controls marked at entry points. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch18-figure-01` | Figure 11 | figure | Ch. 18, §2–§4 | The delivery pipeline | Each CI/CD gate buys evidence at a cost in latency. | Conceptual; no data. | `ch18-delivery-pipeline` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-11.png` | Figure 11. A CI/CD pipeline with quality gates and rollback. | A pipeline from commit through tests, build, deploy, and verify, with a rollback path. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch20-figure-01` | Figure 12 | figure | Ch. 20, §1–§4 | The incident timeline | Detection, mitigation, and recovery are distinct phases with different evidence. | Conceptual; no data. | `ch20-incident-timeline` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-12.png` | Figure 12. An incident timeline from detection to recovery and review. | A horizontal timeline marking detection, acknowledgement, mitigation, recovery, and postmortem. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch21-figure-01` | Figure 13 | figure | Ch. 21, §3 | A strangler-fig migration | Incremental replacement reduces the risk of a legacy migration. | Conceptual; no data. | `ch21-strangler-fig` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-13.png` | Figure 13. A strangler-fig migration from a legacy system to a new service. | A legacy system beside a new service, with traffic gradually routed to the new path. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |
| `ch23-figure-01` | Figure 14 | figure | Ch. 23, §2–§4 | Team interaction modes | Team boundaries shape communication paths and therefore architecture. | Conceptual; no data. | `ch23-team-interactions` | Original diagram for this book; Copyright © 2026 Douglas S. Green. | `images/figures/figure-14.png` | Figure 14. Team interaction modes and the communication paths they create. | Three team boxes with collaboration, service, and platform interaction arrows. | `planned` | Produce SVG master and PNG asset; verify grayscale and 3.5-inch legibility. |

### Field guide

| Field | Meaning |
|---|---|
| `ID` | Stable planning ID, for example `ch06-figure-01`. Never reuse it. |
| `Display` | Printed number, for example `Figure 4`. |
| `Type` | `figure`, `diagram`, `chart`, or `image`. |
| `Owner` | Owning chapter and section. |
| `Title` | Short display title. |
| `Claim` | The argument the visual supports, in one sentence. |
| `Coverage` | The system, version, environment, or period shown. |
| `Source keys` | Note keys or production source keys for the data or object. |
| `Rights` | Rights basis, license, permission status, and required credit. |
| `Asset` | Publication asset path. |
| `Caption` | The approved caption text. |
| `Alt` | The approved alt text, 140 characters or fewer. |
| `Status` | `planned`, `sourced`, `produced`, or `verified`. |
| `Blocker` | The next unresolved production or rights issue. |

Use book-wide sequences for figures and images. Number tables within their owning part, chapter, appendix, or named back-matter file: “Ch. 6, Table 1”, “App. D, Table 2”, “Glossary, Table 1”.

---

## 2. Visual program

The program is deliberately small: one figure in most parts, concentrated where a boundary, a timeline, or a feedback loop carries the argument. Every figure below is original to the book and is planned, not sourced.

| Part | Figures | Purpose |
|---|---|---|
| Part 1 | Figures 1–2 | Feedback loop, requirements trace. |
| Part 2 | Figures 3–6 | Boundaries, architecture, data, API lifecycle. |
| Part 3 | Figures 7–8 | Change cost, test portfolio. |
| Part 4 | Figures 9–10 | Failure patterns, threat model. |
| Part 5 | Figures 11–12 | Delivery pipeline, incident timeline. |
| Part 6 | Figures 13–14 | Strangler fig, team interactions. |

**Design constraints:**

- Reflowable and grayscale-safe; color never carries the only distinction.
- Legible at 3.5 inches wide on a small Kindle screen.
- Text is in the HTML caption, not baked into the image.
- No AI-generated diagram is presented as verified evidence; an illustration is labeled as an illustration.
- Every promised visual has a caption, source line, alt text, and rights basis.

---

## 3. Numbering and files

- **Figures and images:** book-wide sequences: Figure 1, Figure 2, Image 1.
- **Tables:** per owning unit: Ch. 12, Table 1; App. D, Table 2.
- **Stable IDs:** `ch06-figure-01`, `app-d-figure-01`.
- **Files:** lowercase, two-digit sequence, hyphen: `figure-01.png`, `image-01.jpg`.
- **Folders:** editable masters in `images/source/`; publication assets in `images/figures/` or `images/photos/`.
- **References:** from `front/` or `back/`, use `../images/figures/figure-01.png`; from `body/NN-part/`, use `../../images/figures/figure-01.png`.

See [`docs/visuals.md`](docs/visuals.md#4-numbering-and-file-layout) for the full layout and [`docs/kindle.md`](docs/kindle.md#7-images-maps-and-charts) for the KDP limits.

---

## 4. Production status

| Status | Meaning | Count |
|---|---|---:|
| `planned` | Registered; no source or asset yet. | 14 |
| `sourced` | Data or object identified; rights basis recorded. | 0 |
| `produced` | Editable master and publication asset exist. | 0 |
| `verified` | Caption, alt text, source line, credit, rights, and rendered check are complete. | 0 |

Update the counts when a row changes status. The counts are a convenience, not a substitute for the register.

---

## 5. Adding a visual

1. Apply the six-question test in [`docs/visuals.md`](docs/visuals.md#2-does-the-visual-earn-its-place).
2. Add a row here with the ID, display number, owner, claim, coverage, source, rights, asset path, caption, alt text, status, and blocker.
3. Put the editable master in `images/source/` and the publication asset in the correct subfolder.
4. Add the HTML figure block to the manuscript with the caption, source line, credit, and alt text.
5. Test at 3.5 inches and in grayscale. Build the EPUB and PDF and inspect the rendered page.
6. Update the row to `verified` only when the caption, alt text, rights, source line, and rendered check are complete.

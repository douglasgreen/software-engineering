# Book Status

**Current stage:** 2 — Seed every manuscript file (complete)

**Last updated:** December 3, 2026

**Next action:** Stage 3 — research each unit. Begin with the Introduction and Part 1; do not draft prose until the evidence trail is usable.

**Authority.** This file is the current state. [`outline.md`](outline.md) is the plan. [`visuals.md`](visuals.md) is the visual register. The status vocabulary and stage gates are in [`docs/writing-process.md`](docs/writing-process.md#13-status-vocabulary).

---

## 1. Stage tracker

| Stage | Status | Evidence | Next gate |
|---:|---|---|---|
| **0** Set up the book | Complete | `metadata.yaml`, `README.md`, `outline.md`, `status.md`, and `visuals.md` are configured for *The Craft of Software Engineering*. | — |
| **1** Plan the book | Complete | Every planned manuscript file has a Stage 1 outline entry. All 24 chapters have numbered sections, openings, feature boxes, debates, worked examples, action checklists, visuals/tables, exercises, further reading, and connections. The 14 figures and 8 display-table entries are registered; the budget and companion boundary reconcile. | — |
| **2** Seed every manuscript file | Complete | All 43 planned files exist under `front/`, `body/`, and `back/`; each contains its outline entry and chapter architecture; `make check --strict` and `make test` pass; the EPUB builds and passes EPUBCheck. | Stage 3 research. |
| **3** Research each unit | Not started | — | Begin with the Introduction and Part 1. |
| **4** Draft the prose | Not started | — | Research must be usable first. |
| **5** Build the data tables | Not started | No external dataset is planned. | Confirm the table register; create any needed `data/<owner>/` records. |
| **6** Produce the visuals | Not started | All 14 figures are `planned`; no asset exists. | Produce, verify, and re-render each registered figure. |
| **7** Check each unit | Not started | — | Draft must be complete. |
| **8** Integrate the book | Not started | — | Unit checks must be complete. |
| **9** Build and release | Not started | — | Integration must be complete; recheck KDP sources before upload (source snapshot 2026-11, not yet rechecked). |

---

## 2. Manuscript files

All 43 planned manuscript files are seeded. Each file contains its own outline entry, the chapter architecture, and placeholders for the modules that Stage 3 and Stage 4 will fill. No prose has been drafted.

| File | Title | Status | Last review | Review scope | Blockers |
|---|---|---|---|---|---|
| [`front/00-introduction.md`](front/00-introduction.md) | Introduction | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/01-part/00-part-introduction.md`](body/01-part/00-part-introduction.md) | Part 1 Introduction | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/01-part/01-chapter-1.md`](body/01-part/01-chapter-1.md) | Chapter 1 — From Program to Product | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/01-part/02-chapter-2.md`](body/01-part/02-chapter-2.md) | Chapter 2 — Requirements and Discovery | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/01-part/03-chapter-3.md`](body/01-part/03-chapter-3.md) | Chapter 3 — Planning and Estimation Under Uncertainty | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/01-part/04-chapter-4.md`](body/01-part/04-chapter-4.md) | Chapter 4 — Measurement and Evidence | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/01-part/05-part-conclusion.md`](body/01-part/05-part-conclusion.md) | Part 1 Conclusion | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/02-part/00-part-introduction.md`](body/02-part/00-part-introduction.md) | Part 2 Introduction | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/02-part/01-chapter-5.md`](body/02-part/01-chapter-5.md) | Chapter 5 — Modular Design | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/02-part/02-chapter-6.md`](body/02-part/02-chapter-6.md) | Chapter 6 — Architecture and Quality Attributes | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/02-part/03-chapter-7.md`](body/02-part/03-chapter-7.md) | Chapter 7 — Data and State | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/02-part/04-chapter-8.md`](body/02-part/04-chapter-8.md) | Chapter 8 — APIs and Integration | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/02-part/05-part-conclusion.md`](body/02-part/05-part-conclusion.md) | Part 2 Conclusion | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/03-part/00-part-introduction.md`](body/03-part/00-part-introduction.md) | Part 3 Introduction | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/03-part/01-chapter-9.md`](body/03-part/01-chapter-9.md) | Chapter 9 — Code That Lasts | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/03-part/02-chapter-10.md`](body/03-part/02-chapter-10.md) | Chapter 10 — Testing Strategy | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/03-part/03-chapter-11.md`](body/03-part/03-chapter-11.md) | Chapter 11 — Static Assurance and Review | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/03-part/04-chapter-12.md`](body/03-part/04-chapter-12.md) | Chapter 12 — Debugging and Diagnosis | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/03-part/05-part-conclusion.md`](body/03-part/05-part-conclusion.md) | Part 3 Conclusion | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/04-part/00-part-introduction.md`](body/04-part/00-part-introduction.md) | Part 4 Introduction | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/04-part/01-chapter-13.md`](body/04-part/01-chapter-13.md) | Chapter 13 — Designing for Failure | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/04-part/02-chapter-14.md`](body/04-part/02-chapter-14.md) | Chapter 14 — Performance Engineering | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/04-part/03-chapter-15.md`](body/04-part/03-chapter-15.md) | Chapter 15 — Security Engineering | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/04-part/04-chapter-16.md`](body/04-part/04-chapter-16.md) | Chapter 16 — Privacy, Safety, and Responsible Software | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/04-part/05-part-conclusion.md`](body/04-part/05-part-conclusion.md) | Part 4 Conclusion | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/05-part/00-part-introduction.md`](body/05-part/00-part-introduction.md) | Part 5 Introduction | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/05-part/01-chapter-17.md`](body/05-part/01-chapter-17.md) | Chapter 17 — Builds, Packages, and Environments | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/05-part/02-chapter-18.md`](body/05-part/02-chapter-18.md) | Chapter 18 — Continuous Integration and Delivery | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/05-part/03-chapter-19.md`](body/05-part/03-chapter-19.md) | Chapter 19 — Deployment and Infrastructure | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/05-part/04-chapter-20.md`](body/05-part/04-chapter-20.md) | Chapter 20 — Observability and Incident Response | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/05-part/05-part-conclusion.md`](body/05-part/05-part-conclusion.md) | Part 5 Conclusion | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/06-part/00-part-introduction.md`](body/06-part/00-part-introduction.md) | Part 6 Introduction | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/06-part/01-chapter-21.md`](body/06-part/01-chapter-21.md) | Chapter 21 — Maintenance and Legacy Systems | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/06-part/02-chapter-22.md`](body/06-part/02-chapter-22.md) | Chapter 22 — Documentation and Knowledge | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/06-part/03-chapter-23.md`](body/06-part/03-chapter-23.md) | Chapter 23 — Teams, Process, and Organization | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/06-part/04-chapter-24.md`](body/06-part/04-chapter-24.md) | Chapter 24 — The Professional Engineer | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`body/06-part/05-part-conclusion.md`](body/06-part/05-part-conclusion.md) | Part 6 Conclusion | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`back/00-appendix-a.md`](back/00-appendix-a.md) | Appendix A — Engineering Templates and Checklists | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`back/01-appendix-b.md`](back/01-appendix-b.md) | Appendix B — Selected Exercise Solutions | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`back/02-appendix-c.md`](back/02-appendix-c.md) | Appendix C — Worked Case Study: From Requirements to Operations | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`back/03-appendix-d.md`](back/03-appendix-d.md) | Appendix D — Toolchain and Environment Guide | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`back/04-glossary.md`](back/04-glossary.md) | Glossary | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |
| [`back/05-further-reading.md`](back/05-further-reading.md) | Further Reading | `seeded` | December 3, 2026 | Stage 2 structural seed | None; Stage 3 research pending. |

No preface and no index are planned. The Introduction is `front/00-introduction.md`; no renumbering is needed. The appendix program is four appendices (A Engineering Templates and Checklists; B Selected Exercise Solutions; C Worked Case Study; D Toolchain and Environment Guide), a glossary, and a further-reading guide.

The authoritative stage vocabulary is `planned`, `seeded`, `researched`, `drafted`, `checked`, `integrated`, `released`. A substantive later change reopens the affected status.

**Expected checker state.** `make check --strict` passes with all 43 files present and linked. `make budget` reports the seeded word count far below the drafting targets; that is expected until Stage 4 and is not a Stage 2 failure. The Stage 2 gate is structural, not a word-count gate.

---

## 3. Data production

| Dataset | Owner | Status | Printed table | Blockers |
|---|---|---|---|---|
| — | — | `not_started` | — | No external dataset is planned. The display tables in outline §6 are conceptual summaries or templates. |

Data status vocabulary: `not_started`, `unverified`, `verified`, `n_a`, `not_applicable`, `pending_image`, `pending_paywall`, `pending_print`, `reserve`, or another documented `pending_*` status. See [`docs/data.md`](docs/data.md#6-status-vocabulary).

---

## 4. Visual production

| Visual | Owner | Status | Blockers |
|---|---|---|---|
| `ch01-figure-01` | Ch. 1, §2 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch02-figure-01` | Ch. 2, §3 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch05-figure-01` | Ch. 5, §2–§3 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch06-figure-01` | Ch. 6, §1 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch07-figure-01` | Ch. 7, §3–§4 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch08-figure-01` | Ch. 8, §3 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch09-figure-01` | Ch. 9, §1–§2 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch10-figure-01` | Ch. 10, §2 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch13-figure-01` | Ch. 13, §2–§3 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch15-figure-01` | Ch. 15, §1 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch18-figure-01` | Ch. 18, §2–§4 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch20-figure-01` | Ch. 20, §1–§4 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch21-figure-01` | Ch. 21, §3 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |
| `ch23-figure-01` | Ch. 23, §2–§4 | `planned` | Produce the SVG master and PNG asset; verify caption, alt text, rights, and grayscale legibility. |

The marketing cover is not an interior visual. It is recorded in [`images/cover.md`](images/cover.md) and is excluded from this table and from `visuals.md` counts. No cover asset exists yet.

Visual status vocabulary: `planned`, `sourced`, `produced`, `verified`. See [`docs/visuals.md`](docs/visuals.md#3-the-visual-register).

---

## 5. Open decisions and blockers

| Item | Decision or blocker | Owner | Next action |
|---|---|---|---|
| **Stage 2 gate** | Met: all 43 planned files exist, contain their outline entries, and pass `make check --strict`. | Author | Begin Stage 3 research. |
| **Companion boundary** | §1.7 of the outline fixes the division of coverage with *The Shape of Computation*. Every chapter has a companion anchor; the anchors and topic ledger were reconciled on December 1, 2026. | Author | Recheck chapter anchors and the topic ledger at integration. |
| **Manuscript** | All 43 files are seeded, not researched or drafted. | Author | Begin Stage 3 with the Introduction and Part 1; keep the outline entry in each file until the research replaces it. |
| **Visual program** | 14 original figures are registered as `planned`. | Author | Produce the assets in Stage 6; verify grayscale, 3.5-inch legibility, captions, and alt text. |
| **Data program** | No external dataset is planned; all tables are conceptual or template-based. | Author | Confirm during research; if measured values are added, create the matching `data/<owner>/` record. |
| **Sources and editions** | Chapter entries name the kinds of works to consult; exact editions and citations are not yet selected. | Author | Select and verify sources in Stage 3. |
| **Python and tool versions** | Python 3.12 or later; other languages where they clarify a point. | Author | Record the exact version and environment for every tested listing. |
| **Cover** | No cover asset exists. The EPUB builds without one; KDP adds a marketing cover. | Author | Add `images/cover.jpg` and update `metadata.yaml` before release. |
| **Rights** | Manuscript Copyright © 2026 Douglas S. Green; the template remains CC0. | Author | Record the rights basis for every third-party quotation, code sample, or image. |
| **Budget drift** | The seeded files are far below the drafting targets; `make budget` will report drift until Stage 4. Do not change the plan budget to match the seed. | Author | Reconcile the draft with the budget at Stage 4 and again at Stage 8. |
| **Kindle Previewer** | Not run; the manuscript is seeded but not drafted. | Production | Run Kindle Previewer 4 or KDP Online Previewer at release. |
| **KDP source recheck** | Source snapshot is 2026-11 (KPG 2026.3 and the November 2026 KDP reference); live pages have not been rechecked since compilation. | Production | Recheck the KDP Help pages and guidelines before upload; record the date here and in `docs/kindle.md`. |

---

## 6. Change log

| Date | Change | Stage affected |
|---|---|---|
| December 3, 2026 | Stage 2 complete: seeded all 43 manuscript files from the Stage 1 outline; linked every manuscript path from `outline.md` and `status.md`; updated every file status to `seeded`. No prose drafted, no assets produced, no data records created. | 2 |
| December 1, 2026 | Planning reconciliation with *The Shape of Computation*: clarified that Part 6 pairs positionally but not topically, added the open-problems/frontiers row to the topic ledger, made the anchor rule explicit, aligned the feature-box label standard with the chapters, added reciprocal companion anchors where the theoretical volume already points here, and recorded the answer-key budget rationale. No chapter, figure, table, or budget counts changed. | 1 |
| November 30, 2026 | Stage 1 complete: expanded all 24 chapter entries with numbered sections, openings, feature boxes, debates, worked examples, action checklists, visuals/tables, exercises, further reading, and connections; registered 14 figures in `visuals.md`; added 8 display-table entries; updated the status skeleton and README. No manuscript files seeded. | 1 |
| November 30, 2026 | Stage 0 setup: selected the title *The Craft of Software Engineering*, configured `metadata.yaml`, replaced the template README, wrote the six-part/24-chapter basic outline with the companion boundary and budget, reset `status.md`, and reset `visuals.md`. Removed the demonstration manuscript so no sample book remains. | 0 |

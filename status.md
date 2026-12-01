# Book Status

**Current stage:** 1 — Plan the book (complete)

**Last updated:** December 1, 2026

**Next action:** Stage 2 — seed every manuscript file from the Stage 1 outline. Do not draft prose yet.

**Authority.** This file is the current state. [`outline.md`](outline.md) is the plan. [`visuals.md`](visuals.md) is the visual register. The status vocabulary and stage gates are in [`docs/writing-process.md`](docs/writing-process.md#13-status-vocabulary).

---

## 1. Stage tracker

| Stage | Status | Evidence | Next gate |
|---:|---|---|---|
| **0** Set up the book | Complete | `metadata.yaml`, `README.md`, `outline.md`, `status.md`, and `visuals.md` are configured for *The Craft of Software Engineering*. | — |
| **1** Plan the book | Complete | Every planned manuscript file has a Stage 1 outline entry. All 24 chapters have numbered sections, openings, feature boxes, debates, worked examples, action checklists, visuals/tables, exercises, further reading, and connections. The 14 figures and 8 display-table entries are registered; the budget and companion boundary reconcile. | Stage 2 seeds the files. |
| **2** Seed every manuscript file | Not started | No manuscript files exist. | Every planned file exists, contains its outline entry, and passes `make check --strict`. |
| **3** Research each unit | Not started | — | The Stage 2 manuscript must exist first. |
| **4** Draft the prose | Not started | — | Research must be usable first. |
| **5** Build the data tables | Not started | No external dataset is planned. | Confirm the table register; create any needed `data/<owner>/` records. |
| **6** Produce the visuals | Not started | All 14 figures are `planned`; no asset exists. | Produce, verify, and re-render each registered figure. |
| **7** Check each unit | Not started | — | Draft must be complete. |
| **8** Integrate the book | Not started | — | Unit checks must be complete. |
| **9** Build and release | Not started | — | Integration must be complete; recheck KDP sources before upload (source snapshot 2026-11, not yet rechecked). |

---

## 2. Manuscript files

**No manuscript files are seeded.** The following Stage 1 skeleton lists every planned file. Stage 2 creates each file, copies its outline entry into it, and changes the status to `seeded`.

| File | Title | Status | Last review | Review scope | Blockers |
|---|---|---|---|---|---|
| `front/00-introduction.md` | Introduction | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/01-part/00-part-introduction.md` | Part 1 Introduction | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/01-part/01-chapter-1.md` | Chapter 1 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/01-part/02-chapter-2.md` | Chapter 2 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/01-part/03-chapter-3.md` | Chapter 3 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/01-part/04-chapter-4.md` | Chapter 4 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/01-part/05-part-conclusion.md` | Part 1 Conclusion | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/02-part/00-part-introduction.md` | Part 2 Introduction | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/02-part/01-chapter-5.md` | Chapter 5 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/02-part/02-chapter-6.md` | Chapter 6 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/02-part/03-chapter-7.md` | Chapter 7 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/02-part/04-chapter-8.md` | Chapter 8 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/02-part/05-part-conclusion.md` | Part 2 Conclusion | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/03-part/00-part-introduction.md` | Part 3 Introduction | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/03-part/01-chapter-9.md` | Chapter 9 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/03-part/02-chapter-10.md` | Chapter 10 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/03-part/03-chapter-11.md` | Chapter 11 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/03-part/04-chapter-12.md` | Chapter 12 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/03-part/05-part-conclusion.md` | Part 3 Conclusion | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/04-part/00-part-introduction.md` | Part 4 Introduction | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/04-part/01-chapter-13.md` | Chapter 13 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/04-part/02-chapter-14.md` | Chapter 14 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/04-part/03-chapter-15.md` | Chapter 15 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/04-part/04-chapter-16.md` | Chapter 16 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/04-part/05-part-conclusion.md` | Part 4 Conclusion | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/05-part/00-part-introduction.md` | Part 5 Introduction | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/05-part/01-chapter-17.md` | Chapter 17 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/05-part/02-chapter-18.md` | Chapter 18 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/05-part/03-chapter-19.md` | Chapter 19 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/05-part/04-chapter-20.md` | Chapter 20 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/05-part/05-part-conclusion.md` | Part 5 Conclusion | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/06-part/00-part-introduction.md` | Part 6 Introduction | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/06-part/01-chapter-21.md` | Chapter 21 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/06-part/02-chapter-22.md` | Chapter 22 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/06-part/03-chapter-23.md` | Chapter 23 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/06-part/04-chapter-24.md` | Chapter 24 | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `body/06-part/05-part-conclusion.md` | Part 6 Conclusion | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `back/00-appendix-a.md` | Appendix A | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `back/01-appendix-b.md` | Appendix B | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `back/02-appendix-c.md` | Appendix C | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `back/03-appendix-d.md` | Appendix D | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `back/04-glossary.md` | Glossary | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |
| `back/05-further-reading.md` | Further Reading | `planned` | — | — | Stage 2: seed the file from the Stage 1 outline entry. |

No preface and no index are planned. The Introduction is `front/00-introduction.md`; no renumbering is needed. The appendix program is four appendices (A Engineering Templates and Checklists; B Selected Exercise Solutions; C Worked Case Study; D Toolchain and Environment Guide), a glossary, and a further-reading guide.

The authoritative stage vocabulary is `planned`, `seeded`, `researched`, `drafted`, `checked`, `integrated`, `released`. A substantive later change reopens the affected status.

**Expected checker state.** Because no manuscript files exist, `make check` will report missing Introduction, part, chapter, and appendix files. That is the Stage 2 gate, not a Stage 1 failure.

---

## 3. Data production

| Dataset | Owner | Status | Printed table | Blockers |
|---|---|---|---|---|
| — | — | `not_started` | — | No external dataset is planned at Stage 1. The display tables in outline §6 are conceptual summaries or templates. |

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
| **Stage 1 gate** | Met: every planned file has an outline entry; the 14 figures and 8 table entries are registered; the budget reconciles. | Author | Begin Stage 2 seeding. |
| **Companion boundary** | §1.7 of the outline fixes the division of coverage with *The Shape of Computation*. Every chapter has a companion anchor; the anchors and topic ledger were reconciled on December 1, 2026. | Author | Recheck chapter anchors and the topic ledger at integration. |
| **Manuscript** | No files are seeded. | Author | Create every planned file in Stage 2; do not draft prose before the skeleton passes. |
| **Visual program** | 14 original figures are registered as `planned`. | Author | Produce the assets in Stage 6; verify grayscale, 3.5-inch legibility, captions, and alt text. |
| **Data program** | No external dataset is planned; all tables are conceptual or template-based. | Author | Confirm during research; if measured values are added, create the matching `data/<owner>/` record. |
| **Sources and editions** | Chapter entries name the kinds of works to consult; exact editions and citations are not yet selected. | Author | Select and verify sources in Stage 3. |
| **Python and tool versions** | Python 3.12 or later; other languages where they clarify a point. | Author | Record the exact version and environment for every tested listing. |
| **Cover** | No cover asset exists. The EPUB builds without one; KDP adds a marketing cover. | Author | Add `images/cover.jpg` and update `metadata.yaml` before release. |
| **Rights** | Manuscript Copyright © 2026 Douglas S. Green; the template remains CC0. | Author | Record the rights basis for every third-party quotation, code sample, or image. |
| **Kindle Previewer** | Not run; no manuscript exists. | Production | Run Kindle Previewer 4 or KDP Online Previewer at release. |
| **KDP source recheck** | Source snapshot is 2026-11 (KPG 2026.3 and the November 2026 KDP reference); live pages have not been rechecked since compilation. | Production | Recheck the KDP Help pages and guidelines before upload; record the date here and in `docs/kindle.md`. |

---

## 6. Change log

| Date | Change | Stage affected |
|---|---|---|
| December 1, 2026 | Planning reconciliation with *The Shape of Computation*: clarified that Part 6 pairs positionally but not topically, added the open-problems/frontiers row to the topic ledger, made the anchor rule explicit, aligned the feature-box label standard with the chapters, added reciprocal companion anchors where the theoretical volume already points here, and recorded the answer-key budget rationale. No chapter, figure, table, or budget counts changed. | 1 |
| November 30, 2026 | Stage 1 complete: expanded all 24 chapter entries with numbered sections, openings, feature boxes, debates, worked examples, action checklists, visuals/tables, exercises, further reading, and connections; registered 14 figures in `visuals.md`; added 8 display-table entries; updated the status skeleton and README. No manuscript files seeded. | 1 |
| November 30, 2026 | Stage 0 setup: selected the title *The Craft of Software Engineering*, configured `metadata.yaml`, replaced the template README, wrote the six-part/24-chapter basic outline with the companion boundary and budget, reset `status.md`, and reset `visuals.md`. Removed the demonstration manuscript so no sample book remains. | 0 |

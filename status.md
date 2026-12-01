# Book Status

**Current stage:** 0 — Set up the book (complete)

**Last updated:** November 30, 2026

**Next action:** Stage 1 — expand the basic outline into complete part and chapter entries. Do not seed manuscript files yet.

**Authority.** This file is the current state. [`outline.md`](outline.md) is the plan. [`visuals.md`](visuals.md) is the visual register. The status vocabulary and stage gates are in [`docs/writing-process.md`](docs/writing-process.md#13-status-vocabulary).

---

## 1. Stage tracker

| Stage | Status | Evidence | Next gate |
|---:|---|---|---|
| **0** Set up the book | Complete | `metadata.yaml`, `README.md`, `outline.md`, `status.md`, and `visuals.md` are configured for *The Craft of Software Engineering*. The outline fixes the title, author, genre, six parts, 24 chapters, appendices, glossary, further reading, companion boundary, and budget. | — |
| **1** Plan the book | Not started | The basic outline exists, but the chapter briefs do not yet have planned sections, openings, feature boxes, debates, implications, worked examples, checklists, exercises, visual/table plans, or bridges. | Every manuscript file has a complete outline entry; counts, appendices, back matter, visual/data programs, and budget reconcile. |
| **2** Seed every manuscript file | Not started | No manuscript files exist. | Every planned file exists, contains its outline entry, and passes `make check --strict`. |
| **3** Research each unit | Not started | — | The Stage 2 manuscript must exist first. |
| **4** Draft the prose | Not started | — | Research must be usable first. |
| **5** Build the data tables | Not started | No external dataset is planned at Stage 0. | Confirm the table program; create any needed `data/<owner>/` records. |
| **6** Produce the visuals | Not started | No interior visual is registered or promised. | Register the visual program in `visuals.md` during Stage 1. |
| **7** Check each unit | Not started | — | Draft must be complete. |
| **8** Integrate the book | Not started | — | Unit checks must be complete. |
| **9** Build and release | Not started | — | Integration must be complete; recheck KDP sources before upload (source snapshot 2026-11, not yet rechecked). |

---

## 2. Manuscript files

**No manuscript files are seeded.** The template demonstration manuscript has been removed so the repository contains the Stage 0 plan rather than a sample book. The complete target manifest is in [`outline.md`](outline.md#10-manuscript-manifest). Stage 2 creates the files and adds one row per file here.

| Unit group | Planned files | Status | Blocker |
|---|---:|---|---|
| Introduction | 1 | `planned` | Expand the Introduction entry in Stage 1. |
| Part introductions | 6 | `planned` | Expand each part entry in Stage 1. |
| Chapters | 24 | `planned` | Expand each chapter brief in Stage 1. |
| Part conclusions | 6 | `planned` | Expand each part entry in Stage 1. |
| Appendices | 4 | `planned` | Confirm the templates, answer key, case study, and toolchain plans in Stage 1. |
| Glossary | 1 | `planned` | Build the term list with the chapters. |
| Further reading | 1 | `planned` | Build the annotated list with the chapters. |

No preface and no index are planned. The Introduction is `front/00-introduction.md`; no renumbering is needed.

The authoritative stage vocabulary is `planned`, `seeded`, `researched`, `drafted`, `checked`, `integrated`, `released`. A substantive later change reopens the affected status.

**Expected checker state.** Because no manuscript files exist, `make check` will report missing Introduction, part, chapter, and appendix files. That is the Stage 2 gate, not a Stage 0 failure. Do not claim a passing structural check until the manuscript is seeded.

---

## 3. Data production

| Dataset | Owner | Status | Printed table | Blockers |
|---|---|---|---|---|
| — | — | `not_started` | — | No external dataset is planned at Stage 0. Appendix D’s version table uses source lines; survey or incident data would need a record. |

Data status vocabulary: `not_started`, `unverified`, `verified`, `n_a`, `not_applicable`, `pending_image`, `pending_paywall`, `pending_print`, `reserve`, or another documented `pending_*` status. See [`docs/data.md`](docs/data.md#6-status-vocabulary).

---

## 4. Visual production

| Visual | Owner | Status | Blockers |
|---|---|---|---|
| — | — | — | No interior visual is registered or promised. Stage 1 selects the visual program. |

The marketing cover is not an interior visual. It is recorded in [`images/cover.md`](images/cover.md) and is excluded from this table and from `visuals.md` counts. No cover asset exists yet.

Visual status vocabulary: `planned`, `sourced`, `produced`, `verified`. See [`docs/visuals.md`](docs/visuals.md#3-the-visual-register).

---

## 5. Open decisions and blockers

| Item | Decision or blocker | Owner | Next action |
|---|---|---|---|
| **Companion boundary** | §1.7 of the outline fixes the division of coverage with *The Shape of Computation*. | Author | Check every Stage 1 chapter entry for a companion anchor and a do-not-duplicate note. |
| **Chapter and part count** | 24 chapters in six parts, medium band. | Author | Keep unless a coverage audit justifies a change; if changed, rerun the estimator and update the outline, status, and manifest. |
| **Appendix program** | A Engineering Templates and Checklists; B Selected Exercise Solutions; C Worked Case Study; D Toolchain and Environment Guide. | Author | Confirm contents, sizing keys, and answer-key policy in Stage 1. |
| **Named back matter** | Glossary and further reading; no index; no preface. | Author | Build the glossary and reading list with the chapters. |
| **Visual program** | No visual registered. Candidate figures are listed in outline §7. | Author | Apply the six-question test in Stage 1 and register only the figures that earn their place. |
| **Data program** | No external dataset planned. | Author | Confirm that the worked case study needs no data record; create one if measured values are added. |
| **Python baseline** | Python 3.12 or later; other languages where they clarify a point. | Author | Record the exact version and environment for each tested listing. |
| **Rights** | Manuscript Copyright © 2026 Douglas S. Green; the template remains CC0. | Author | Record the rights basis for every third-party quotation, code sample, or image. |
| **Cover** | No cover asset exists. The EPUB builds without one; KDP adds a marketing cover. | Author | Add `images/cover.jpg` and update `metadata.yaml` before release. |
| **Kindle Previewer** | Not run; no manuscript exists. | Production | Run Kindle Previewer 4 or KDP Online Previewer at release. |
| **KDP source recheck** | Source snapshot is 2026-11 (KPG 2026.3 and the November 2026 KDP reference); live pages have not been rechecked since compilation. | Production | Recheck the KDP Help pages and guidelines before upload; record the date here and in `docs/kindle.md`. |

---

## 6. Change log

| Date | Change | Stage affected |
|---|---|---|
| November 30, 2026 | Stage 0 setup: selected the title *The Craft of Software Engineering*, configured `metadata.yaml`, replaced the template README, wrote the six-part/24-chapter basic outline with the companion boundary and budget, reset `status.md`, and reset `visuals.md`. Removed the demonstration manuscript so no sample book remains. | 0 |

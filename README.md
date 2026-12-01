# The Craft of Software Engineering

*A Practical Foundation for Software Developers*

**Douglas S. Green**

This is the planning repository for a book about the practice of software engineering: how professional developers turn uncertain requirements into software that can be designed, verified, delivered, operated, and changed. It is written for working developers, technical leads, and engineers taking on engineering responsibility.

## Companion volume

This book is the practical half of a two-volume pair. Its companion is *The Shape of Computation: A Theoretical Foundation for Software Developers*, a separate repository and manuscript.

The division of coverage is explicit:

- **This volume** owns requirements, planning, measurement, modular design, architecture, data design, APIs, code quality, testing practice, static assurance, debugging, reliability, performance engineering, security engineering, privacy and responsible software, builds, CI/CD, deployment, observability, incidents, maintenance, documentation, teams, and professional practice.
- **The companion** owns models of computation, computability, semantics, logic and specification, types, verification theory, algorithm analysis, complexity, information, randomness, cryptographic foundations, learning theory, concurrency and distributed theory, language implementation, data and query theory, machine models, and open problems.

Both outlines share a topic-ownership ledger and a chapter-level companion anchor so the detailed Stage 1 plan cannot drift into duplication.

## The book at a glance

- **Length:** Medium — 24 chapters in six parts, about 265,000 body words and 540 text pages as a planning allowance.
- **Parts:** The Engineering Frame; Design and Architecture; Construction and Verification; Reliability, Security, and Performance; Delivery and Operations; Evolution and Professional Practice.
- **Framing:** every part has an introduction and a conclusion; there is no preface.
- **Back matter:** four appendices (Engineering Templates and Checklists; Selected Exercise Solutions; Worked Case Study; Toolchain and Environment Guide), a glossary, and a further-reading guide. There is no index.
- **Visual and table program:** 14 original figures and eight display-table entries, all planned and registered; no external dataset is required at Stage 1.
- **Primary language:** Python 3.12 or later, with TypeScript, Go, SQL, Rust, C, and shell where they make a practical point clearer.
- **Genre:** computing, following [`docs/genres/computing.md`](docs/genres/computing.md), with a worked example and an action checklist added to every chapter.

## Current state

**Stage 1 — Plan the book — is complete.** The title, author, genre, metadata, README, detailed outline, status record, and visual register are configured. Every chapter entry now has numbered sections, an opening, a feature box, a debate, a worked example, an action checklist, visuals and tables, exercises, further reading, and connections. The manuscript is intentionally not seeded yet; Stage 2 creates the manuscript files from the plan.

Because no manuscript files exist, `make check` will report missing Introduction, part, chapter, and appendix files until Stage 2. That is expected at this stage, not a defect in the plan.

## Repository map

| File or directory | Purpose |
|---|---|
| [`metadata.yaml`](metadata.yaml) | Title, subtitle, author, rights, language, genre, cover alt text. |
| [`outline.md`](outline.md) | The plan: overview, companion boundary, six parts, 24 chapter briefs, back matter, tables, visuals, budget, conventions, manifest. |
| [`status.md`](status.md) | Current stage, planned files, production state, open decisions, change log. |
| [`visuals.md`](visuals.md) | Visual register and the rules for adding figures. No interior visual is promised yet. |
| [`outline.md` §10](outline.md#10-manuscript-manifest) | The complete planned manuscript manifest; the `front/`, `body/`, and `back/` files are created in Stage 2. |
| [`data/`](data/README.md) | Records behind any future display table. No external dataset is planned. |
| [`images/`](images/README.md) | Cover and visual assets. No asset exists yet. |
| [`docs/`](docs/writing-process.md) | The invariant writing, evidence, design, data, visual, and Kindle system. |
| [`AGENTS.md`](AGENTS.md) | Development, build, check, and repository instructions. |

## Build and check

Requirements: Python 3, Pandoc, GNU Make, and, for the cover and PDF proof, ImageMagick 7 and WeasyPrint. EPUBCheck is optional but recommended; ACE and `lychee` are optional release checks.

```bash
make check       # structural checker; requires the Stage 2 manuscript
make check-data  # data records and printed-table parity
make budget      # body words vs. the outline budget, with text pages
make sizing      # calibrated chapter, Introduction, and appendix estimate
make test        # tool unit tests
make epub        # KDP EPUB 3, without a cover
make epubcheck   # validate the KDP EPUB
make ace         # accessibility check with ACE, when installed
make pdf         # PDF proof
make html        # browser proof
make clean       # remove build/
```

The build writes to `build/`, which is not committed. The KDP EPUB deliberately omits the cover; KDP adds the marketing cover during title setup. See [`AGENTS.md`](AGENTS.md) for the full command reference and troubleshooting.

## Documentation

| Document | Purpose |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Development, build, check, and repository instructions. |
| [`docs/writing-process.md`](docs/writing-process.md) | The stages from setup to release, with outputs and gates. |
| [`docs/book-design.md`](docs/book-design.md) | Book structure, parts, chapter modules, length, file naming, and Kindle-first design. |
| [`docs/sizing.md`](docs/sizing.md) | Calibrated length estimates and the `tools/estimate_book.py` workflow. |
| [`docs/style.md`](docs/style.md) | Prose, typography, titles, cross-references, tables, and code conventions. |
| [`docs/evidence.md`](docs/evidence.md) | Source standards, verification, citation notes, quotations, numbers, and legal risk. |
| [`docs/visuals.md`](docs/visuals.md) | Visual decisions, register, numbering, production, captions, alt text, and rights. |
| [`docs/data.md`](docs/data.md) | Data records, ledgers, cells, verification, and table assembly. |
| [`docs/kindle.md`](docs/kindle.md) | KDP and Kindle requirements from format and cover to notes, tables, and release. |
| [`docs/genres/computing.md`](docs/genres/computing.md) | The genre conventions this book follows. |

## License

The template and its invariant system are dedicated to the public domain under [CC0 1.0 Universal](LICENSE). The book manuscript is Copyright © 2026 Douglas S. Green. Third-party quotations, code, data, and images keep their own rights; see [`docs/visuals.md`](docs/visuals.md#8-rights-and-provenance) and [`docs/evidence.md`](docs/evidence.md).

# Visual Register

**Status:** Stage 0. No interior visual is registered or promised. Stage 1 will select the visual program and add a row here before any figure is promised in the outline or manuscript. The marketing cover is recorded separately in [`images/cover.md`](images/cover.md).

**Authority.** This file is the book-specific register of maps, figures, and images. The invariant visual system is [`docs/visuals.md`](docs/visuals.md). The book plan is [`outline.md`](outline.md). Data tables are recorded in the outline and in [`data/`](data/).

**Rule.** No map, figure, or image enters a part, chapter, appendix, or named back-matter file without a row here. A row is a promise; a missing asset at release is a blocker, not a detail. The marketing cover is outside this register: it is recorded in [`images/cover.md`](images/cover.md) and is not counted as an interior visual.

---

## 1. Register

| ID | Display | Type | Owner | Title | Claim | Coverage | Source keys | Rights | Asset | Caption | Alt | Status | Blocker |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — | — | No interior visual registered. |

### Field guide

| Field | Meaning |
|---|---|
| `ID` | Stable planning ID, for example `ch06-figure-01`. Never reuse it. |
| `Display` | Printed number, for example `Figure 1`. |
| `Type` | `figure`, `diagram`, `chart`, or `image`. |
| `Owner` | Owning part, chapter, appendix, or named back-matter file and section. |
| `Title` | Short display title. |
| `Claim` | The argument the visual supports, in one sentence. |
| `Coverage` | The system, version, environment, or period shown; the observation dates. |
| `Source keys` | Note keys or production source keys for the data or object. |
| `Rights` | Rights basis, license, permission status, and required credit. |
| `Asset` | Publication asset path, for example `images/figures/figure-01.png`. |
| `Caption` | The approved caption text. |
| `Alt` | The approved alt text, 140 characters or fewer. |
| `Status` | `planned`, `sourced`, `produced`, or `verified`. |
| `Blocker` | The next unresolved production or rights issue. |

Use book-wide sequences for figures and images. Number tables within their owning part, chapter, appendix, or named back-matter file: “Ch. 6, Table 1”, “App. D, Table 2”, “Glossary, Table 1”.

---

## 2. Visual program at Stage 0

The visual program is deliberately small: a few diagrams that carry a decision, not a gallery. Every candidate below is a planning note, not a promise. Stage 1 applies the six-question test in [`docs/visuals.md`](docs/visuals.md#2-does-the-visual-earn-its-place) and registers only the figures that earn their place.

**Candidate figures:**

- The engineering feedback loop from requirement to operation (Ch. 1).
- A requirements-to-acceptance-criteria trace (Ch. 2).
- A module and dependency diagram (Ch. 5).
- A C4-style architecture boundary diagram (Ch. 6).
- A deployment pipeline with gates and rollback (Ch. 18).
- An incident timeline with detection, mitigation, and recovery (Ch. 20).
- A threat-model boundary diagram (Ch. 15).
- A team-interaction and Conway’s-law diagram (Ch. 23).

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
- **Stable IDs:** `ch06-figure-01`, `app-d-table-02`.
- **Files:** lowercase, two-digit sequence, hyphen: `figure-01.png`, `image-01.jpg`.
- **Folders:** editable masters in `images/source/`; publication assets in `images/figures/` or `images/photos/`.
- **References:** from `front/` or `back/`, use `../images/figures/figure-01.png`; from `body/NN-part/`, use `../../images/figures/figure-01.png`.

See [`docs/visuals.md`](docs/visuals.md#4-numbering-and-file-layout) for the full layout and [`docs/kindle.md`](docs/kindle.md#7-images-maps-and-charts) for the KDP limits.

---

## 4. Production status

| Status | Meaning | Count |
|---|---|---:|
| `planned` | Registered; no source or asset yet. | 0 |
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

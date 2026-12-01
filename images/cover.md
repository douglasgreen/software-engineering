# Cover production record

**Status:** Planned. No cover image exists yet.

`visuals.md` records interior maps, figures, and images. This file is the cover's production and rights record; the cover is not counted as an interior visual.

Add `cover.jpg` to this directory and fill in this record before release.

## Master asset

- **File:** `cover.jpg`
- **Dimensions:** 1,600 × 2,560 pixels
- **Aspect ratio:** 1.6:1
- **Color:** RGB, sRGB
- **Resolution:** 300 PPI
- **Format:** JPEG
- **Quality:** 100 (archival master)
- **File size:** [record]
- **SHA-256:** [record after the final master is chosen]
- **Created:** [date]
- **Generator and version:** [tool or artist]
- **Rights basis:** [commission, license, public domain, or generator terms]
- **AI classification:** [AI-generated, AI-assisted, or not AI]

## Content

- **Title:** The Craft of Software Engineering
- **Subtitle:** A Practical Foundation for Software Developers
- **Author:** Douglas S. Green
- **Front cover only:** no spine, back cover, bar code, pricing, or temporary promotion.
- **Language:** en-US

## Prompt or brief

> [Record the prompt or art brief, the revisions that mattered, and any elements that must not change.]

## Build derivative

`make cover` writes an 80% JPEG derivative to `build/images/cover.jpg`. It is used for the PDF and HTML proofs, the with-cover EPUB, and a strict 5 MB fallback. The 100% master is the KDP marketing-cover upload.

- **Quality:** 80 (override with `make COVER_QUALITY=85 cover`)
- **Dimensions and density:** 1,600 × 2,560 pixels at 300 PPI
- **Metadata:** stripped
- **Not committed:** `build/` is disposable

## EPUB policy

- `make epub` produces the KDP EPUB **without** a cover. KDP adds the marketing cover during title setup.
- `make epub-with-cover` produces a separate wide-distribution EPUB with the cover.
- The cover alt text comes from `metadata.yaml` (`cover-image-alt`) for the HTML and PDF proofs. Verify the with-cover EPUB's cover document has usable alt text or a following title page.

## Rights and disclosure

- The manuscript is Copyright © 2026 Douglas S. Green. The cover art has its own rights basis; record it here before release.
- If the cover is AI-generated, disclose it in KDP as an AI-generated image.
- Keep the generator's terms and the prompt history with the project files.
- A print edition needs a separate wraparound cover with spine and back at the chosen trim size.

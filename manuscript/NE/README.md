# HyExport Nature Energy version

Target journal: Nature Energy. Article type: Article.

Created on 23 November 2026 as an independent copy of `../NC/`.
The NC source folder is preserved. Make subsequent Nature Energy revisions here.

## Active files

- Main manuscript: `main/hyexport-main.tex`
- Compiled main manuscript: `main/hyexport-main.pdf`
- Main bibliography and figures: `main/sn-bibliography.bib`, `main/figs/`
- Supplementary Information: `supplementary/hyexport-si.tex`
- Compiled Supplementary Information: `supplementary/hyexport-si.pdf`
- SI bibliography and figures: `supplementary/sn-bibliography.bib`, `supplementary/figs/`
- Cover letter: `Cover letter.docx`, `Cover letter.pdf`
- Plain-text cover letter: `cover-letter-Nature-Energy.md`
- Source packages: `main.zip`, `supplementary.zip`

## Scope of this version

The cover letter now addresses Nature Energy, is dated 23 November 2026,
and explains the relevance of the work to energy systems and hydrogen trade.
The old sentence about prior discussions with a Nature Communications editor
has been removed; no new claim about prior Nature Energy discussions is made.

The abstract is compressed to the author-approved 150 words. The Introduction
was approved and finalised at 724 words on 30 November 2026 (previously 811), combining concise
wording within sentences with selective deletions. The export-transport bridge
and a shortened green-hydrogen explanation are restored. Earlier drafts are
archived. SNSP remains expanded at its first remaining use in Methods. The deleted Intro
methods list has been checked against Methods 4.2, where a cross-reference to
Supplementary Table 4 now makes its scenario-specific constraints explicit. SI, bibliography sources, figures
and numerical results remain unchanged. The main manuscript code-access wording
identifies the existing public GitHub repository. PDFs are rebuilt from the active sources.
No MATLAB model or result-generation pipeline is rerun.

The abstract has been shortened from 198 to 150 words; a redline PDF is in
`output/abstract-revision/hyexport-main-marked.pdf` (historical abstract-only review).
The historical Introduction review is `output/intro-revision/hyexport-main-marked.pdf`.
The final clean manuscript is `main/hyexport-main.pdf` (23 pages).
The legacy `output/results-discussion-revision/hyexport-main-marked.pdf` now
contains the same clean version; earlier redlines remain archived.
The clean main text is now approximately 2,961 words (2,987 including headings),
down from 4,087. Results total 1,659 words and Discussion totals 578.
All Results subsections were approved on 30 November 2026: 2.1 at 469 words,
2.2 at 501 words and 2.3 at 689 words. Their revision marks have been removed.
The entire Discussion was also approved on 30 November 2026 at 578 words,
and all its revision marks have been removed. Methods were also approved and finalised at 2,647 words on 30 November 2026.
Data availability was also approved on 30 November 2026. All revision marks have
been removed, and the final clean PDF and source ZIP regenerated. The approved Abstract and Introduction are
unchanged. Discussion paragraph 1 now preserves the original progression while
restoring key quantitative findings, leading UK/Ireland supplier positions and
their European mitigation contribution. The entire Discussion is now finalised.
Deleted methodological detail is retained in
Methods, with a coverage map in the new review folder's README.
This is the working NE version, not a statement that all submission checks have
been completed.

## Build

Compile each manuscript from its own folder, for example:

```sh
cd main
latexmk -pdf -interaction=nonstopmode -halt-on-error hyexport-main.tex
```

Use the equivalent command from `supplementary/` for `hyexport-si.tex`.

## Notes

`notes/project_truth.md` records the current NE source locations.
Other copied notes retain the historical NC planning and audit context;
their old paths and venue requirements are not current NE instructions.
See `notes/NE_version_changes.md` for this conversion and remaining work.

The Data availability statement now uses the author-requested reasonable-request
route and briefly points to public input sources in Methods and Supplementary
Information. The public GitHub URL remains in the separate Code availability
section. Current Nature Energy policy was checked; this wording does not remove
the obligation to provide supporting data to editors, reviewers and readers.

# Results and Discussion compression — 30 November 2026

Status: Abstract, Introduction, all Results subsections (2.1–2.3) and the entire Discussion are approved and finalised. Only Methods revisions remain marked and pending author review.

- `hyexport-main-marked.pdf`: full manuscript with red struck-through deletions and blue underlined additions, compared with `review-baseline.tex`.
- `after.pdf` / `after.tex`: clean revised manuscript, matching the active `main/` version at delivery.
- `before.pdf` / `before.tex` / `before-main.zip`: complete pre-pass backups.
- `review-baseline.tex`: original `before.tex` with sections 2.1–2.3 and the entire Discussion replaced by their approved text. The original pre-pass backup remains unchanged.
- The review baseline contains the approved 150-word Abstract, 724-word Introduction, 469-word Results 2.1, 501-word Results 2.2 689-word Results 2.3 and 578-word Discussion; these sections have no revision marks.
- `section-2.1-approved-2026-11-30.tex`: exact approved section 2.1 snapshot.
- `section-2.2-approved-2026-11-30.tex`: exact approved section 2.2 snapshot.
- `section-2.3-approved-2026-11-30.tex`: exact approved section 2.3 snapshot.
- `before-section-2.1-approval-2026-11-30/`: archived redline and README before accepting section 2.1.
- `before-section-2.2-approval-2026-11-30/`: archived redline, comparison baseline and README before accepting section 2.2.
- `before-section-2.3-approval-2026-11-30/`: archived redline, comparison baseline and README before accepting section 2.3.
- `discussion-approved-2026-11-30.tex`: exact approved Discussion snapshot.
- `before-discussion-approval-2026-11-30/`: archived redline, baseline and README before accepting Discussion.
- The redline now contains only the outstanding Methods additions/changes accompanying deletions from Results.

## Word counts

TeXcount section text, excluding abstract, Methods, references, legends and headings:

| Section | Before | After | Reduction |
| --- | ---: | ---: | ---: |
| Introduction (approved) | 724 | 724 | 0 |
| Results 2.1 (approved) | 792 | 469 | 323 |
| Results 2.2 (approved) | 800 | 501 | 299 |
| Results 2.3 (approved) | 902 | 689 | 213 |
| Discussion, including conclusion | 869 | 578 | 291 |
| Main-text total | 4,087 | 2,961 | 1,126 |

Including the 26 words in main section/subsection headings gives approximately 2,987 words. The abstract remains the approved 150-word version. Methods increase from 2,541 to 2,647 words because information and supplementary references were retained there. Current section counts are recorded in `word-counts.txt`.

## Argument and evidence checks

1. Results 2.1 retains resource quality, spatial costs, costs at equal volumes versus national capacity targets, changing cost rankings and the bridge to domestic absorption (Figs. 1–3).
2. Results 2.2 retains the Ireland case-study basis, scenario blending ratios, contrasting summer/winter behaviour, export flexibility and the electricity/gas-demand scaling assumption for other countries (Figs. 4–5).
3. Results 2.3 retains the trade trajectory, supplier-attributed carbon accounting, the cost-only counterfactual and import-price dependence (Figs. 6–7; Supplementary Table 6).
4. Discussion retains the system-level implication, Irish policy comparison, delivery-on-schedule assumption, conditional import-price result, infrastructure constraints and concluding implications.

The 263/170 TWh export-available volumes remain distinct from approximately 162 TWh per country in optimised net exports. Total mitigation of 175.50 Mt CO2 per year remains distinct from the 158.30 Mt attributed to European offshore suppliers. No new numerical experiment or data recalculation was performed.

## Methods coverage for deleted Results material

| Reduced Results detail | Retained location / action |
| --- | --- |
| Eleven-country scope and selection rationale | Full country list already in Methods 4.1; selection rationale added there. |
| ERA5 variables and hourly / 0.25-degree resolution | Already in Methods 4.1; unchanged. |
| Vestas turbine power curve, hourly capacity factors and wake modelling | Already in Methods 4.1; Supplementary Figs. 2–4 pointer added. |
| Cost modules and depth, port, grid/gas-connection inputs | Already in Methods 4.1; original supplementary pointers consolidated to Figs. 5–10 and Tables 2–3. |
| Excluded areas, vessel density, power density and future cost assumptions | Already in Methods 4.1; Supplementary Figs. 11–12 pointer added. |
| Full All-Ireland generation portfolio and power/gas coupling | Explicit portfolio and coupling language retained in Methods 4.2. |
| Hourly scheduling, inertia, must-run, ramping, interconnectors and SNSP | Already in Methods 4.2; first SNSP definition remains there; Supplementary Section 4, Figs. 13–16 and Table 4 pointers retained. |
| 2040 blending-policy basis and 2050 hydrogen-network scenario | Transferred into Methods 4.2; explicit 0/20/100 percent mapping. The existing Methods sentence claiming blending was already permitted was aligned with the qualified strategic-policy wording previously in Results. |
| Country trade-demand and shipping-cost inputs | Methods 4.3 now points to Supplementary Figs. 17–18. |
| Trade optimisation, cost-only allocation and price scan | Formulations remain in Methods 4.3 / Supplementary Section 5; Results retain the definitions necessary to interpret the comparison. |

## Validation

- Approved Abstract/Introduction and back matter checked byte-for-byte against the baseline.
- All seven figure image files, figure captions and bibliography source unchanged; the set of cited bibliography keys is unchanged.
- SI and cover letter unchanged, verified with file hashes.
- Figure 7 placement changed from forced placement to a permitted top-of-page float to avoid unnecessary blank space while keeping it near the relevant text.
- Clean and redline PDFs compiled; final logs contain no errors, undefined references/citations or overfull boxes.
- Full-page overviews and representative changed pages inspected for legibility, redline marks, layout and figure placement.
- Active clean source/PDF/bibliography output and source ZIP refreshed. ZIP contents verified against active files.

## Section 2.1 approval — 30 November 2026

Accepted section 2.1 without changing its approved wording, including the retained blue-hydrogen comparisons. Removed only its revision marks. Marked source from the section 2.2 heading onwards remains byte-identical to the previous redline, including all remaining Methods changes. The new marked PDF has 26 pages; pages 3–5 were visually checked for clean section 2.1 text and retained section 2.2 marks. Compilation has no errors, undefined references/citations or overfull boxes. Active clean source/PDF/bibliography output, source ZIP, after files and original before.tex remain unchanged.

## Section 2.2 approval — 30 November 2026

Accepted section 2.2 without changing its approved wording. Removed only its revision marks. Earlier manuscript text and the marked source from the section 2.3 heading onwards remain byte-identical to the previous redline; Methods marks are retained. The updated marked PDF has 25 pages. Pages 5–8 were visually checked for clean section 2.2 text, figure layout and retained section 2.3 marks. Compilation has no errors, undefined references/citations or overfull boxes. Active clean source/PDF/bibliography output, source ZIP, after files, original before.tex and the approved section 2.1 snapshot remain unchanged.

## Section 2.3 approval — 30 November 2026

Accepted section 2.3 without changing its approved wording or numerical results. Removed only its revision marks. Earlier manuscript text and all marked source from the Discussion heading onwards remain byte-identical to the previous redline. The updated marked PDF has 24 pages. Pages 8–11 were visually checked for clean section 2.3 text, figure layout and retained Discussion marks. Compilation has no errors, undefined references/citations or overfull boxes. Active clean source/PDF/bibliography output, source ZIP, after files, original before.tex and approved section 2.1–2.2 snapshots remain unchanged. All Results subsections are now finalised; Discussion and Methods revisions remain open.

## Discussion opening: restored key findings — 30 November 2026

Revised only Discussion paragraph 1 for further author review. Preserved the original opening and progression: cost competitiveness, domestic absorption/export availability, international trade, then the leading UK/Ireland supplier positions and European mitigation. Restored the 46.71 EUR/MWh minimum average LCOH, comparison with blue hydrogen, Ireland's 170 TWh/year available export potential and 175.50 Mt CO2/year total European mitigation. Retained and made explicit the two largest offshore green hydrogen suppliers in the modelled trade pattern and approximately 324 TWh/year combined net exports. Added the combined UK/Ireland mitigation value of 90.03 Mt CO2/year (33.10 + 56.93 from Results 2.3), equal to 51.3% of the 175.50 Mt total. This contribution includes domestic use and exports; it is not the 158.30 Mt attributed to all European offshore suppliers.

The revised paragraph is saved in `discussion-paragraph-1-review-2026-11-30.tex`. The preceding version is archived in `before-discussion-key-findings-2026-11-30/`. Discussion increases from 502 to 583 words, with no changes to its later paragraphs. Approved Abstract/Introduction/Results, Methods, figures, bibliography source, SI and cover letter remain unchanged. Clean (23-page) and marked (24-page) PDFs were rebuilt and the revised passages visually inspected. Final logs have no errors, undefined references/citations or overfull boxes. Active clean files, after files and source ZIP are synchronised; every ZIP member was checked against the active file. Discussion and Methods remain pending approval.

## Discussion: repeated ranking removed — 30 November 2026

At the author's request, removed only “the second largest in Europe” from the
sentence on Ireland's 2050 available export potential. The 170 TWh/year value
and the later UK/Ireland two-largest-suppliers conclusion are retained. No other
manuscript wording changed. Discussion now has 578 words; main text has 2,961
words, or approximately 2,987 including headings. Clean and marked PDFs rebuilt
and the changed page visually checked; final logs have no errors, undefined
references/citations or overfull boxes. Active files, after files and the source
ZIP are synchronised and verified. The prior version is archived in
output/results-discussion-revision/before-discussion-rank-removal-2026-11-30/.
Discussion and Methods remain pending author review.

## Entire Discussion approved — 30 November 2026

The author approved all four Discussion paragraphs at their current wording
(578 words), extending the initial request to approve only paragraph 1. Removed
all Discussion revision marks. No manuscript wording or numerical result changed.
Saved the exact approved section in discussion-approved-2026-11-30.tex in the
results-discussion-revision output folder; the preceding redline, baseline and
README are archived there under before-discussion-approval-2026-11-30/.

All source text from the Methods heading onwards remains byte-identical to the
preceding marked version. Methods changes remain marked and pending review.
The updated marked PDF has 23 pages. Pages 10–12 were visually checked for clean
Discussion text and retained Methods marks. Final compilation has no errors,
undefined references/citations or overfull boxes. Active clean files, source ZIP,
after files, original before.tex and approved Results snapshots remain unchanged.

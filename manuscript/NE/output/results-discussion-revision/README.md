# Results and Discussion compression — 30 November 2026

Status: All manuscript revisions, including Data availability, were approved and finalised on 30 November 2026. No active revision marks remain. The canonical final clean PDF is ../../main/hyexport-main.pdf (23 pages).

- `hyexport-main-marked.tex` / `.pdf` / `.bbl`: legacy review filenames, now identical to the final clean manuscript. The last Data availability redline is preserved in `before-data-availability-approval-2026-11-30/`.
- `after.pdf` / `after.tex`: clean revised manuscript, matching the active `main/` version at delivery.
- `before.pdf` / `before.tex` / `before-main.zip`: complete pre-pass backups.
- `review-baseline.tex`: all changes accepted; now identical to the active clean source. The original pre-pass backup remains unchanged.
- The review baseline contains the approved 150-word Abstract, 724-word Introduction, 469-word Results 2.1, 501-word Results 2.2, 689-word Results 2.3, 578-word Discussion and 2,647-word Methods; these sections have no revision marks.
- `section-2.1-approved-2026-11-30.tex`: exact approved section 2.1 snapshot.
- `section-2.2-approved-2026-11-30.tex`: exact approved section 2.2 snapshot.
- `section-2.3-approved-2026-11-30.tex`: exact approved section 2.3 snapshot.
- `before-section-2.1-approval-2026-11-30/`: archived redline and README before accepting section 2.1.
- `before-section-2.2-approval-2026-11-30/`: archived redline, comparison baseline and README before accepting section 2.2.
- `before-section-2.3-approval-2026-11-30/`: archived redline, comparison baseline and README before accepting section 2.3.
- `discussion-approved-2026-11-30.tex`: exact approved Discussion snapshot.
- `before-discussion-approval-2026-11-30/`: archived redline, baseline and README before accepting Discussion.
- All revision marks have been removed, including Data availability. Approved text is preserved without further rewriting.
- `methods-approved-2026-11-30.tex`: exact approved Methods snapshot.
- `data-availability-review-2026-11-30.tex`: historical review snapshot.
- `data-availability-approved-2026-11-30.tex`: exact approved final Data availability statement.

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

## Methods approved — 30 November 2026

The author approved the full 2,647-word Methods section without wording changes. Its exact snapshot is `methods-approved-2026-11-30.tex`. The prior review is archived in `before-methods-approval-and-data-revision-2026-11-30/`. All Methods marks have been removed; the rebuilt 23-page PDF has a clean final log and the Methods transition was visually checked. Active clean manuscript files and source ZIP remain unchanged at this stage. Data availability revision is pending the access route for derived data: the public GitHub repository exists, but its `results/tables/` directory is absent on the default branch (checked through the GitHub API on 30 November 2026).

## Methods finalised and Data availability simplified — 30 November 2026

The author approved all Methods text at 2,647 words; saved its exact snapshot
and removed every prior revision mark. At the author's subsequent instruction,
Data availability now states that supporting data can be obtained from the
corresponding author upon reasonable request and points to public input sources
in Methods/Supplementary Information. The public GitHub link remains in the
separate Code availability section. No blanket claim of publicly hosted derived
data is retained. Nature Energy's current reporting and source-data policies
were checked; see notes/NE_data_availability_review.md for scope and sources.

Data availability decreases from 107 to 28 words by TeXcount. Main-text counts
remain 2,961 excluding headings and approximately 2,987 including headings.
Only Data availability now carries new revision marks. Approved text through
Methods and all other back matter are unchanged. Both PDFs have 23 pages; final
logs and the Methods and availability pages were checked. Active clean files,
after files and source ZIP are synchronised; every ZIP member matches its
active file. The prior version is archived in
output/results-discussion-revision/before-methods-approval-and-data-revision-2026-11-30/.

## Data availability approved and final clean PDF — 30 November 2026

The author approved Data availability at its current wording. Accepted this last
revision without changing the manuscript text. Saved the approved statement in
data-availability-approved-2026-11-30.tex in the review folder. The previous
Data-only redline, baseline, README and source ZIP are archived in
output/results-discussion-revision/before-data-availability-approval-2026-11-30/.

All current revision marks are removed. The comparison baseline and legacy
marked source now match the active clean source. The final PDF was freshly
compiled (23 pages); its final log has no errors, undefined references/citations
or overfull boxes. All-page layout overview and pages 1, 12 and 18 were visually
checked. Approved wording, figures, bibliography source, SI and cover letter are
unchanged. The active PDF, after files and legacy review PDF are synchronised;
main.zip was rebuilt and every member verified against its active file. This
export does not add a new technical or submission audit.

# Nature Energy version changes

23 November 2026

## Completed

- Copied the NC folder to the separate NE folder, preserving the original.
- Updated the cover-letter date and target journal in Word and Markdown.
- Rewrote the journal-fit paragraph for Nature Energy's energy-systems readership.
- Removed the obsolete NC-editor-discussion sentence without inventing an NE interaction history.
- Preserved all other cover-letter declarations from the source version.
- Kept the main and SI sources, references, figures and numerical results unchanged.
- Updated the README and source-of-truth note for the new folder structure.

## Deliberately deferred

- Abstract reduction from 198 words to the Nature Energy 150-word limit.
- Main-text reduction from approximately 4,171 words towards the 3,000-word specification.
- Further scientific revision, source-data updates and result regeneration.

The Data availability text still refers to `manuscript/main/figs/` in the public
repository. That statement is inherited unchanged; reconcile it with the public
repository layout when publishing this reorganised version.

The old `code-fixes-no-rerun-2026-09-15.md` remains historical context.
This conversion neither reruns those analyses nor certifies scientific readiness.

## Verification

- Confirmed all 89 NC source-folder files are unchanged by content hash.
- Confirmed main/SI TeX, bibliography, style files and figure assets are unchanged.
- Rebuilt both PDFs successfully from clean temporary build directories.
- Main PDF remains 25 pages; SI remains 40 pages. Text on every page matches the NC PDFs.
- No unresolved references, citations or overfull boxes in the final LaTeX logs.
- Reviewed rendered pages and the one-page cover letter.
- Verified cover-letter Word, Markdown and rendered PDF body text agree after normalising PDF line wraps.
- Rebuilt both source ZIPs from the NE folders and checked ZIP integrity.

## Follow-up code-sharing wording — 23 November 2026

At the author's request, replaced the cover-letter sentence containing "provided"
with review-time code access on request and public release upon acceptance.
Updated the main manuscript Code availability statement to match, removing the
claim that code is already available on GitHub. Reworded the Data availability
reference to "provided code" as a cross-reference to Code availability.
Other data-access statements, research text, abstract, figures and SI are unchanged.
The source-identity verification above describes the initial copy, before this update.

Policy checked: https://www.nature.com/nenergy/editorial-policies/reporting-standards
Core code must be available to editors/reviewers on request during peer review.
No code has been uploaded, published or had its repository visibility changed.

Follow-up validation: cover letter remains one page with matching Word/Markdown/PDF text; main PDF remains 25 pages; pages 1–19 are unchanged. Main source ZIP rebuilt and verified. NC original unchanged.

## Author clarification — existing public GitHub code

The author clarified that code has already been shared on GitHub. Confirmed the
public repository page is accessible and lists main.m and src/. Replaced the
request-only and future-release wording with an explicit public GitHub URL in
the cover letter and Code availability statement. This supersedes the previous
code-sharing wording. Public accessibility does not itself verify that the
repository reproduces every reported result; no model rerun or code upload occurred.

Author follow-up: omitted the GitHub URL from the cover letter, retaining the statement that code is publicly available on GitHub. The main manuscript Code availability access link is retained.

Final author preference: restored the original cover-letter sentence, "Code and data access details are provided in the manuscript." Main Code availability retains the public GitHub access link.

## Abstract compression with visible revision marks

23 November 2026. Abstract reduced from 198 to 146 whitespace-delimited words.
Only the abstract source was changed; numerical values and all other manuscript
sections are unchanged. Historical full source and before/after abstract texts
are saved in output/abstract-revision/.

- Clean main PDF: main/hyexport-main.pdf (25 pages).
- Marked review PDF: output/abstract-revision/hyexport-main-marked.pdf (26 pages).
- Marking: red strike-through deletions and blue underlined additions.
- Both compiled successfully; affected pages visually checked.
- main.zip refreshed from the active clean manuscript.

## Minimal-edit abstract supersedes the rewrite

The author rejected the extensive 146-word rewrite and requested minimal edits
without changing the original meaning. Restarted from the original 198-word
abstract and reduced it to 150 words using only four local edits. Four original
sentences are verbatim. No new claims, counterfactual findings or sensitivity
results were added. The original result sentences retain their numerical values.
Clean and marked PDFs were rebuilt and visually checked; both are 25 pages.
The marked PDF compares against the original, not the rejected rewrite.
Other sections are byte-identical to the original snapshot after excluding
the abstract. The previous rewrite is archived under superseded-146-words/.
Future prose edits should preserve wording and meaning wherever possible and
prioritise deletions over rewriting; do not add new scientific content merely
to compress the manuscript.

## Minimal-edit Introduction compression

23 November 2026. Author approved the 150-word abstract and requested the same
minimal-edit approach for the Introduction. Introduction reduced from 811 to
496 TeXcount words, preserving all five paragraphs and their order. Of 20 retained
sentences, 18 are verbatim after whitespace normalisation. The remaining two
remove "For example," and expand LCOH at its new first occurrence.

Removed redundant background, generic hydrogen explanations, a background cost
range/onshore-wind comparison, the policy-route list, detailed model features,
and repeated closing statements. Preserved the substantive motivation, key
literature comparisons, shipping gap and study framework. SNSP and CCS were
expanded at their new first uses in Results and Discussion; all other text
outside the Introduction is byte-identical to the pre-edit baseline.

- Original full source/PDF and section snapshots: output/intro-revision/.
- Review PDF: output/intro-revision/hyexport-main-marked.pdf; pages 2-3 show the
  Introduction changes; pages 6 and 13 show acronym expansions.
- Approved abstract unchanged; before/after clean PDF page 1 text identical.
- Clean and marked PDFs: 25 pages each, successful builds with no unresolved
  references/citations or overfull boxes. Changed pages visually reviewed.
- Active clean source, PDF, bibliography output and main.zip refreshed.
- Main text: 3,863 words (Introduction 496, Results 2,494, Discussion 873).
  Results and Discussion compression remains for later author-directed work.

## Lighter Introduction; shift compression towards Results

23 November 2026. The author questioned the 496-word reduction and requested
more shortening in Results. Restored the original Introduction and removed only
four complete sentences. New count: 708, down 103 from 811 (12.7%). All 29
retained sentences are verbatim after whitespace normalisation. The 496-word
draft, clean PDF/source and redline are preserved under
output/intro-revision/superseded-496-words/.

Original background cost/LCOH/CCS definitions and policy-route context are
restored. Only SNSP needs its full name at the new first Results occurrence.
The approved abstract and all remaining prose match the original pre-intro-edit
baseline apart from that acronym expansion. Main text currently totals 4,071
words. Proposed future allocation: Intro 708; Results about 1,700; Discussion
about 550; total about 2,958. These are flexible planning targets. No Results
or Discussion compression was applied in this pass.

Prioritise duplicate Methods/SI content, country/year repetition and figure-reading
prose in Results. Keep comparative findings, accounting distinctions, counterfactual
and sensitivity evidence. Both PDFs compiled to 25 pages, affected pages and page
overview were visually checked, and no unresolved citations/references or overfull
boxes were found in final logs. Main source package refreshed.

## Cohesion correction and phrase-level editing — 30 November 2026

The author correctly identified that deleting the transport sentence weakened
the antecedent of "This export pathway". They clarified that minimal editing
allows word/phrase changes and must preserve the logic between adjacent sentences.
Rechecked the entire Introduction and restored the transport clause as a concise
sentence, plus a shortened renewable-electrolysis/emissions explanation and its
citation. Trimmed redundant wording within the ambition/cost sentences, made
the demand antecedent and cost-comparison object explicit, and connected the
trading framework to the preceding cost-supply curves/export-potential estimates.
No numerical finding or scientific claim was added or changed.

Introduction: 724 words, original 811. Main text: 4,087. Flexible future budget
724 + 1,700 + 550 = 2,974. Abstract and all text outside Introduction are
byte-identical to the preceding active 708-word version. Before-fix source/PDF
and review are archived in output/intro-revision/before-cohesion-fix-2026-11-30/.
The current redline continues to compare with the original 811-word baseline.
Both PDFs compiled to 25 pages; changed pages rendered and checked, no unresolved
references/citations or overfull boxes in final logs. Main ZIP refreshed/verified.

Editing rule for subsequent Results work: do not optimise deletion count at the
expense of coherence. After each cut, verify pronoun/reference antecedents,
logical transitions, causal qualifiers and the argument's continuity.

## Verification of deleted introductory methods list — 30 November 2026

The author authorised retaining the deletion provided its information is covered
in Methods. Confirmed Methods 4.2 covers the 0–100% hydrogen scenarios, physical
power/gas constraints, inertia, minimum conventional/must-run units and SNSP.
Confirmed Supplementary Table 4 (page 24 of the SI PDF) has explicit values for
2030, 2040 and 2050. Added one sentence in Methods 4.2 pointing to that table
so the evolution across scenarios is explicit in the main Methods section.
No change to Introduction, abstract, Results, Discussion or SI in this pass.
The introductory sentence remains deleted. The complete before-pass source is
retained in output/intro-revision/before-methods-coverage-2026-11-30.tex.
Clean and cumulative marked PDFs rebuilt and visually checked (25 pages each);
added Methods text appears on page 17. No unresolved citations/references or
overfull boxes in final logs. Main source ZIP rebuilt and verified.

## Introduction approved — 30 November 2026

The author approved the current 724-word Introduction as final. Recorded this
status in the project truth and READMEs and saved the exact approved section in
output/intro-revision/intro-approved-2026-11-30.tex. No manuscript wording or
PDF changed in this status update. The approved Abstract and Introduction are
to be preserved during subsequent Results/Discussion revisions unless the author
explicitly requests another change. Current clean PDF and source ZIP remain valid.

## Results and Discussion compression with full redline — 30 November 2026

Implemented the author's approved compression plan with phrase/clause editing and
selective deletion. The approved Abstract and Introduction are unchanged.
Results 2.1: 792 → 469 words; 2.2: 800 → 501; 2.3: 902 → 689;
Discussion including conclusion: 869 → 502. Main text: 4,087 → 2,885
(approximately 2,911 including main section headings). Methods: 2,541 → 2,647.

Kept the country-scaling assumption, seasonal/export mechanisms, marginal versus
spatial cost comparisons, export availability versus realised net exports, carbon
accounting distinctions, counterfactual and import-price conditions. Retained the
infrastructure-delivery assumption and policy interpretation in Discussion.
Reduced methodology has been checked against Methods; missing scope/generation/
scenario wording and supplementary-figure pointers were transferred there. The
Methods policy sentence was aligned with the qualified strategic-decision wording
already present in the old Results. No numerical analysis was rerun.

Full redline and before/after backups: output/results-discussion-revision/.
The folder README records a coverage map and checks. Seven figure image files,
figure captions, bibliography sources, SI, cover letter and back matter remain
unchanged. Figure 7 now permits top-of-page placement to avoid a large blank gap.
Both PDFs compiled without unresolved citations/references or overfull boxes and
were visually inspected. Active clean files and source ZIP were refreshed and
verified. Results/Discussion edits await author review; they are not marked final.

## Results 2.1 approved — 30 November 2026

The author approved the current 469-word section 2.1, including its retained
blue-hydrogen comparisons. Removed its revision marks without changing wording
or numerical results. Saved its exact approved snapshot and a separate updated
review baseline in output/results-discussion-revision/. The original before.tex
remains intact; the prior redline and README are archived in
before-section-2.1-approval-2026-11-30/ within that folder.

The marked source from section 2.2 onwards is byte-identical to the previous
redline. Results 2.2–2.3, Discussion and accompanying Methods changes remain
marked and pending author review. Rebuilt the marked PDF (26 pages), verified
the final compilation log and visually checked pages 3–5. Active clean source,
PDF, bibliography output, source ZIP and after files remain unchanged.

## Results 2.2 approved — 30 November 2026

The author approved the current 501-word section 2.2 after confirming that its
deleted policy and scenario details remain in Methods 4.2. Removed only the
section 2.2 revision marks, without changing its wording or numerical results.
Saved the exact approved section and updated review baseline in
output/results-discussion-revision/. Archived the previous redline, baseline and
README in before-section-2.2-approval-2026-11-30/ within that folder.

Earlier manuscript text and all marked source from section 2.3 onwards remain
byte-identical to the previous redline. Results 2.3, Discussion and accompanying
Methods changes remain marked and pending author review. Rebuilt the marked PDF
(25 pages) and visually checked pages 5–8, including the 2.2/2.3 transition.
Final compilation has no errors, undefined references/citations or overfull boxes.
Verified active clean files, source ZIP, after files, original before.tex and the
approved section 2.1 snapshot remain unchanged.

## Results 2.3 approved — 30 November 2026

The author approved the current 689-word section 2.3. Removed only its revision
marks, without changing wording or numerical results. Saved its exact approved
snapshot and updated review baseline in output/results-discussion-revision/.
Archived the previous redline, baseline and README in
before-section-2.3-approval-2026-11-30/ within that folder.

Earlier manuscript text and all marked source from the Discussion heading onwards
remain byte-identical to the previous redline. All Results subsections are now
finalised; Discussion and accompanying Methods changes remain marked and pending
author review. Rebuilt the marked PDF (24 pages) and visually checked pages 8–11,
including the section 2.3/Discussion transition and figure placement. Final
compilation has no errors, undefined references/citations or overfull boxes.
Verified active clean files, source ZIP, after files, original before.tex and the
approved section 2.1–2.2 snapshots remain unchanged.

## Discussion opening: key findings restored — 30 November 2026

Revised only Discussion paragraph 1 at the author's request. Preserved its
original opening and order: costs, domestic integration/export potential,
international trade, then leading UK/Ireland suppliers and mitigation. Restored
the minimum average LCOH of 46.71 EUR/MWh, comparison with blue hydrogen,
Ireland's 170 TWh/year available export potential and total modelled European
mitigation of 175.50 Mt CO2/year. Explicitly retained the two largest offshore
green hydrogen suppliers in the modelled trade pattern and combined net exports
of about 324 TWh/year. Their mitigation contribution is stated as 90.03 Mt CO2/year
(33.10 + 56.93 from Results 2.3), or 51.3% of the European total, including
domestic use and exports. No model rerun or new numerical experiment was involved.

Discussion is now 583 words, up from 502. Main text is 2,966 words excluding
headings, or approximately 2,992 including headings. Approved Abstract,
Introduction and Results and all later Discussion/Methods text remain unchanged.
Comparison baseline, figures, bibliography source, SI and cover letter were
verified unchanged. Previous deliverables are archived under
output/results-discussion-revision/before-discussion-key-findings-2026-11-30/.
Clean and marked PDFs rebuilt at 23 and 24 pages, respectively; final logs and
revised paragraph rendering checked. Active clean files, review after files and
source ZIP refreshed and verified. Discussion and Methods remain pending review.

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

## Corporate author formatting only — 30 November 2026

At the author's explicit request, corrected the formatting of multiword
corporate authors that BibTeX had parsed as personal names: 21 cited entries
in the main bibliography and 22 in the Supplementary Information bibliography.
Protected the existing institution names as corporate-author strings; no
reference titles, dates, URLs, citation keys or citation order changed.
No manuscript text, claims, numbers, figures or cover-letter content changed.
Other issues raised in the preflight review were left untouched as requested.

Rebuilt the main PDF (23 pages) and Supplementary Information PDF (40 pages).
Verified all corrected institution names in the generated bibliographies,
unchanged citation order, unchanged manuscript sources and figures, and
identical rendered pages preceding the reference lists. Representative first
and last reference pages were visually checked. Final logs contain no errors,
undefined references/citations or overfull boxes. Both source ZIPs were
refreshed and each archive member verified against its active file. The latest
clean review PDF copies were synchronised. Pre-change sources, PDFs, compiled
bibliographies and ZIPs are archived in
output/corporate-author-formatting-2026-11-30/.

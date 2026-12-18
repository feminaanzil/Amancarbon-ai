# AI-assisted label reviews of the 102 unverified pool projects

This file documents the two AI-assisted label reviews reported in Section 4.3 of the manuscript.

## Models and date

| Review | Assistant | Access | Date |
|---|---|---|---|
| A | Claude (Anthropic) | Web interface (claude.ai) | 19 October 2026 |
| B | ChatGPT (OpenAI) | Web interface (chatgpt.com) | 19 October 2026 |

The web interfaces did not record exact model versions, so none are reported.

## Projects reviewed

The 102 candidate-pool projects that were not confirmed in the preliminary analysis (113 pool projects minus the 11 in the preliminary confirmed set).

## Evidence given to both reviews

The same evidence was used for every project in both reviews:
- Verra's published statements and per-project review results (C-Quest Capital over-issuance review, October 2024; China project reviews, December 2025);
- the project's registry status history (December 2024, December 2025, February 2026 and April 2026 snapshots) and the registry proponent field, from the VROD files;
- news reports, plus web search for the project.

## Codebook (three categories, fixed before either review)

| Category | Rule |
|---|---|
| integrity-adverse | The project is named in a Verra integrity action. |
| administrative | Final registry status is Inactive; or the project was withdrawn before registration, issued no credits, and no registry action naming it was found. |
| unclear | Same developer as a confirmed scheme (registry proponent or project naming) but the project is not individually named; or the project was denied, rejected, put on hold, cancelled or withdrawn after registration, and no public reason was found. |

## Procedure

1. Review A labelled all 102 projects using the codebook and evidence above. Its labels were then fixed by recording a SHA-256 hash before review B began.
2. Review B labelled the same 102 projects independently, with the same codebook and evidence.
3. Disagreements were resolved by the author to *unclear*, the stricter reading.

The instructions to both assistants consisted of the codebook and evidence above. The verbatim prompt text was not retained.

## Results (as reported in Section 4.3)

- Both reviews labelled exactly one project integrity-adverse: VCS2712, for which Verra's review results report 249,645 compensated credits. It was added to the confirmed set (agreement on integrity-adverse versus other: κ = 1.0).
- Across the three categories, raw agreement was 61%, Cohen's κ = 0.04 and Gwet's AC1 = 0.53. κ is low because review B assigned 101 of the 102 projects to a single category.
- All 40 disagreements concerned one codebook boundary (withdrawal or inactivity before registration, without issuance: administrative versus unclear).
- The other 101 projects remain unverified and are never used as positive labels.

## Reproducing the agreement figures

Section 14 of `AmanCarbon_FA.ipynb` computes raw agreement, Cohen's κ and Gwet's AC1 from `llm_triage_ratings.csv` (columns `project_id, review_A, review_B, final`). If that file is not present, the section is skipped and the rest of the notebook is unaffected.

# AI-assisted label reviews of the 102 unverified pool projects

This file documents the two AI-assisted label reviews reported in Section 4.3 of the manuscript. Every file named here is in this repository, and Section 14 of `AmanCarbon_FA.ipynb` reproduces the agreement figures from `llm_triage_ratings.csv`.

## Files

| File | Content |
|---|---|
| `AmanCarbon_102_Candidate_Verification.xlsx` | The evidence given to both reviews: one row per project (status change, credits, evidence summary, sources, registry link) |
| `ChatGPT_Reviewer2_prompt.txt` | The exact prompt given to review B: instructions, codebook, rules, output format and all 102 evidence rows |
| `Reviewer1_Claude_labels.csv` | Review A labels (SHA-256 `df8b2adebe1ef4a95ba60a32e8012e4a872a6152616ef51114ed91ee9f592ae8`, recorded before review B began) |
| `Reviewer2_ChatGPT_labels.csv` | Review B labels, as returned by ChatGPT |
| `llm_triage_ratings.csv` | Both reviews and the final label, one row per project (`project_id, review_A, review_B, final`) |

## Models and date

| Review | Assistant | Access | Date |
|---|---|---|---|
| A | Claude (Anthropic) | claude.ai | 19 October 2026 |
| B | ChatGPT (OpenAI) | chatgpt.com, new chat | 19 October 2026 |

The web interfaces did not record exact model versions, so none are reported.

## Codebook (as given in the prompt)

- **Integrity-adverse:** a project-specific finding of a real integrity problem: a registry finding of over-issuance or misconduct, credits cancelled or replaced, rejection after a quality-control review, or a credible investigation with documentary evidence about this project.
- **Administrative:** a documented routine reason: withdrawn by the developer before any review, missed deadline, methodology expiry, transfer to another registry, failed validation without misconduct, or inactivity.
- **Unclear:** an adverse status, but the public evidence does not establish why.

Rules in the prompt: the status alone is never evidence; developer-level context is not a project-specific finding; an announced review without a published finding is Unclear; sources must be real and cited; every project must be labelled.

## How each review was done

**Review B (ChatGPT)** received `ChatGPT_Reviewer2_prompt.txt` in a new chat; its CSV output is reproduced unedited in `Reviewer2_ChatGPT_labels.csv`. It was told only that "another reviewer" had labelled the same projects, and did not see review A's labels.

**Review A (Claude)** applied fixed decision rules to the same evidence workbook, in this order:
1. VCS2712 → Integrity-adverse (named in Verra's completed C-Quest quality-control review).
2. VCS1855, VCS1930, VCS2652 → Unclear (under Verra review, no final finding published).
3. Pre-registration status → Inactive, no credits issued → Administrative.
4. Pre-registration status → Withdrawn, no credits issued, not a China project with only developer- or programme-level evidence → Administrative.
5. Developer- or programme-level evidence only → Unclear.
6. Anything else → Unclear.

The labels were written to `Reviewer1_Claude_labels.csv` and its SHA-256 hash recorded before review B began. Re-running the same rules on the workbook reproduces the file with the same hash.

## Adjudication

All 40 disagreements were Administrative (review A) versus Unclear (review B), for projects withdrawn or inactive before registration with no issuance. Review A's label relied on the status history, which the prompt's first rule excludes, so the author resolved all 40 to Unclear, the stricter reading.

## Results

| Measure | Value |
|---|---|
| Raw agreement, three categories | 61% (62 of 102) |
| Cohen's κ, three categories | 0.04 |
| Gwet's AC1, three categories | 0.53 |
| Agreement and κ, integrity-adverse vs other | 100%, κ = 1.0 |
| Final labels | 1 integrity-adverse (VCS2712), 101 unclear |

κ is low because review B assigned 101 of the 102 projects to one category; AC1 is reported for that reason. Only one label depends on these reviews: VCS2712, which Verra's own review results also support (249,645 compensated credits). The other 101 projects remain unverified and are never used as positive labels.

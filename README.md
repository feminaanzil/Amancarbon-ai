# Aman Carbon-AI

**Explainable Modular Multi-Source Screening for Sustainable and Inclusive Carbon Finance**

Aman Carbon-AI is an open, reproducible prototype that screens carbon-credit projects for integrity risk using only public data: registry status histories, issuance and retirement records, and each project's own registry-stated annual emission reductions. It returns reason-coded signals for human review. It is **not** a fraud classifier: a flag is a request for evidence, not a finding of fraud.

The empirical validation is Verra-centred. Performance on other registries and in operational settings has not been tested.

## What the analysis shows

- **Registry status misses many integrity actions.** Status transitions recover 11 of the 23 Verra-confirmed over-issuance projects (48%, Wilson 95% CI 29–67%; 12 of 24, 50%, if VCS2380 is counted). The other 12 were corrected while staying *Registered*. Of 35 China projects Verra put on hold for review in December 2025, 31 were in a normal state a year earlier.
- **The claim-consistency ratio mainly marks high-risk methodologies.** Confirmed projects issue far less than they claimed, but so do ordinary projects using the same methodologies. Within a methodology there is a modest, exploratory, hypothesis-generating signal (flagged projects at a median 37th percentile across 47 projects from 25 developers; not significant on the 20 confirmed projects alone, p = 0.13).
- **Negative results are reported.** The issuance-lag difference disappears after vintage matching; trained models do no better than simple rules; watch status does not predict risk; and the signals do not transfer to a third scheme (Chinese rice cultivation).

## Repository contents

| File | Purpose |
|---|---|
| `AmanCarbon_FA.ipynb` | The full analysis, from raw data to every table and figure, in 15 sections |
| `DATA_DICTIONARY.md` | Feature formulas, the status ontology, labels and the decision (arbiter) rules |
| `LLM_REVIEW_PROTOCOL.md` | Models, date, codebook, procedure and results of the two AI-assisted label reviews (Section 4.3) |
| `ChatGPT_Reviewer2_prompt.txt` | The exact prompt given to review B |
| `AmanCarbon_102_Candidate_Verification.xlsx` | The evidence given to both reviews, one row per project |
| `Reviewer1_Claude_labels.csv`, `Reviewer2_ChatGPT_labels.csv` | The two reviews' labels |
| `llm_triage_ratings.csv` | Both reviews and the final label; input to Section 14 |
| `input_file_hashes.csv` | SHA-256 hashes of the four input files used for the reported run |
| `requirements_used.txt` | Package versions used for the reported run |
| `LICENSE` | MIT licence |

The notebook is saved with the outputs of the full run of 18 December 2026, so every number in the manuscript can be checked without re-running it. Running it again writes `input_file_hashes.csv` (Section 9) and `requirements_used.txt` (Section 15), and the last cell collects every output table and figure into `aman_carbon_ai_outputs.zip`.

## Where each table and figure comes from

Folder names refer to the contents of `aman_carbon_ai_outputs.zip`, written by the last cell of the notebook.

| Manuscript | Notebook section | Output |
|---|---|---|
| Table 1 (what the system can and cannot do) | 8, 10–12 | Summary of the outputs listed below |
| Table 2 (cohorts and denominators) | 5, 8, 10, 12 | `v4_outputs/candidate_pool_funnel_v4.csv`, `v10_outputs/A_recall.csv`, `v12_outputs/china45_profile.csv` |
| Table 3 (confirmed vs matched controls) | 10, 11 | `v9_outputs/feature_tests.csv`, `v9_outputs/claim_ratio.csv`, `v10_outputs/D_feature_tests_v10.csv` |
| Table 4 (Random Forest by module arm) | 8b, 10, 11 | `v9_outputs/ml_results.csv`; prospective rows `v6_outputs/t1_all_events.csv`, `v6_outputs/t1_pure_no_known_schemes.csv`; watch state `v10_outputs/B_watch_state.csv` |
| Table 4b (leave-one-scheme-out, baselines) | 11 | `v10_outputs/E_loso_baselines.csv`, `v10_outputs/G_population_baselines.csv` |
| Table 5 (triage of all 11,380 keys) | 8 | `v5_outputs/triage_tiers.csv`, `v5_outputs/arbiter_decisions_all_projects.csv` |
| Table 6 (credit-weighted shares) | 7, 8 | `v4_outputs/inclusive_finance_lens_v4.csv`, `v5_outputs/inclusive_share_uncertainty.csv` |
| Section 5.8 (Red/Amber exposure) | 8b | `v6_outputs/t6_subgroups.csv`, `v6_outputs/t6_household_share.csv` |
| Triage agreement (Section 4.3: 61%, κ, Gwet's AC1) | 14 | `v14_triage_agreement/triage_agreement_summary.csv` (from `llm_triage_ratings.csv`; see `LLM_REVIEW_PROTOCOL.md`) |
| Figure 1 | 9 | `v5_outputs/fig1_transitions_v5.png` |
| Figure 2 | 13 | `v13_figures/Figure2_effect_sizes_v13.png` |
| Figure 3 | 10 | `v9_outputs/Figure3_claim_ratio_v9.png` |
| Figure 3b | 13 | `v13_figures/Figure3b_claim_ratio_by_methodology_v13.png` |
| Figure 4 | 10 | `v9_outputs/Figure4_auc_v9.png` |
| Figure 4b | 13 | `v13_figures/Figure4b_rules_vs_model_v13.png` |
| Figure 5 | 9 | `v5_outputs/fig3_household_share_v5.png` |
| Figure 6 | 8b | `v6_outputs/Figure6_red_amber_tiers.png` (values in `v6_outputs/Figure6_data.csv`) |
| Figure 7 | 13 | `v13_figures/Figure7_status_before_after.png` |
| Figure 8 | 13 | `v13_figures/Figure8_within_methodology_percentile.png` |

Figures in Section 13 also save the plotted values as `FigureN_data.csv`.

**Note on variable names.** Some code variables and labels from the preliminary analysis use the word `fraud` (for example `confirmed_fraud`, `fraud_cluster`). They mean *confirmed in Verra's published findings* (over-issuance or falsified documents), as defined in `DATA_DICTIONARY.md`, and do not change the study's framing: a flag is never a finding of fraud.

## Data

All inputs are public. They come from the Berkeley Carbon Trading Project's
[Voluntary Registry Offsets Database](https://gspp.berkeley.edu/berkeley-carbon-trading-project/offsets-database) (VROD),
released under the [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence.
The analysis uses the specific past versions listed below, which can be downloaded from the VROD page:

| File | Version |
|---|---|
| `VROD-registry-files--2024-12-year-end.xlsx` | Raw registry files, December 2024 year-end |
| `VROD-registry-files--2025-12.xlsx` | Raw registry files, December 2025 |
| `VROD-registry-files--2026-02.xlsx` | Raw registry files, February 2026 |
| `Voluntary-Registry-Offsets-Database--v2026-04.xlsx` | Harmonized database, April 2026 |

Check your copies against the hashes in `input_file_hashes.csv` written by Section 9; a different file version will change the results.

**Data citation (CC BY 4.0 attribution).** Berkeley Carbon Trading Project. *Voluntary Registry Offsets Database*, raw registry files
(December 2024, December 2025, February 2026) and harmonized database v2026-04. University of California, Berkeley.
Retrieved from https://gspp.berkeley.edu/berkeley-carbon-trading-project/offsets-database. The files are not stored in this repository; the notebook downloads them from the VROD page.

Confirmed-case labels come from Verra's published findings (C-Quest Capital over-issuance review, October 2024; China project rejections and reviews, December 2025; rice-cultivation rejections, August 2024, and compensation update, January 2025). The project lists are written into the notebook.

## How to run

1. Open `AmanCarbon_FA.ipynb` in Google Colab (or Jupyter with Python 3.10+).
2. The first code cell downloads the four data files from the VROD page into `/content` (or upload them yourself). Section 14 downloads `llm_triage_ratings.csv` from this repository automatically.
3. Run all cells from top to bottom in one session (**Runtime → Run all**). Most of the run time is bootstrap resampling.
4. The last cell zips every output table and figure into `aman_carbon_ai_outputs.zip`.

Random seed: 42 throughout. The optional on-chain lookup reads an Etherscan key from the `ETHERSCAN_API_KEY` environment variable; no key is stored in the notebook, and the rest of the analysis runs without it.

## Status

Research prototype accompanying a manuscript under review. All machine-learning results are exploratory. Do not use the scores to reject or approve credits automatically.

## Licence

MIT; see `LICENSE`.

# MatrAIx–NHTS commuting validation

Reproducibility materials for:

> Commuting-Mode Distributional Consistency and Scenario Differences among
> Travelers Simulated with MatrAIx: An Empirical Analysis Based on NHTS

Authors: Ping Qiu, Yuming Guo, Quan Yuan, and Chao Yang.

## Scope

This repository contains the analysis code, questionnaire materials, derived
tables, manifests, and audit outputs for a configuration-specific evaluation of
600 North American Wiki-derived personas used as MatrAIx-simulated travelers,
with DeepSeek Chat as the response-generation backend. Recent work-trip mode
distributions and hypothetical vehicle-distance scenarios are compared with the
2022 and 2017 U.S. National Household Travel Surveys.

The headline result is a 3.95 percentage-point MAD between the unweighted
five-mode distribution of 453 analyzable simulated travelers and the
person-weighted NHTS 2022 reference. Group-specific and scenario comparisons
identify larger discrepancies among reported zero-vehicle and non-driver groups
and under alternative vehicle-distance conditions.

## Repository contents

| Path | Contents |
|---|---|
| `code/` | Analysis, inference, figure, and validation scripts retained from the full project archive |
| `questionnaires/` | Questionnaire and prompt materials |
| `v17_code/` | Scripts for the final reconciliation, baseline, audit, and manuscript build checks |
| `v17_audit/` | Final numeric reconciliation, baseline support, option-constraint audit, and manuscript QA |
| `data_manifest.csv` | File-level data provenance and SHA-256 records |
| `expected_outputs.csv` | Expected result values used for reproduction checks |
| `v17_manifest.csv` | Size and SHA-256 manifest for packaged files |
| `run_all.ps1` | Offline validation entry point |

The full final manuscript and submission files are maintained separately.
Third-party NHTS and MatrAIx source records are not redistributed in this
repository.

## Data sources

- **NHTS 2022 Version 2.1**: U.S. Federal Highway Administration through
  <https://nhts.ornl.gov>.
- **NHTS 2017 public-use data**: through the same portal.
- **MatrAIx Persona 1M**: <https://huggingface.co/datasets/MatrAIx2026/MatrAIx_Persona_1M>,
  dataset revision `8b1073a`.

Data and code are provided for reproducibility. Users remain responsible for
following the original access terms of the third-party datasets.

## Key audit results

- Selected cohort: 600; comparable recent-trip sample: 453; home-based work:
  146; no workplace commute: 1.
- First-round q_drives: 390 reported driving and 210 reported not driving.
- Comparable drivers/non-drivers: 363/90, corresponding to coverage rates of
  93.08% and 42.86%.
- Three-round majority q0: 53/249/148 comparable travelers plus three unresolved
  three-way ties.
- Module B choice-set audit: 10,800 answers checked; zero invalid options.
- 2017 demographic-cell baseline: 3.33 pp with income and 2.65 pp without
  income on the same 453-person cohort.
- Final manuscript audit: 21 pages, 248-word abstract, 7 main tables, 10 native
  Word equations.

See `v17_audit/` for the complete audit records.

## Reproduction

The repository is an archival reproducibility package. The retained script
collection was originally developed on a local Windows/WSL setup and contains
project-specific path assumptions. Start with:

```powershell
Get-Content README_LEGACY.md
```

The final v17 numerical reconciliation and manuscript checks can be reviewed
without running model calls:

- `v17_audit/LABEL_RECONCILIATION_v17.md`
- `v17_audit/FINAL_PRECHECK_v17.md`
- `v17_audit/manuscript_final_audit_v17.md`
- `v17_audit/PARAMETER_PROVENANCE_v17.md`

The stored model responses, prompts, and derived tables support reproduction of
the reported analysis. They do not guarantee deterministic regeneration of a
provider-hosted response because the exact provider snapshot was not retained.

## Citation

Citation metadata is provided in `CITATION.cff`. A persistent archive DOI will
be added after the repository release is deposited.

## Contact

Corresponding author: Chao Yang, Tongji University,
<tongjiyc@tongji.edu.cn>.

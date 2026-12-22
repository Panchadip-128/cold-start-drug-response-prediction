# MERIT-CME V3 — Reproducibility Package

Study ID `MERIT_DR_X_CME_UNIFIED_V3`: drug-response prediction with a multimodal model (MERIT-CME) under drug-held-out, cell-line-held-out and double-cold protocols, with a one-shot frozen locked-test confirmation.

## Layout
| Folder | Content |
|---|---|
| `notebooks/` | `MERIT_V3_Final.ipynb` — end-to-end pipeline |
| `results/` | Result tables (external transfer, ablations, statistics, conformal, few-shot, chemical novelty, efficiency, split/seed sensitivity) |
| `audit/` | Honest success gates, unit/leakage verification, split diagnostics, results manifest, SHA-256 manifest |
| `configs/` | `configuration_summary.json` and `frozen_confirmation_plan_v3.json` |
| `data/` | Dataset access instructions (data not redistributed) |
| `checkpoints/` | MERIT-CME final-locked weights |

## Important: honest audit status
`audit/honest_success_gates.csv` is released unedited. It includes gates with `HARD_AUDIT_FAIL` status (e.g. Gate 01: MolGraph-GIN vs GlobalMean gain is only +0.0234 MAE). Claims must be read against these gates.

See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) for steps and integrity verification.

Data sources, links and checksums: [DATA_SOURCES.md](DATA_SOURCES.md).

> Status of each source (confirmed / inferred / unavailable): see section 5 of [DATA_SOURCES.md](DATA_SOURCES.md). The LICENSE is a placeholder to be confirmed by the authors.

Final verified source list for the paper: [PAPER_DATA_SOURCES.md](PAPER_DATA_SOURCES.md).

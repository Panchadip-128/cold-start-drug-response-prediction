# MERIT-CME V3 — Combined Scientific Consistency Audit

**Date:** 2026-12-22  
**Authoritative repository:** `https://github.com/Panchadip-128/cold-start-drug-response-prediction`  
**Verified archives:** `notebooks/MERIT_V3_Final.ipynb`, `results/*.csv`, `audit/*`, `configs/*`, `MERIT_V3_EVERYTHING.zip`

---

## A. Critical Evaluation-Integrity Audit (Split Disjointness & Row Counts)

| Check | Status | Evidence & Resolution |
|---|---|---|
| `419,046 - 44,382 = 374,664` (cold-drug dev rows) and `419,046 - 42,423 = 376,623` (cold-cell dev rows) | **VERIFIED AND CORRECTED** | Verified in `notebooks/MERIT_V3_Final.ipynb` (Cell 10, `build_repaired_splits_and_audits`) and `audit/split_and_leakage_diagnostics.json`. Single-axis protocols use protocol-specific dev pools (`drug_held_out` excludes all 41 locked drugs with 0 overlap on drugs/SMILES/InChIKeys/ECFP4/scaffolds while retaining all 921 cells; `cell_line_held_out` excludes all 93 locked cells with 0 overlap on Cellosaurus IDs while retaining all 403 drug structures). `double_cold` excludes **both** locked sets simultaneously (`dc_dev_pool`). This is intentional single-axis generalisation, not leakage along the evaluated axis. **Section 3.4** and **Abstract** were corrected to describe the protocol-specific partitions accurately. Full matrix in `audit/SPLIT_INTEGRITY_AUDIT.csv`. |
| Historical locked-partition reuse | **VERIFIED AND CORRECTED** | Explicitly disclosed in Abstract, Section 2, and Limitation 3; single-access hash-frozen scoring (`SHA-256 733fdae5...`, access count 1) verified in `configs/frozen_confirmation_plan_v3.json`. |

---

## B. Figure–Text Consistency (Details in `audit/FIGURE_TEXT_VERIFICATION.csv`)

| Item | Status | Resolution |
|---|---|---|
| Fig. 2b cold-drug minus cold-cell gap | **VERIFIED AND CORRECTED** | Removed "of similar magnitude"; reported exact range `0.01` (Global Mean), `0.56` (ElasticNet), `0.85–1.12` (remaining nine families). |
| Fig. 3b unseen cell shift variance shares | **VERIFIED AND CORRECTED** | Updated caption: drug offset collapses near zero for nonlinear/cell-aware families while interaction/noise (`~76–85%`) and cell offset (`15–24%`) dominate; Global Mean (`~70%`) and ElasticNet (`~52%`) retain large drug-offset shares. |
| Fig. 5b PC1 (`100.0%` vs `99.95%`) & 1D gate space | **VERIFIED AND CORRECTED** | Noted panel rounding (`99.95%` shown rounded to `100.0%`); added discussion in §6.2 that Expert 2 collapse (`0.92`) plus the `3%` dead-expert floor can induce low-dimensional gate geometry as a training artefact rather than independent proof of the ceiling. |
| Fig. 9c support-selection policies at $k=5$ | **VERIFIED AND CORRECTED** | Verified in `results/fewshot_adaptation_results.csv`: random (`-0.809`), $k$-centre (`-0.809`, diff `-0.0001 [-0.0074, +0.0076]`), prior-only adaptation (`-0.770`, defined in §6.6, diff `+0.0390 [+0.0293, +0.0490]`), epistemic (`-0.669`, diff `+0.1404 [+0.1016, +0.1773]`). Removed non-separation overclaim. |
| Fig. 11b AURC (`1.537` / `1.577` vs `1.538` / `1.578`) | **VERIFIED AND CORRECTED** | Updated Abstract and §6.7 to `1.537` (MERIT-PF) and `1.577` (MERIT-CME) matching Fig. 11b; added caveat that raw AURC reflects both MAE and ranking. |
| Fig. 13 & Table 11 modality dropout & ChemBERTa omission | **VERIFIED AND CORRECTED** | Verified in Cell 18: main MERIT-LM/PF use `0%` dropout; MERIT-CME and `+ModDrop8` arms use `8%` dropout. ChemBERTa omission reduces MAE in **both** `0%` (`-3.9%` to `-6.2%`) and `8%` (`-2.33%` to `-3.71%`) arms; removed 8%-dropout-only explanation. |

---

## C. Methodological Definitions, Ablations & Sample Counts

| Item | Status | Resolution |
|---|---|---|
| Training objectives across neural families | **VERIFIED AND CORRECTED** | Verified in Cell 18: MLP and MolGraph-GIN are deterministic MSE ensembles (variance from ensemble dispersion + fit-set residual variance); MERIT-ECFP4/LM use Gaussian $\beta$-NLL; MERIT-PF/CME add grouped ListNet + potency supervision. Corrected Abstract, §4.1, §4.5. |
| Eight ablated mechanisms & 2-parameter delta | **VERIFIED AND CORRECTED** | Defined all eight mechanisms in §4.1 from Cell 16/18 (`use_domain_conditioning`, `use_uncertainty`, `use_chem_prior`, `use_cell_prior`, `use_cross_modal_block`, `use_routing`/`uniform_experts`, `modality_dropout_p`, `ListNet`). Clarified runtime-switch implementation (submodules remain allocated), marked CIs as exploratory unadjusted marginal intervals, removed non-additive `≈ 0.157` sum, and noted domain conditioning primarily models GDSC1/GDSC2 screen shift. |
| 100-D SMILES vectors (`drug_smilesvec.csv`) | **VERIFIED AND CORRECTED** | Verified in Cell 10 & Cell 24: present in source archive and tested only in an auxiliary view experiment, not in primary benchmark models. Clarified in §3.1. |
| Unit check (`94.7%` vs `5.3%`) & censoring (`34.2%` + `65.3%` + `0.5%`) | **VERIFIED AND CORRECTED** | Verified in Cell 10 `run_label_and_replicate_audit`: `5.3%` have missing/non-positive raw `IC50` or discrepancy `>= 1e-3` (retained because `LN_IC50` is finite); `0.5%` are left-censored or lack finite dose bounds. Documented in §3.3. |
| External-transfer reference (`0.256` vs `0.750`) | **VERIFIED AND CORRECTED** | Defined `0.256` (`0.241` on unseen drugs/shared cells) as within-drug macro Spearman vs `0.750` global Spearman in §3.3 and §6.10. |
| Conformal `74` evaluation drugs & calibration count `m` | **VERIFIED AND CORRECTED** | Verified in `results/conformal_results.csv` & Cell 10: Fold 0 of the row-balanced 5-fold CV has `75,055` rows (verified from `per_row_predictions.csv`, folds 74,491-75,195) and `74` evaluation drugs (`conformal_results.csv`). The calibration count (~36 drugs) is derived from the 0.125 configuration fraction and is NOT a logged artifact value; the paper states it as derived. Explained dev `1.0000` conservatism vs Theorem 2 upper bound in §6.8. |
| `0_per_entity_trivial` vs `2_additive_entity_prior` (`0.9258` in-domain) | **ALREADY CORRECT — EVIDENCE PROVIDED** | Verified in Cell 14: both collapse to the identical additive drug+cell fit mean on `in_domain`. Added explicit note in §6.4. |
| Cell-line correlation `0.9965` | **VERIFIED AND CORRECTED** | Rephrased §3.4 to note that `0.9965` rules out exact alias duplication while indicating closely related/parental-derivative lines remain present. |

---

## D. Scientific Claim Calibration, Internal Consistency & References

| Item | Status | Resolution |
|---|---|---|
| Title & "zero-shot ceiling" / Prop. 4 framing | **VERIFIED AND CORRECTED** | Qualified title to *"label-free routing limits"*; reframed Prop. 4 as a conditional identifiability bound consistent with the empirical tie rather than a prediction of equality. |
| Conformal `37/41` (`0.9024`), Tobit audit, CTRPv2 transfer, Theorem 1 `k=5`, `73.1%`/`88.1%`, practical recipe | **VERIFIED AND CORRECTED** | Softened all overclaims across Abstract, Intro, §5–§9, and Table 8/13 (included locked `0.844` worst-decile coverage in Abstract, flagged Theorem 1 as in-sample consistency check, distinguished `39.3%` RMSE vs `45.5%` MAE, removed "reasonably diverse" recommendation). |
| Power statements (§6.5, Lemma 8, Limitation 4) | **VERIFIED AND CORRECTED** | Listed all 8 comparators requiring `> 41` drugs (`45–192`), and qualified MERIT-PF's powered null specifically at the `0.10` scale. |
| Bibliography & typography (`DrEval`, `Tran & Klau`, `Heo`, `CTRPv2`, math commas, proofs) | **VERIFIED AND CORRECTED** | Added `bernett2026dreval` (*Nature Communications* 2026) and `tran2026review` (*Pattern Recognition Letters* 2026, vol. 199) to `latex/references.bib`; fixed `Heo` first name to `Taekyung` (May 2026); distinguished original CTRPv2 papers from PharmacoDB PharmacoSet; removed stray math-mode comma spaces; formatted Section 5 and Appendix A proofs with display/aligned equations. |

---

## E. Unresolved Items Requiring Future Experimental Work (Not Concealed)

1. **Multi-screen external validation (Gate 10 — Partial):** Only CTRPv2 completed; the pre-specified 8-screen PharmacoDB meta-analysis remains uncompleted (`UNRESOLVED — EVIDENCE REQUIRED` for pooled cross-screen claims, none made).
2. **MolGraph-GIN development competence (Gate 1 — Failed):** Dev cold-drug gain `+0.0234 < 0.08` threshold (`UNRESOLVED — EVIDENCE REQUIRED` for general 2D GNN claims, explicitly excluded from SOTA claims).
3. **Test-time ChemBERTa omission mechanism (Limitation 9):** Removing ChemBERTa at test time improves MAE in both `0%` and `8%` dropout arms; mechanism remains isolated/unexplained (`UNRESOLVED — EVIDENCE REQUIRED`).
4. **Local PDF compilation:** `pdflatex` is not installed on this local Windows machine; final PDF compilation must be run in Overleaf from `latex_overleaf.zip`.

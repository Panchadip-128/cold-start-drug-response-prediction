# Reproducibility

## Reference environment
Linux, Python 3.13, PyTorch 2.11+cu130, NumPy 2.1.3, pandas 2.3.3, Tesla T4 (14.5 GB), Colab/Kaggle. RDKit, transformers, LightGBM, XGBoost installed.

## Steps
1. `pip install -r requirements.txt`
2. Obtain data as described in `data/README.md`.
3. Open `notebooks/MERIT_V3_Final.ipynb`; set `custom_data_root`; run all cells (`execution_mode = colab_full`).
4. Compare regenerated tables with `results/` and `audit/`.

## Integrity
`audit/SHA256_manifest.csv` lists SHA-256 for every released file (excluding itself). Verify:
```
python -c "import csv,hashlib,os;[print(r['path'],'OK' if hashlib.sha256(open(r['path'],'rb').read()).hexdigest()==r['sha256'] else 'MISMATCH') for r in csv.DictReader(open('audit/SHA256_manifest.csv'))]"
```

## Frozen protocol
The locked test was scored once with the plan in `configs/frozen_confirmation_plan_v3.json` (access count 1; see Gate_02).
Note: stochastic GPU training may yield small numerical differences; the notebook seeds are fixed.

## Audit-failure diagnosis (final notebook, SHA-256 54f3e7ae76a48f203b76137e6a3e20866d7ee228dd14e974eaeaf334b1ae7183)
The notebook's final verdict is `INCOMPLETE — HARD AUDIT FAILURE (DO NOT SUBMIT)`; it is preserved unedited.
Per `audit/honest_success_gates.csv` exactly one gate failed, **Gate 01**; Gates 2, 6 and 8 did not fail.
- Signed checkpoints complete: True; real 384-D ChemBERTa verified: True.
- The failing sub-condition is the baseline check: MolGraph-GIN MAE 2.0748 vs GlobalMean 2.0982, gain +0.0234.
- The notebook requires gain >= 0.08 MAE on real GDSC data (`gin_ok = gin_gain >= 0.08`, cell 28), so the gate fails by a pre-set threshold.
This is a weak 2D-graph baseline relative to the trivial mean predictor, not a leakage or locked-test failure. It should be disclosed as a limitation; it does not itself invalidate MERIT-CME claims, but the threshold must not be relaxed post hoc.

## Scope: V3 only
This package contains **only** MERIT V3 artefacts (`study_id = MERIT_DR_X_CME_UNIFIED_V3`, schema `MERIT_V3_UNIFIED_SIGNED`). Earlier versions are deliberately excluded and must not be mixed in: `FINAL_MERIT_DISCOVER_AI_COLAB.ipynb` (DISCOVER_AI_FINAL_STUDY), `meritx-final` and the V2 / `discover_ai_final_v1` outputs.
The unmodified V3 notebook still mentions them in three places, kept as-is to preserve its checksum:
- Cell 0 names the deliverable `FINAL_MERIT_DISCOVER_AI_V3_FINAL.ipynb` (the original filename of this notebook).
- Cells 18 and 26 say the ListNet loss and per-cell caching *match* `meritx-final` (code lineage only; no data is read from it).
- Cell 4 lists `discover_ai_final_v1/cached_artifacts` as an optional search path. Do not provide that folder: V3 rejects legacy unsigned / zero-ChemBERTa checkpoints (425 rejected in the reference run), and the reported results use V3 signed checkpoints only.

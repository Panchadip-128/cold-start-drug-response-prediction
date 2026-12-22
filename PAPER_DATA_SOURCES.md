# Final data sources for the paper (verification summary, 2026-12-22)

Verified against: V3 notebook (SHA-256 54f3e7ae…7183), `MERIT_V3_EVERYTHING.zip` (SHA-256 D5F16F49…CAAC3, 1,012 entries), the Rev 12 PDF, the earlier artefacts in `GNN\`, and live Zenodo / Hugging Face API checks.
Evidence key: **Z** = in the zip; **N** = V3 notebook; **E** = earlier artefact in `GNN\` (same cohort hash, provenance only); **W** = checked online; **P** = Rev 12 paper only.

## A. Confirmed sources (cite these)

| # | Resource | Identifier / link | Exact files | Evidence |
|---|---|---|---|---|
| 1 | GDSC1 and GDSC2 responses plus omics, SMILES, SMILES-vectors, as distributed by DrEvalPy | Zenodo https://doi.org/10.5281/zenodo.21807175 (concept DOI 10.5281/zenodo.12633909; Bernett J, Iversen P, Picciani M et al.; published 2026-08-05; CC BY 4.0). Code: https://github.com/daisybio/drevalpy and https://github.com/daisybio/preprocess_drp_data. The record is a supplement to https://doi.org/10.1038/s41467-026-72903-w (article title not retrievable here; confirm and cite it) | `GDSC1.zip` 546,946,578 B, MD5 a338d837e449538ff9726a9dcd02629f; `GDSC2.zip` 521,509,357 B, MD5 49dc16929c6baa2b5d75c508429fa11f. Contents used: `GDSC1.csv`, `GDSC2.csv`, `drug_smiles.csv`, `drug_smilesvec.csv`, `gene_expression.csv`, `mutations.csv`, `copy_number_variation_gistic.csv` | N (MD5, record id), E (file list, sizes), W (sizes and MD5 match the record) |
| 2 | Original GDSC resource (scientific provenance, terms) | https://www.cancerrxgene.org/downloads/bulk_download ; Yang et al. 2013 NAR 41:D955; Iorio et al. 2016 Cell 166:740 | n/a | P. Academic-use terms of Genome Research Ltd as stated in the paper |
| 3 | CTRPv2 PharmacoSet (external zero-shot screen) | https://doi.org/10.5281/zenodo.21721747 (v1, 2026-07-31, CC BY 4.0; Haibe-Kains B, Tran M, Kadambat Nair S et al.; concept DOI 10.5281/zenodo.21721746) | `sample.tsv` 842e01f2a00005aeb25888f066472df0; `treatment.tsv` e63276ceaa5fcc9eb677dc4a1f32caba; `recomputed_profiles.tsv` d14883e64d1563333892bca407339eaf; `recomputed_profile_qc.tsv` f8fd34b7caaf5257d7c31666f0f2d3c6; `v21_auc_sensitivities.tsv` beaac1e7d5804235857c4a64cacebd1a | Z (files present, MD5 recomputed), N, W |
| 4 | ChemBERTa-77M-MTR (384-D embeddings) | https://huggingface.co/DeepChem/ChemBERTa-77M-MTR (revision `66b895cab8adebea0cb59a8effa66b2020f204ca`, last modified 2022-01-20; no licence tag in the metadata) | `chem_lm_sha256` as recorded in the diagnostics (what it digests, weights or embeddings, is not stated): b5b72faaf745ea31452e61dd976dd63ade9bafebf7867e478e03b02039b7ea07 | Z/N (hash and name), W (revision) |
| 5 | Frozen cohort (derived; not public) | `frozen_multimodal_response_cohort_v1.csv`: 419,046 rows, 921 cell lines, 404 CIDs, 403 structures, 377 scaffolds | SHA-256 27591b8fbc904cb1bd457aea6521d3a1f1772187d7f08f8f715b065159f1c578 | Z/N/E (hash recorded). File itself absent |
| 6 | Frozen Confirmation Plan V3 | `configs/frozen_confirmation_plan_v3.json` | SHA-256 733fdae5466a04f046537867a58d0bae770362a3963d116eb5581c8e398244f2 | Z, N |
| 7 | Locked-test rows | drug_held_out 41 drugs / 44,382 rows: a39a89d9…338eb; cell_line_held_out 93 cells / 42,423 rows: ad2567ba…06351; double_cold 4,498 rows: 47f6e6a4…b8ec3 (paper Table 1) | | Z/E for first two; double-cold hash P only |
| 8 | Run results | `MERIT_V3_EVERYTHING.zip`, Zenodo draft 10.5281/zenodo.25502256 (not citable until published) | SHA-256 D5F16F49DDABE2A6217CA24D5AC5BC6D9D6698E290A2C15D4513ED7B107CAAC3 | Z, recomputed |
| 9 | Identity-mapping and software tools | Cellosaurus (Bairoch 2018), PubChem (Kim et al. 2023), RDKit https://www.rdkit.org, PyTorch, scikit-learn, LightGBM, Hugging Face Transformers | Environment: Python 3.13.16, PyTorch 2.11.0+cu130, NumPy 2.1.3, pandas 2.3.3, Tesla T4 | Z (manifest), P |

Cross-checks that passed: paper CTRPv2 counts 171,694 / 116,514 pairs = `external_transfer_results.csv` (18 rows; all_pairs 171,694, unseen_drugs_overlapping_cells 135,151, novel_to_gdsc_drugs 116,514); cohort SHA-256 identical in notebook, manifest, configs and earlier artefacts; CTRP MD5s identical in zip, notebook and Zenodo; GDSC MD5s identical in notebook, earlier artefact and Zenodo.

## B. Do NOT cite as V3 sources
- PharmacoDB 2.0 screens (CCLE, PRISM, gCSI, FIMM, GRAY, UHNBreast, NCI60), DepMap catalogue, PubChem PUG: used only in an earlier exploratory run (E); V3 completed CTRPv2 only. Mention as "pre-specified, not completed".
- GDSC "release 8.5, 27 Oct 2023": appears only in the paper; no artefact, notebook or Zenodo metadata records it. Either document where it was read from, or remove the release claim and cite the DrEvalPy record.
- Kaggle/Colab private paths (`panchadip/notebook-output/...`): authors' working location, not a public source.

## C. Corrections for the manuscript
1. Data availability: replace the cancerrxgene-only GDSC statement with items 1 and 2 above (DrEvalPy Zenodo DOI plus original GDSC citations).
2. Name the omics source (item 1) in Section 3.1.
3. Fill `[DATASET URLS]`, `[GITHUB URL]`, `[ZENODO DOI]` only after publication; the draft DOI 10.5281/zenodo.25502256 must not be cited yet.
4. Reconcile the abstract's 73.1% / 88.1% with the notebook text (72-76% / ~83%).
5. Disclose Gate 01 `HARD_AUDIT_FAIL` and that the executed notebook (SHA-256 4ae6e104…cc75c) is absent from the zip.

## D. Suggested Data availability text (use after publication)
"Drug-response, expression, mutation, copy-number and SMILES data for GDSC1 and GDSC2 (Yang et al. 2013; Iorio et al. 2016) were obtained from the DrEvalPy dataset on Zenodo (Bernett et al., doi:10.5281/zenodo.21807175; GDSC1.zip MD5 a338d837e449538ff9726a9dcd02629f, GDSC2.zip MD5 49dc16929c6baa2b5d75c508429fa11f), subject to the original GDSC terms. External validation used the CTRPv2 PharmacoSet (doi:10.5281/zenodo.21721747, v1, CC BY 4.0; five tables MD5-verified). Chemical embeddings used DeepChem/ChemBERTa-77M-MTR (Hugging Face, revision 66b895c; SHA-256 b5b72faa…7ea07). The frozen cohort (SHA-256 27591b8f…c578), Confirmation Plan V3 (SHA-256 733fdae5…244f2), results and checkpoints are archived at [ZENODO DOI]; code at [GITHUB URL]."


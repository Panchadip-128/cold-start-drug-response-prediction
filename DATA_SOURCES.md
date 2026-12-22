# Data sources and external resources

Compiled from the Rev 12 manuscript (`MERIT_V3_rev12_audited_LIGHT.pdf`, Sec. 3.1, Table 1, references), the final notebook (cells 2, 4, 8) and live checks of the Zenodo API on 2026-12-22. Items marked **[VERIFIED]** were checked online; **[PAPER]** comes from the manuscript only; **[NOTEBOOK]** from notebook code only.

## 1. Datasets actually used

| Role | Resource | Exact version / identifier | Link | Integrity | Licence / terms |
|---|---|---|---|---|---|
| Training/eval responses (ln IC50) | GDSC1 (403 compounds) and GDSC2 (297 compounds) | Manuscript: GDSC release 8.5 (27 Oct 2023). Notebook loads archives `GDSC1.zip`, `GDSC2.zip` | Official: https://www.cancerrxgene.org/downloads/bulk_download ; assay docs: https://depmap.sanger.ac.uk/documentation/datasets/drug-sensitivity/ | MD5 `a338d837e449538ff9726a9dcd02629f` (GDSC1.zip), `49dc16929c6baa2b5d75c508429fa11f` (GDSC2.zip), enforced in notebook | Genome Research Ltd academic terms (internal research/education; no resale or commercial services) [PAPER] |
| Archive source of the exact GDSC1/GDSC2 files | **DrEvalPy dataset, Zenodo** | DOI 10.5281/zenodo.21807175 (concept DOI 10.5281/zenodo.12633909), "Dataset for drevalpy", published 2026-08-05; notebook constant `ZENODO_GDSC_RECORD = "21807175"` | https://zenodo.org/records/21807175 ; preprocessing code https://github.com/daisybio/preprocess_drp_data and https://github.com/daisybio/drevalpy | **[VERIFIED]** the record's `GDSC1.zip` and `GDSC2.zip` MD5s equal the notebook's constants | CC BY 4.0; creators Bernett, Iversen, Picciani et al. |
| External zero-shot screen | CTRPv2 PharmacoSet (PharmacoDB group) | DOI 10.5281/zenodo.21721747 (v1, 31 Jul 2026; concept DOI 10.5281/zenodo.21721746) | https://zenodo.org/records/21721747 | **[VERIFIED]** MD5 of the five files used: `sample.tsv` 842e01f2a00005aeb25888f066472df0; `treatment.tsv` e63276ceaa5fcc9eb677dc4a1f32caba; `recomputed_profiles.tsv` d14883e64d1563333892bca407339eaf; `recomputed_profile_qc.tsv` f8fd34b7caaf5257d7c31666f0f2d3c6; `v21_auc_sensitivities.tsv` beaac1e7d5804235857c4a64cacebd1a | CC BY 4.0 |
| Chemical language model | DeepChem/ChemBERTa-77M-MTR (384-D) | SHA-256 `b5b72faaf745ea31452e61dd976dd63ade9bafebf7867e478e03b02039b7ea07` (from `audit/split_and_leakage_diagnostics.csv`) | https://huggingface.co/DeepChem/ChemBERTa-77M-MTR | Non-zero hard gate | see model card |
| Frozen cohort | `frozen_multimodal_response_cohort_v1.csv` (419,046 rows, 921 cell lines, 404 compounds) | SHA-256 `27591b8fbc904cb1bd457aea6521d3a1f1772187d7f08f8f715b065159f1c578` | Derived artefact, not public; Rev 12 says it is to be released at [DATASET URLS] | Recorded, matches Confirmation Plan V3 | n/a |

Omics, SMILES and SMILES-vectors: **resolved from the earlier artefact** `GNN\DISCOVER_AI_FINAL_STUDY\expected_custom_data_files.json` (copied to `data/expected_custom_data_files_from_earlier_artifact.json`; its cohort SHA-256 and locked-row hashes are identical to V3). Per that file, `GDSC1.csv`, `GDSC2.csv`, `drug_smiles.csv`, `drug_smilesvec.csv` (smv_0..99), `gene_expression.csv`, `mutations.csv` and `copy_number_variation_gistic.csv` come from the DrEvalPy Zenodo record 21807175 (`GDSC1.zip` 546,946,578 bytes, MD5 a338d837e449538ff9726a9dcd02629f; `GDSC2.zip` 521,509,357 bytes, MD5 49dc16929c6baa2b5d75c508429fa11f), keyed by `cellosaurus_id` and `pubchem_id`. The CID-to-SMILES crosswalk digest is SHA-256 `c886fc74aac55cc2bedf9bfa8c2028f387e0ae993b25e15f1bcd7cbb162b31f2`. In the authors' Kaggle run these were read from `/kaggle/input/datasets/panchadip/notebook-output/structure_audit_artifacts/gdsc_processed_source/{GDSC1,GDSC2}/`. Note: the manuscript itself still cites only cancerrxgene.org and should be corrected to credit DrEvalPy (section 4).

### Planned but NOT completed
`PHARMACODB_EXT_SCREENS = CCLE, PRISM, gCSI, FIMM, GRAY, UHNBreast, NCI60` were queried live through the PharmacoDB 2.0 GraphQL endpoint (https://pharmacodb.ca/graphql, https://pharmacodb.ca) [NOTEBOOK]. The manuscript (Sec. 6.10) states only one screen completed, so no pooled DerSimonian-Laird estimate is reported. Do **not** claim PharmacoDB multi-screen results.

## 2. Software and models
RDKit (https://www.rdkit.org); PyTorch; NumPy; SciPy; scikit-learn; LightGBM; XGBoost (imported in notebook); Hugging Face `transformers`; pandas; matplotlib. Reference run: Python 3.13.16, PyTorch 2.11.0+cu130, NumPy 2.1.3, pandas 2.3.3, Tesla T4 14.56 GB, Linux 6.18.55 (Colab/Kaggle).

## 3. Manuscript references for the resources
- GDSC: Yang W et al. (2013) Nucleic Acids Res 41:D955-D961 [37]; Iorio F et al. (2016) Cell 166:740-754 [38].
- GDSC assay differences: Sanger Cancer Dependency Map docs (URL above) [39]; Foy R, Lew KX, Saurin AT (2024) npj Breast Cancer 10:19, https://doi.org/10.1038/s41523-024-00624-8 [44].
- Cellosaurus: Bairoch A (2018) J Biomol Tech 29(2):25-38, https://doi.org/10.7171/jbt.18-2902-002 [40].
- PubChem: Kim S et al. (2023) Nucleic Acids Res 51(D1):D1373-D1380, https://doi.org/10.1093/nar/gkac956 [41].
- CTRPv2: Rees MG et al. (2016) Nat Chem Biol 12(2):109-116, https://doi.org/10.1038/nchembio.1986 [42]; Seashore-Ludlow B et al. (2015) Cancer Discov 5(11):1210-1223, https://doi.org/10.1158/2159-8290.CD-15-0235 [43].
- PharmacoDB: Smirnov P et al. (2018) NAR 46(D1):D994-D1002, https://doi.org/10.1093/nar/gkx911 [31]; Feizi N et al. (2022) NAR 50(D1):D1348-D1357, https://doi.org/10.1093/nar/gkab1084 [32].
- PRISM: Corsello SM et al. (2020) Nat Cancer 1:235-248, https://doi.org/10.1038/s43018-019-0018-6 [33]; CCLE: Ghandi M et al. (2019) Nature 569:503-508, https://doi.org/10.1038/s41586-019-1186-3 [34]; pharmacogenomic consistency: Safikhani Z et al. (2017) F1000Research 5:2333, https://doi.org/10.12688/f1000research.9611.3 [35].
- ChemBERTa: Ahmad W et al. (2022) arXiv:2209.01712 [26]; Ross J et al. (2022) Nat Mach Intell 4:1256-1264, arXiv:2106.09553 [27].
- ECFP: Rogers D, Hahn M (2010) J Chem Inf Model 50:742-754 [25]; RDKit [46]; MoleculeNet, Wu Z et al. (2018) Chem Sci 9:513-530 [45].
- Software: PyTorch [48], NumPy [49], SciPy [50], scikit-learn [52], LightGBM [53].
- Full reference list: manuscript pp. 43-46.

## 4. Discrepancies to resolve before submission
1. **GDSC provenance.** Manuscript cites cancerrxgene release 8.5 as the source, but the MD5-pinned archives equal the DrEvalPy Zenodo files (10.5281/zenodo.21807175). Cite DrEvalPy (Bernett et al.; check the DrEvalPy paper/GitHub for the preferred citation) and state the identifier-mapping origin. Also note the Zenodo record is a later-dated mirror than release 8.5; confirm the release the archives derive from.
2. **Placeholders.** Rev 12 Data/Code availability still contain `[DATASET URLS]`, `[GITHUB URL]`, `[ZENODO DOI]`; omics source and funding/AI disclosures are unfilled.
3. **Zenodo versions.** Both records have newer versions possible; always cite the versioned DOIs above. 
4. **Frozen cohort and the identifier-mapping step** are not public; either release it (licence permitting for GDSC) or document the rebuild.
5. **Audit status:** Gate 01 is `HARD_AUDIT_FAIL` (see `REPRODUCIBILITY.md`).

## 5. Confirmation status of every claim above
Checked against the uploaded files and `MERIT_V3_EVERYTHING.zip` (1,012 entries, 3,146,130,343 bytes, identical to the local archive; the Zenodo draft URL itself could not be accessed, so the archive was checked locally).

| Item | In zip / uploaded files? | Status |
|---|---|---|
| CTRPv2 five TSVs | Yes: `MERIT_DR_X/source/ctrp/` | **CONFIRMED**: the zip files' MD5s equal the notebook constants and the Zenodo record |
| ChemBERTa name and SHA-256, cohort SHA-256, split/locked hashes, Plan V3 SHA-256 | Yes: manifest, `configuration_summary.json`, diagnostics | **CONFIRMED** (recorded values; the cohort file itself is not in the zip) |
| Hardware/software versions | Yes: `MERIT_CME_RESULTS_MANIFEST.json` | **CONFIRMED** (only Python, PyTorch, NumPy, pandas; others not recorded) |
| 18 external-transfer rows, one-shot locked test, gate statuses | Yes | **CONFIRMED** |
| GDSC1.zip / GDSC2.zip MD5s | Notebook constants only; archives not in zip | **CONFIRMED against Zenodo 21807175 only** (external check) |
| GDSC release 8.5 (27 Oct 2023) | Paper only | **UNCONFIRMED**: no artefact records it |
| DrEvalPy (Zenodo 21807175) as the origin of the GDSC files and omics | Earlier artefact `expected_custom_data_files.json` states `zenodo_record: 21807175` with size and MD5 | **CONFIRMED** (earlier artefact + MD5 match + Zenodo API) |
| Omics source (expression, mutation, GISTIC CNV) | Earlier artefact | **CONFIRMED**: `gene_expression.csv`, `mutations.csv`, `copy_number_variation_gistic.csv` in the DrEvalPy GDSC archives (paper does not name it) |\n| Frozen cohort CSV (`data/frozen_multimodal_response_cohort_v1.csv`) and locked-row files | **Not in the zip or uploads** | **NOT AVAILABLE**: only its SHA-256 and rebuild inputs are known; rebuild requires the original identifier-mapping step |
| PharmacoDB screens | Earlier artefact `external_multi/extval_manifest.json` and `tables/extval_datasets.csv` (CCLE, PRISM, gCSI, FIMM, GRAY, UHNBreast, NCI60 all "downloaded"; also DepMap catalogue https://depmap.org/portal/api/download/files and PubChem PUG https://pubchem.ncbi.nlm.nih.gov/rest/pug for identity mapping) | **EARLIER VERSION ONLY**: V3 itself completed one screen (CTRPv2), per the paper and `audit/` files. Do not report the earlier screens as V3 results |
| Licence (MIT), authors beyond P. Bhattacharjee, affiliations, ORCIDs | No | **NOT SPECIFIED**: the LICENSE is a placeholder choice to confirm |
| ChemBERTa licence | No | Not checked; look it up on the model card |
| Zenodo/GitHub DOIs and URLs of this release | No | Not yet created |

Another inconsistency to check: the Rev 12 abstract gives 73.1% (88.1% in-range) for the potency offset, whereas the V3 notebook text says 72-76% and ~83%.


## 6. Archive integrity (from the earlier `cold-start-drug-response-prediction` README, re-checked)
`MERIT_V3_EVERYTHING.zip`: 3,146,130,343 bytes, 1,012 entries, SHA-256 `D5F16F49DDABE2A6217CA24D5AC5BC6D9D6698E290A2C15D4513ED7B107CAAC3` (**recomputed locally: matches**). Zenodo draft DOI 10.5281/zenodo.25502256 is reserved and not citable until published. Correction to that README: the candidate notebook's SHA-256 is `54f3e7ae76a48f203b76137e6a3e20866d7ee228dd14e974eaeaf334b1ae7183` (the README has a typo in the middle). The ZIP contains no notebook; the manifest's recorded notebook (`4ae6e104…cc75c`, 390,139 bytes) is missing.

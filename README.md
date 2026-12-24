# Data for machine-learning band-offset screening of van der Waals thermoelectric superlattices

This repository contains the datasets for the machine-learning band-offset
screening part of the manuscript:

**Design of van der Waals Thermoelectric Superlattices by Machine-Learning
Band-Offset Screening and Cross-Plane Kinetic-Energy Filtering**

The repository contains the 1206-entry C2DB training set (descriptor table and
structure JSON), the structures of the 40 final candidate materials, and their
six-model work-function predictions.

It does **not** contain DFT slab calculations, transport-evaluation data, SHAP
data, or the other raw data underlying Figures 1–5 and S1–S16.

## Files

### `SI_Table_training_set.csv`
- 1206 C2DB entries used to train the work-function models.
- The table includes the 70 selected descriptors, the target PBE work function
  (`WF_PBE_eV`), the PBE band gap (`gap_PBE_eV`), and metadata.
- The table has 323 columns. The columns `gap_PBE_eV.1` and `Ehull_eV_atom.1`
  are duplicates of `gap_PBE_eV` and `Ehull_eV_atom`, respectively.

### `C2DB_structures_1206.json`
- Structures of the 1206 training entries.
- The JSON keys are C2DB identifiers (`uid`).
- Each entry contains atomic numbers, positions, cell, and additional metadata.

### `SI_Table_candidates_predictions.csv`
- Work-function predictions for the 40 final candidate materials.
- Columns:
  - `TabPFN`, `XGBoost`, `LightGBM`, `SVR`, `ExtraTrees`, `RandomForest`:
    predictions from the six individual models;
  - `WF_pred`: arithmetic mean of the six model predictions;
  - `WF_std`: standard deviation of the six model predictions;
  - `gap_MP`: PBE band gap from the Materials Project.
- Units: work function and band gap in eV.

### `mp_candidates_structures.json`
- Structures of the 40 final candidate materials.
- Each item contains `mp_id`, `formula`, and a serialized pymatgen `Structure`.

## Data construction

- Training set: C2DB entries with formation energy within 0.05 eV/atom of the
  convex hull, a band gap of 0.1–1.5 eV (HSE06 or PBE), and 2–5 elements.
- The HSE06 and PBE candidate sets were merged and deduplicated to 1227 entries.
- After removing 21 entries without a PBE work function, 1206 entries remained.
- The target is the PBE work function.
- Before predicting the 40 candidates, 15 training entries that overlapped with
  the candidate materials and the Bi2Te3 reference (16 entries in total) were
  removed. The six models were then retrained on the remaining 1190 entries.
- The candidate structures were relaxed with a graph neural network (GNN)
  before descriptor calculation.
- The 70 descriptors were generated with pymatgen and matminer.
- `WF_pred` is the arithmetic mean of the six model predictions.

## Data sources and attribution

The data are derived from the following public databases:

- **Computational 2D Materials Database (C2DB)**
  - Haastrup et al., *2D Mater.* 5 (2018) 042002,
    doi:10.1088/2053-1583/aacfc1
  - Gjerding et al., *2D Mater.* 8 (2021) 044002,
    doi:10.1088/2053-1583/ac1059
  - C2DB website: https://c2db.fysik.dtu.dk/

- **Materials Project (MP)**
  - Jain et al., *APL Mater.* 1 (2013) 011002,
    doi:10.1063/1.4812323
  - Materials Project website: https://materialsproject.org/

C2DB data are distributed under CC BY-NC 4.0. Materials Project data are
distributed under CC BY 4.0. Attribution to both databases is required.

## License

- C2DB-derived files (`SI_Table_training_set.csv`,
  `C2DB_structures_1206.json`) are released under **CC BY-NC 4.0**.
- Materials Project-derived content (`mp_candidates_structures.json`) is
  subject to the Materials Project's **CC BY 4.0** license.
- The work-function predictions (`SI_Table_candidates_predictions.csv`) are
  released under **CC BY-NC 4.0**; the `gap_MP` column originates from the
  Materials Project and remains under CC BY 4.0.

The full CC BY-NC 4.0 text is in `LICENSE`. The full CC BY 4.0 text is in
`LICENSE-MP`.

## Citation

If you use these data, please cite the manuscript and the C2DB and Materials
Project references listed above.

## Contact

For questions about the data, please contact the corresponding author of the
manuscript.

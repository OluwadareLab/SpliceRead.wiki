# Script Usage

This page documents all runnable scripts in the `SpliceRead` repository along with their purpose, expected inputs, outputs, and example commands.

---

## `run.py`

**Purpose**: Train and evaluate the classifier with 5-fold cross-validation.

**Input**: `data/train/` (organized by POS/ACC/CAN, POS/ACC/NC, etc.)

**Output**:

* Trained models saved to `model_files/`
* Evaluation metrics printed to console

**Command**:

```bash
python3 run.py
```

**With optional negative examples**:

```bash
python3 run.py --include_neg
```

---

## `run_generator.py`

**Purpose**: Generate synthetic non-canonical sequences using ADASYN on one-hot encoded data.

**Input**:

* `data/train/POS/ACC/NC`
* `data/train/POS/DON/NC`

**Output**:

* `data/train/POS/ACC/ADASYN_TEST/`
* `data/train/POS/DON/ADASYN_TEST/`

**Command**:

```bash
python3 scripts/data_augmentation/run_generator.py
```

---

## `run_feature_space_adasyn.py`

**Purpose**: Generate synthetic data using GC/AT content features and ADASYN.

**Input**:

* Canonical/Non-canonical sequences from:

  * `data/train/POS/ACC/CAN`, `data/train/POS/ACC/NC`
  * `data/train/POS/DON/CAN`, `data/train/POS/DON/NC`

**Output**:

* `data/train/POS/ACC/ADASYN_SYN/`
* `data/train/POS/DON/ADASYN_SYN/`

**Command**:

```bash
python3 scripts/data_augmentation/run_feature_space_adasyn.py
```

---

## `run_visualization.py`

**Purpose**: Plot GC/AT content distribution for canonical, non-canonical, and synthetic samples.

**Input**:

* Canonical: `data/train/POS/ACC/CAN`
* Non-Canonical: `data/train/POS/ACC/NC`
* Synthetic: `data/train/POS/ACC/ADASYN_SYN`

**Output**:

* `Acceptor_Sequences_Canonical_vs_Non_Canonical.png`
* `Acceptor_Sequences_Canonical_vs_Combined_Non_Canonical.png`

**Command**:

```bash
python3 scripts/visualization/run_visualization.py \
  --canonical data/train/POS/ACC/CAN \
  --noncanonical data/train/POS/ACC/NC \
  --synthetic data/train/POS/ACC/ADASYN_SYN \
  --title "Acceptor Sequences"
```

---

## `run_shap_logo.py`

**Purpose**: Generate SHAP-weighted sequence logo to interpret the model's decision-making process.

**Input**:

* Trained model: `models/SpliceRead_model.h5`
* Sequences from: `data/train/POS/ACC`

**Output**:

* `output/acceptor_shap_logo.png`

**Command**:

```bash
python3 scripts/interpretation/run_shap_logo.py \
  --model models/SpliceRead_model.h5 \
  --data data/train/POS/ACC \
  --samples 100 \
  --class_index 1 \
  --output output/acceptor_shap_logo.png
```

---

If any script fails to run, verify that the data/model paths are correctly replaced and that you are running the command from within the Docker container.

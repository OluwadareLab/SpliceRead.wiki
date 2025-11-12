# Execution Instructions

This page documents all runnable scripts in the `SpliceRead` repository along with their purpose, expected inputs, outputs, and example commands.

---

### 1. Train & Evaluate

**Purpose**: Trains and evaluate the SpliceREAD model using 5-fold cross-validation.

**Arguments**:

| Flag                              | Description                                                      |
|-----------------------------------|------------------------------------------------------------------|
| `--three_class_no_synthetic`      | Use to train the model **without** synthetic data                |
| `--three_class`                   | Use to train the **with** synthetic data (default)               |
| `--synthetic_ratio <float>`       | % ratio of non-canonical to canonical sequences (default: 100.0) |
| `--use_smote`                     | Generate synthetic data with **SMOTE** (instead of ADASYN)       |
| `--show_progress`                 | Display progress bars during data loading                        |
| `--sequence_length <400\|600>`    | Sequence length in bp (default: 600)                             |
| `--train_dir <path>`              | Directory for training data                                      |
| `--test_dir <path>`               | Directory for test data                                          |
| `--model_dir <path>`              | Where trained models are saved                                   |
| `--output_dir <path>`             | Where evaluation outputs & logs go                               |
| `--model_path <path>`             | Path to a pre-trained model for evaluation                       |
| `--folds <int>`                   | Number of cross-validation folds (default: 5)                    |



**Command**:

```bash
python3 run.py [options]
```

**Example**:

We provide two training modes: “cv” for cross-validation and “final” for final model training. In the final mode, the model automatically generates test results once training is complete.

```bash
python3 run.py --three_class \
  --mode final \
  --synthetic_ratio 5 \
  --sequence_length 400 \
  --train_dir ./to_zenodo/data_400bp/train \
  --test_dir ./to_zenodo/data_400bp/test \
  --model_dir ./trained_model \
  --output_dir ./output \
  --show_progress
```
To evaluate a pretrained 600 bp or 400bp model, download the model_files archive from Zenodo. Note: We have provided the pretrained model, which was trained on sequences of length 600 and 400.

**Arguments**:
| Flag                          | Description                                                          |
|-------------------------------|----------------------------------------------------------------------|
| `--model_path <path>`         | Path to the trained model file (HDF5, e.g. `.h5`) (required)         |
| `--test_data <path>`          | Directory containing test sequences organized by class (required)    |
| `--out_dir <path>`            | Directory to save evaluation report (default: `./evaluation_results`)|
| `--sequence_length <600>`     | Sequence length in base pairs (default: `600`)                       |
| `--show_progress`             | Show progress bars while loading test data    

**Example**
```bash
```bash
python3 test.py \
  --model_path <path_to_model> \
  --test_dir <path_to_test_data> \
  --output_dir <path_to_output_directory> \
  --sequence_length <400 or 600> \
  --show_progress
```

---

### 2. `Visualization`
**Purpose**: Visualizes GC/AT nucleotide content using scatter plots.

To visualize GC/AT nucleotide content, first we have to generate synthetic sequences using ADASYN. Synthetic data is already provided in zenodo archive you can use that as well.

#### 2.1. `run_generator.py`

**Purpose**: Generates synthetic non-canonical sequences using ADASYN in one-hot encoding space.

**Arguments**:

| Flag                          | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| `--ratio <float>`             | % ratio of non-canonical to canonical sequences (e.g., `100` for equal)     |
| `--acc_can <path>`            | Path to canonical acceptor sequences                                        |
| `--acc_nc <path>`             | Path to non-canonical acceptor sequences                                    |
| `--don_can <path>`            | Path to canonical donor sequences                                           |
| `--don_nc <path>`             | Path to non-canonical donor sequences                                       |
| `--out_acc <path>`            | Output folder to save synthetic acceptor sequences                          |
| `--out_don <path>`            | Output folder to save synthetic donor sequences                             |
| `--use-smote`                 | Use SMOTE instead of ADASYN for synthetic sequence generation (optional)    |


**Example**:

```bash
python3 scripts/data_augmentation/run_generator.py \
  --ratio 100 \
  --acc_can ./to_zenodo/data_400bp/train/POS/ACC/CAN \
  --acc_nc ./to_zenodo/data_400bp/train/POS/ACC/NC \
  --don_nc ./to_zenodo/data_400bp/train/POS/DON/CAN \
  --don_nc ./to_zenodo/data_400bp/train/POS/DON/NC \
  --out_acc ./to_zenodo/data_400bp/train/POS/ACC/ADASYN/ADASYN_100 \ # make sure that ADASYN, CAN, NC are in same folder or place
  --out_don ./to_zenodo/data_400bp/train/POS/DON/ADASYN/ADASYN_100 
```


#### 2.2. `run_visualization.py`

**Purpose**: Visualizes GC/AT nucleotide content using scatter plots.

**Arguments**:

| Flag                          | Description                                                           |
|-------------------------------|-----------------------------------------------------------------------|
| `--canonical <path>`          | Directory containing canonical sequences                              |
| `--noncanonical <path>`       | Directory containing non-canonical sequences                          |
| `--synthetic <path>`          | Directory containing synthetic sequences                              |
| `--title <str>`               | Title prefix for each plot (used in figure titles and filenames)      |
| `--output <path>`             | Directory to save generated plots                                     |


**Example**:

```bash
python3 scripts/visualization/run_visualization.py \
  --canonical ./to_zenodo/data_600bp/train/POS/ACC/CAN \
  --noncanonical ./to_zenodo/data_600bp/train/POS/ACC/NC \
  --synthetic ./to_zenodo/data_600bp/train/POS/ACC/ADASYN/ADASYN_100 \
  --title "Acceptor Sequences" \
  --output ./plots
```

---

### 3. Interpretation

**Purpose**: Computes SHAP values and generates sequence logo plots to interpret model decisions.

**Input**:

* Trained model: `models/SpliceRead_model.h5`
* Data folder: `data/train/POS/ACC`

**Output**:

* SHAP logo plot: `output/acceptor_shap_logo.png`

**Command**:
To generate PWM Information Logo and Signed SHAP Contribution Logo:
Example: 
```bash
python3 scripts/interpretation/run_shap_cwm_pwm.py \
  --model models/SpliceRead_model.h5 \
  --data data/train/POS/ACC \
  --samples 256 \ 
  --class_index 0 \
  --seq_len 400 \
  --start 190 \
  --end 210 \
  --cwm_png output/shap_signed_logo.png \
  --pwm_info_png output/pwm_info_logo.png
```

---

If any script fails to run, verify that the data/model paths are correctly replaced and that you are running the command from within the Docker container.

# Data and Models

This page outlines how the data and pretrained model files are structured, and how to use them with SpliceRead.

---

## 📦 Zenodo Archive

All data and pretrained models can be downloaded from:

**DOI:** [https://doi.org/10.5281/zenodo.15538290](https://doi.org/10.5281/zenodo.15538290)

Download and extract `SpliceRead_Files.zip` to obtain:

* `data/` (formatted for input to the pipeline)
* `models/` (contains usable pretrained `.h5` files)

---

## 📁 Data Structure

```
data_600bp/
├── train/
│   ├── NEG/
│   │   ├── ACC/     # Negative examples near acceptor sites
│   │   └── DON/     # Negative examples near donor sites
│   └── POS/
│       ├── ACC/     # Positive acceptor sites
│       │   ├── ADASYN/  # Synthetic non-canonical sequences (ADASYN)
│       │   ├── CAN/     # Canonical sequences
│       │   └── NC/      # Real non-canonical sequences
│       └── DON/     # Positive donor sites
│           ├── ADASYN/  # Synthetic non-canonical sequences (ADASYN)
│           ├── CAN/     # Canonical sequences
│           └── NC/      # Real non-canonical sequences
└── test/
    ├── NEG/
    │   ├── ACC/     # Negative examples near acceptor sites
    │   └── DON/     # Negative examples near donor sites
    └── POS/
        ├── ACC/     # Positive acceptor sites
        └── DON/     # Positive donor sites
```

Each file in `CAN`, `NC`, and `ADASYN` is a `.txt` file containing a DNA sequence of length 600.

---

## 📁 Model Structure

```
models/
└── SpliceRead_model.h5      # Trained Keras model (can be used for SHAP logo)
```

Other folders (e.g., `model_files/`) may contain fold-specific models named like:

```
model_files/
└── best_model_fold_1.h5
└── best_model_fold_2.h5
...
```

These are generated during k-fold training from `run.py`.

---

## 🛠️ Notes

* All `.txt` files should be plain text with only nucleotide characters (`A`, `C`, `G`, `T`).
* Sequence length should be exactly 600 characters.
* Do not place unrelated files (e.g., CSVs, logs) in the `CAN`, `NC`, or synthetic folders.

See the [[Setup Guide](https://chatgpt.com/g/g-p-6806eaccef808191896cfc3e322511c3-spliceread/c/Setup-Guide)](./Setup-Guide) to correctly place these folders in your repository.
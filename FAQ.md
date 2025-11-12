# Frequently Asked Questions (FAQ)

---

### ❓ What is SpliceREAD?

SpliceREAD is a deep learning framework for splice site classification, designed to improve the detection of both canonical and non-canonical splice sites through the use of residual blocks and synthetic data augmentation (ADASYN).

---

### ❓ How do I install SpliceREAD?

You do not need to install dependencies manually. Simply build the Docker image provided in the repository:

```bash
docker build -t spliceread .
```

---

### ❓ How do I run the model?

Start a Docker container and run the training script:

```bash
docker run -it --name spliceread-container \
  -v /path/to/SpliceRead:/workspace/SpliceRead \
  spliceread /bin/bash

cd /workspace/SpliceRead
python3 run.py
```

---

### ❓ Where can I get the dataset and pretrained models?

Download from our official Zenodo archive:
[https://doi.org/10.5281/zenodo.15538290](https://doi.org/10.5281/zenodo.15538290)

---

### ❓ What folder structure is expected after downloading the files?

Replace the placeholder `data/` and `models/` folders with the ones extracted from `SpliceRead_Files.zip`.

---

### ❓ What if I want to test without training a model?

Use the provided `SpliceRead_model.h5` in the `models/` folder and run evaluation/interpretation scripts directly.

---

### ❓ How do I visualize nucleotide content?

Use the `run_visualization.py` script:

```bash
python3 scripts/visualization/run_visualization.py \
  --canonical data/train/POS/ACC/CAN \
  --noncanonical data/train/POS/ACC/NC \
  --synthetic data/train/POS/ACC/ADASYN_SYN \
  --title "Acceptor Sequences"
```

---

### ❓ How do I interpret model decisions?

Use the SHAP-based logo script:

```bash
python3 scripts/interpretation/run_shap_logo.py \
  --model models/SpliceRead_model.h5 \
  --data data/train/POS/ACC \
  --samples 100 \
  --class_index 1 \
  --output output/acceptor_shap_logo.png
```

---

### ❓ Who should I contact for support?

Email:

* Sahil Thapa: [[sahilthapa@my.unt.edu](mailto:sahilthapa@my.unt.edu)](mailto:sahilthapa@my.unt.edu)
* Prof. Oluwadare: [[Oluwatosin.Oluwadare@unt.edu](mailto:Oluwatosin.Oluwadare@unt.edu)](mailto:Oluwatosin.Oluwadare@unt.edu)
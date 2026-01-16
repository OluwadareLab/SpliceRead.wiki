# Docker Environment

This guide walks you through setting up a Docker-based environment to run SpliceREAD without dependency issues or local configuration problems.

---

## 1. Why Docker?

Docker ensures a consistent, isolated environment with all necessary dependencies, regardless of the underlying system. This avoids compatibility issues and simplifies deployment.

---

## 2. Prerequisites

* Install [[Docker Engine](https://docs.docker.com/engine/install/)](https://docs.docker.com/engine/install/) on your machine.
* Verify installation with:

```bash
docker --version
```

---

## 3. Build the Docker Image

Navigate to the root of the cloned `SpliceRead` repository and run:

```bash
docker build -t spliceread .
```

This uses the provided `Dockerfile` to install Python 3.6, TensorFlow 2.6.2, and other dependencies such as:

* `numpy`
* `pandas`
* `scikit-learn`
* `shap`
* `matplotlib`
* `logomaker`
* `imbalanced-learn`

---

## 4. Start the Docker Container

```bash
docker run -it --name spliceread-container \
  -v /path/to/local/SpliceRead:/workspace/SpliceRead \
  spliceread /bin/bash
```

This mounts the local folder into the container at `/workspace/SpliceRead`.

Inside the container:

```bash
cd /workspace/SpliceRead
```

---

## 5. Notes

* **GPU support:** The current Dockerfile supports both CPU and GPU. For GPU acceleration, consider using an NVIDIA base image and installing CUDA/cuDNN-compatible TensorFlow versions.
* **No requirements.txt:** All dependencies are installed directly via the Dockerfile. No virtualenv or pip install step is needed separately.

---

## 6. Exit and Restart

To exit:

```bash
exit
```

To restart the container later:

```bash
docker start -ai spliceread-container
```
# Setup Guide

This guide will walk you through setting up the SpliceRead environment, downloading the required files, and getting started with Docker.

---

## 1. Clone the Repository

```bash
git clone https://github.com/OluwadareLab/SpliceRead.git
cd SpliceRead
```

---

## 2. Download Data and Models

Download the Zenodo archive `SpliceRead_Files.zip`:

📦 **DOI**: [https://doi.org/10.5281/zenodo.15538290](https://doi.org/10.5281/zenodo.15538290)

Then extract it and **replace** the following folders in the repo:

* Replace the placeholder `data/` folder with the one from the archive.
* Replace the placeholder `models/` folder with the extracted model folder.

Your structure should now look like:

```
SpliceRead/
├── data/
├── models/
├── scripts/
├── Dockerfile
└── README.md
```

---

## 3. Build the Docker Image

Ensure Docker is installed on your system.

Then build the image:

```bash
docker build -t spliceread .
```

---

## 4. Start the Docker Container

```bash
docker run -it --name spliceread-container \
  -v /absolute/path/to/SpliceRead:/workspace/SpliceRead \
  spliceread /bin/bash
```

Once inside the container:

```bash
cd /workspace/SpliceRead
```

You're now ready to run scripts from inside the container.

---

If you're unfamiliar with Docker, see [[Docker Environment](https://chatgpt.com/g/g-p-6806eaccef808191896cfc3e322511c3-spliceread/c/Docker-Environment)](./Docker-Environment) for a breakdown of what's included in the image.
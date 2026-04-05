# Enhancing Vulnerability Detection in Rust Programs Through LLVM-IR-Derived Code Property Graph Embeddings

This repository contains the dataset artifacts and notebook used for a research project on Rust vulnerability detection using LLVM-IR-derived Code Property Graph (CPG) embeddings.

## Overview

The project examines whether LLVM-IR-derived CPG representations provide a stronger basis for vulnerability classification in Rust programs than simpler representations.

The repository includes:
- safe and vulnerable dataset archives
- LLVM IR (`.ll`) artifacts
- CPG JSON artifacts
- the main notebook used for experimentation

## Repository Structure

```text
rust-cpg-embedding-vuln-detection/
├── notebooks/
│   └── cpg_gnn_xgb_v1.ipynb
├── safe/
│   ├── llvm_ir.zip
│   ├── json.zip
│   └── README.txt
├── vulnerable/
│   ├── llvm_ir.zip
│   ├── json.zip
│   └── README.txt
├── .gitattributes
├── .gitignore
└── README.md
```


## Downloading the Full Repository

Because some files are tracked with Git LFS, the most reliable way to download the full repository is:

```bash
git clone https://github.com/Boshra-01/rust-cpg-embedding-vuln-detection.git
cd rust-cpg-embedding-vuln-detection
git lfs pull
```

## Main Notebook

The main notebook in this repository is:

`notebooks/cpg_gnn_xgb_v1.ipynb`

It can be opened in Jupyter Notebook, JupyterLab, or Google Colab.

## Notes

- Large dataset files are stored as zip archives.
- Git LFS is required to retrieve the full contents of large files after cloning.
- This repository is intended to support understanding, reuse, and reproducibility of the project artifacts.


## Author

**Syeda Jannatul Boshra**  
MS in Computer Science  
Texas A&M University-San Antonio

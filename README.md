# NTUA Machine Learning Labs

Clean portfolio repository for individual lab work from the Machine Learning course at NTUA ECE.

This repository keeps the analysis notebooks and technical summaries while excluding raw assignment PDFs, large datasets, private submission details, and generated output files.

## Project Overview

The project contains two machine learning lab notebooks:

- `Lab 1`: supervised binary classification with tabular weather data.
- `Lab 2`: unsupervised clustering, PCA, hyperspectral image analysis, and pretrained CNN feature extraction for remote-sensing image clustering.

The notebooks preserve the original modeling logic, but the repository has been reorganized for readability, reproducibility, and public presentation.

## Academic Context

These notebooks were developed as individual academic lab assignments for the Machine Learning course at the School of Electrical and Computer Engineering, National Technical University of Athens.

## Lab 1 Summary

`notebooks/lab1_classification.ipynb` presents a supervised classification workflow:

- exploratory data analysis for tabular weather data
- feature engineering and preprocessing
- missing-value handling, scaling, and one-hot encoding
- baseline classifiers with shared preprocessing pipelines
- validation evaluation with F1 score and classification reports
- grid-search model tuning
- local submission-file generation under `outputs/`

## Lab 2 Summary

`notebooks/lab2_clustering_pca_cnn.ipynb` presents an unsupervised learning workflow:

- hyperspectral image loading and visualization
- spectral signature analysis
- KMeans clustering
- Fuzzy C-Means clustering
- PCA dimensionality reduction
- clustering metrics including Adjusted Rand Index and Silhouette Score
- MobileNetV3Small feature extraction for EuroSAT images
- comparison between CNN-feature clustering and raw-pixel clustering

## Tech Stack

- Python 3.10
- NumPy
- pandas
- matplotlib
- seaborn
- scikit-learn
- TensorFlow / Keras
- fuzzy-c-means
- Jupyter

## Repository Structure

```text
ntua-machine-learning-labs/
├── README.md
├── .gitignore
├── requirements.txt
├── environment.yml
├── notebooks/
│   ├── lab1_classification.ipynb
│   └── lab2_clustering_pca_cnn.ipynb
├── docs/
│   ├── README.md
│   ├── lab1_summary.md
│   └── lab2_summary.md
├── data/
│   └── README.md
└── outputs/
    └── README.md
```

## Setup

Using `venv`:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Using conda:

```bash
conda env create -f environment.yml
conda activate ntua-ml-labs
```

## Data

Large datasets are not included. Place local data files according to `data/README.md` before running the notebooks.

## Running

Start Jupyter from the repository root:

```bash
jupyter lab
```

Then run the notebooks in `notebooks/`. Generated submissions, extracted features, plots, and other output files should be written under `outputs/` and are ignored by Git.

## Exclusions

The repository intentionally excludes:

- raw assignment PDFs
- large datasets
- generated CSV, NumPy, zip, model, and output files
- local environment folders and editor metadata
- private course-submission details

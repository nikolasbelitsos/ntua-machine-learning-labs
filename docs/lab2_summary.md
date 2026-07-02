# Lab 2: Clustering, PCA, and CNN Feature Extraction

## Objective

Lab 2 is organized as an unsupervised learning project with two parts:

1. hyperspectral image clustering and dimensionality reduction
2. EuroSAT image clustering using pretrained CNN features and raw-pixel features

## Hyperspectral Analysis

The notebook loads `salinas_image.npy` and `salinas_labels.npy` from `data/raw/lab2/`, then:

- inspects image dimensions and class labels
- plots representative spectral channels
- visualizes the label map
- computes pixels per class
- reshapes the hyperspectral cube into a pixel-feature matrix
- samples spectral signatures from non-background classes
- computes a channel-correlation heatmap

## Clustering and PCA

The hyperspectral section compares:

- KMeans on full spectral features
- Fuzzy C-Means on full spectral features
- PCA followed by KMeans
- PCA component sweeps from one to five components

The notebook evaluates clustering with Adjusted Rand Index and Silhouette Score. Existing notebook notes report that PCA with three components retained about 99.14% of variance, and that KMeans with PCA produced a slight metric improvement over full-dimensional KMeans in the recorded run.

## CNN Feature Extraction

The EuroSAT section uses `data/raw/lab2/EuroSAT/` with class subfolders and MobileNetV3Small pretrained on ImageNet. The notebook:

- loads a small subset of EuroSAT through Keras image generators
- extracts pooled CNN feature vectors
- stores generated features under `outputs/features.npy`
- clusters CNN features with KMeans
- clusters flattened raw-pixel features with KMeans
- compares both methods with Adjusted Rand Index
- visualizes representative images from discovered clusters

Existing notebook notes report an ARI of 0.4382 for CNN features and 0.1434 for raw-pixel features in the recorded run.

## Notes

Datasets and generated feature arrays are excluded from version control. Recreate outputs locally by placing the expected data under `data/raw/lab2/` and running the notebook.

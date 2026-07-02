# Data

Large datasets are not tracked in this repository. Place the required files locally before running the notebooks.

Expected layout:

```text
data/raw/lab1/
├── train-val.csv
└── test.csv

data/raw/lab2/
├── salinas_image.npy
├── salinas_labels.npy
└── EuroSAT/
    ├── AnnualCrop/
    ├── Forest/
    ├── HerbaceousVegetation/
    ├── Highway/
    ├── Industrial/
    ├── Pasture/
    ├── PermanentCrop/
    ├── Residential/
    ├── River/
    └── SeaLake/
```

The `EuroSAT/` directory should contain image-class subfolders compatible with Keras `flow_from_directory`.

# Machine Learning Assignments (IIIT Sri City)

Each question is one Jupyter notebook. Open it from its own folder and run all cells; every figure (PNG, 300 dpi) and table (CSV) is saved to that folder's `results/`.

| Folder | Notebook | Topic | Dataset |
|---|---|---|---|
| `Q1_classification/` | `Q1_classification.ipynb` | KNN (CV), Decision Tree, SVM (RBF), deep CNN | Galaxy10 DECals |
| `Q2_regression/` | `Q2_regression.ipynb` | Linear regression (gradient descent), polynomial, Ridge, Lasso | UCI Combined Cycle Power Plant |
| `Q3a_kmeans/` | `Q3a_kmeans.ipynb` | K-Means from scratch, WCSS and elbow curve | Elden Ring weapons |
| `Q3b_pca/` | `Q3b_pca.ipynb` | PCA from scratch (covariance matrix + eigen-decomposition) | scikit-learn digits |

## Setup
```bash
pip install -r requirements.txt
```
Tested with Python 3.13. Q1's CNN uses a CUDA GPU if one is available (it falls back to the CPU, which is much slower).

## Data
- **Q1:** download `Galaxy10_DECals.h5` (≈2.6 GB) from https://astronn.readthedocs.io/en/latest/galaxy10.html and place it in `Q1_classification/`.
- **Q2:** downloaded automatically from the UCI repository on first run (`ccpp_data/`).
- **Q3a:** download `EldenRingMaxWeapons.csv` from https://www.kaggle.com/datasets/mohit55/elden-ring-weapon-data-all-affinities and place it in `Q3a_kmeans/elden dataset/`.
- **Q3b:** built into scikit-learn, no download needed.

## Notes
- Q1 caches the extracted features (`results/features.npz`) and the trained CNN (`results/cnn_weights.pt`). Delete them to recompute from scratch.
- Q1 needs about 4 GB of RAM at peak.

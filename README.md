# Complex Computing Project

This repo contains a Jupyter notebook (`CCP.ipynb`) that compares classical ML and deep learning models on the Fashion-MNIST dataset.

## What's inside
- Data loading and sanity checks (missing values, duplicates)
- Preprocessing for both classical ML (flattened) and CNN pipelines
- Models: Random Forest, SVM (RBF), MLP, and a small CNN
- Evaluation: accuracy, training time, learning curves, confusion matrix, and per-class reports

## Requirements
- Python 3.9+ recommended
- Packages: tensorflow, pandas, seaborn, scikit-learn, matplotlib, numpy

## Quick start
1. Clone the repo and open the workspace:
   ```bash
   git clone https://github.com/<your-username>/complexComputing.git
   cd complexComputing
   ```
2. (Optional) Create a virtual env:
   ```bash
   python -m venv .venv && source .venv/bin/activate
   ```
3. Install deps inside Jupyter kernel (matches notebook instructions):
   ```bash
   pip install tensorflow pandas seaborn scikit-learn matplotlib numpy
   ```
4. Launch Jupyter and run the notebook:
   ```bash
   jupyter notebook CCP.ipynb
   ```
   Run the cells in order; training the SVM and CNN can take time without a GPU.

## Outputs
- Comparison table of model accuracy and training time
- Bar charts for accuracy and time, learning curves (MLP vs CNN)
- Confusion matrix for the CNN and classification reports for all models

## Notes
- Fashion-MNIST is downloaded automatically via `tensorflow.keras.datasets`.
- If you rerun training, results are not saved to disk; export charts or tables if needed.

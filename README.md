# PCA Demo: Eigenfaces with Eigen-decomposition and SVD

Principal component analysis on face images, implemented two ways so the results can be compared.

## Data

415 face images from Prof. Ian Craw, University of Aberdeen.
Part of them are in the `Aberdeen/` folder, and the full set is in `Aberdeen.zip`.

## Steps

1. **`img2mat.py`** turns the images into a matrix and downsizes them, so PCA runs on an ordinary laptop.
   Skip the downsizing if your machine can handle full-size images.
2. **`PCA_eigen.ipynb`** computes the principal components from the eigenvectors of the covariance matrix.
3. **`PCA_SVD.ipynb`** computes them with singular value decomposition.

## Requirements

Python 3 with NumPy, matplotlib and Jupyter.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Branch, commit and pull request rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

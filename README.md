# CS5100 AI Capstone — Reproducing K-Means (MacQueen, 1967)

**Team:** Aditya Shenoy, Sacheth Nagamangala Srikanth
**Course:** CS5100 Foundations of Artificial Intelligence, Spring 2026, Northeastern University
**Instructor:** Jonathan Mwaura

## Overview

This project reproduces and extends MacQueen's 1967 K-Means paper. We implement batch K-Means (Lloyd's algorithm), K-Means++ initialization (Arthur & Vassilvitskii, 2007), and EM for Gaussian Mixture Models (Dempster, Laird, & Rubin, 1977) from scratch in NumPy. We evaluate all three on Iris, spherical synthetic, and elongated synthetic datasets.

## How to Run

Open `capstone_kmeans.ipynb` in Google Colab or Jupyter and run all cells top to bottom. Randomness is seeded so results are fully deterministic.

**Requirements:** numpy, pandas, matplotlib, scikit-learn (all pre-installed in Colab).

## Repo Contents

- `capstone_kmeans.ipynb` — all implementations, experiments, and analysis
- `FaiFinalPresentation.pdf` — final report

## References

- MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations.
- Arthur, D. & Vassilvitskii, S. (2007). K-means++: The advantages of careful seeding.
- Dempster, A. P., Laird, N. M., & Rubin, D. B. (1977). Maximum likelihood from incomplete data via the EM algorithm.
- Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis.

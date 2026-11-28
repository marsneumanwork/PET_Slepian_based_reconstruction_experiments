# PET Slepian-Based Reconstruction Experiments

Numerical experiments investigating Slepian-based approximation and reconstruction methods, comparing them with classical orthogonal bases and neural-network approaches.

The code in this repository was originally developed by Andres Felipe Lerma Pineda and subsequently extended, revised, and improved by A. Martina Neuman.

## Overview

This repository contains Jupyter notebooks, numerical experiment data, figures, trained models, and training histories for studying approximation and reconstruction using Slepian functions (prolate spheroidal wave functions, PSWFs).

The experiments explore the performance of Slepian-based methods under different sampling regimes, approximation parameters, bandwidths, and problem dimensions, alongside comparisons with classical orthogonal bases and deep-learning methods.

## Experiments

The notebooks investigate the following numerical experiments:

- **Figure 1:** Visualization of Slepian functions.
- **Figures 2–3:** Comparisons between Slepian functions and classical orthogonal bases, varying the number of samples and approximation parameters for different target functions.
- **Figure 4:** Approximation experiments under asymmetric sampling and parameter configurations.
- **Figure 5:** Effects of varying bandwidth and approximation of translated exponential functions.
- **Figure 6:** Comparisons of neural-network methods and initialization strategies.
- **Figure 7:** Deep-learning and least-squares approaches for one-dimensional approximation.
- **Figure 8:** Deep-learning and least-squares approaches for two-dimensional approximation.

## Repository contents

- `Figure *.ipynb` — Jupyter notebooks containing the numerical experiments.
- `Figures/` — Generated figures in PDF format.
- `experiment_results_*.npz` — Saved numerical experiment data.
- `Training_Results/` — Trained models, training histories, and related experimental data.

## Running the experiments

The experiments are implemented in Python using Jupyter notebooks and scientific computing libraries.

To reproduce or explore the experiments, open the relevant notebook in Jupyter and execute its cells. Depending on the experiment, the notebooks use libraries including NumPy, SciPy, Matplotlib, scikit-learn, and TensorFlow.

Some notebooks rely on previously saved numerical data, trained models, or experimental outputs included in the repository.

## Reproducibility

Numerical data, figures, model checkpoints, and training histories are included where available. The notebooks document the experimental procedures and code used to generate and analyze the results.

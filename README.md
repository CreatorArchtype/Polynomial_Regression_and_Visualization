# Polynomial Regression and Visualization Using LAPACK and Cairo in C  
### with Python-Based Data Generation

## Overview

This repository presents an academic implementation of **polynomial regression using the least-squares method**, combining **Python for data generation** with **C for high-performance numerical computation and visualization**.

The project demonstrates how modern numerical linear algebra libraries (BLAS/LAPACK) can be integrated with low-level graphics rendering (Cairo) to compute and visualize polynomial regression models efficiently and accurately. Particular emphasis is placed on numerical stability, reproducibility, and clarity of implementation.

The workflow is intentionally modular:
- **Python** is used to generate synthetic noisy data from a polynomial model.
- **C (with LAPACK/BLAS)** computes the optimal regression coefficients.
- **C (with Cairo)** visualizes the dataset and the fitted polynomial curve.

This repository is intended for educational and exploratory purposes, particularly for those interested in numerical methods, scientific computing, and systems-level implementations of statistical models.

---

## Project Structure

```text
.
├── python/
│   └── generate_data.py        # Generates synthetic polynomial data
│
├── c/
│   ├── regression.c            # Polynomial regression using LAPACK
│   └── plot.c                  # Visualization using Cairo
│
├── data/
│   └── synthetic_polynomial_data.txt
│
├── output/
│   ├── optimal_coeffs.txt
│   └── regression_plot.png
│
└── README.md



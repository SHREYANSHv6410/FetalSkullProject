# Explainable Federated Learning for Fetal Head Circumference Monitoring

A deep learning project that predicts fetal head circumference (HC) from ultrasound images using a CNN-based architecture in PyTorch.

## Overview

This project automates fetal head circumference estimation from ultrasound scans, helping support prenatal monitoring and fetal growth assessment.

## Features

- CNN-based regression model
- Ultrasound image preprocessing
- Head circumference prediction
- Training and validation pipeline
- MAE evaluation
- Loss curve visualization

## Dataset

- 999 fetal ultrasound images
- Resolution: 256×256
- Train/Validation Split: 80/20

## Results

| Metric | Value |
|----------|----------|
| MAE | 29.25 mm |
| RMSE | 39.04 mm |
| R² | 0.571 |
| Pearson r | 0.759 |

## Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Matplotlib

## Repository Structure

```
FetalSkullProject/
├── fetal.ipynb
├── loss_curve.png
├── README.md
└── .gitignore
```

## Future Work

- Federated learning deployment
- Explainable AI using Grad-CAM
- Multi-hospital evaluation
- Additional fetal biometric measurements

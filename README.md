# Handwritten Digit Recognition using Classical Machine Learning

## Overview
This project implements a classical machine learning pipeline to classify handwritten digits (0–9) using the MNIST dataset provided in CSV format.

## Dataset
- MNIST dataset in CSV format
- Each row contains:
  - Label (digit 0–9)
  - 784 pixel values (28×28 grayscale image)

## Preprocessing
- Checked for missing values
- Normalized pixel values to the range 0–1

## Models Implemented
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM with RBF kernel)
- Decision Tree
- KNN implemented from scratch (without ML libraries)

## Evaluation
- Accuracy calculated for each model
- Confusion matrices visualized
- Misclassified digits analyzed

## Results
SVM achieved the highest accuracy among all tested models, followed by KNN. The Decision Tree showed comparatively lower performance.

## Files
- `Handwritten_Digit_Recognition_MNIST.ipynb` – Executed notebook
- `Handwritten_Digit_Recognition_MNIST.pdf` – PDF export with outputs and conclusions

# Malaria Parasite Detection using CNN

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avinash-chauhan-oss/Malaria-Detection-CNN/blob/main/notebooks/01_malaria_cnn_classifier.ipynb)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/Framework-TensorFlow-FF6F00.svg)](https://www.tensorflow.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

A deep learning pipeline for automated malaria parasite detection from microscopic blood smear images, achieving **95%+ accuracy** using a custom Convolutional Neural Network.

---

## Overview

Manual malaria diagnosis requires a trained pathologist to examine blood smears under a microscope — a process that is time-consuming, error-prone, and inaccessible in resource-limited settings. This project automates detection using **deep learning**, reducing diagnosis to a single forward pass through a CNN.

**Classification task:** Binary — *Parasitized* vs. *Uninfected* erythrocytes (red blood cells).

**Dataset:** [NIH Cell Image Library](https://ceb.nlm.nih.gov/repositories/malaria-datasets/) — 27,558 labelled cell images (downloaded via Colab).

---

## Model Architecture

A custom sequential CNN built with TensorFlow/Keras:

| Layer | Details |
|-------|---------|
| **Input** | 128×128 RGB images |
| **Conv Block 1** | Conv2D(32) → BatchNorm → MaxPool → Dropout(0.25) |
| **Conv Block 2** | Conv2D(64) → BatchNorm → MaxPool → Dropout(0.25) |
| **Conv Block 3** | Conv2D(128) → BatchNorm → MaxPool → Dropout(0.25) |
| **Dense Head** | Flatten → Dense(512, ReLU) → Dropout(0.5) → Dense(1, Sigmoid) |

- **Loss:** Binary cross-entropy
- **Optimizer:** Adam (lr=1e-4)
- **Augmentation:** Random flips, rotations, and zoom for generalisation

---

## Results

| Metric | Value |
|--------|-------|
| **Test Accuracy** | ~95.6% |
| **Precision** | ~95.2% |
| **Recall** | ~95.9% |
| **AUC-ROC** | ~0.99 |

---

## Tech Stack

`Python` · `TensorFlow / Keras` · `NumPy` · `Matplotlib` · `Scikit-learn`

---

## Repository Structure

```
Malaria-Detection-CNN/
├── img/
│   └── cell_samples.png                  # Sample output visualisations
├── notebooks/
│   └── 01_malaria_cnn_classifier.ipynb   # Full training & evaluation notebook
├── LICENSE
├── preview.jpg                           # Preview image
└── README.md
```

---

## Quickstart

Run the full pipeline on Google Colab (no local setup required):

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avinash-chauhan-oss/Malaria-Detection-CNN/blob/main/notebooks/01_malaria_cnn_classifier.ipynb)

---

## Author

**Avinash Chauhan** — BS-MS Mathematics, IISER Thiruvananthapuram
🌐 [Portfolio](https://avinash-chauhan-oss.github.io)

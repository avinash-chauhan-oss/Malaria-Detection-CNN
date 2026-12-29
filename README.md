# Malaria Parasite Detection using CNN

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avinash-chauhan-oss/Malaria-Detection-CNN/blob/main/notebooks/01_malaria_cnn_classifier.ipynb)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/Framework-TensorFlow-FF6F00.svg)](https://www.tensorflow.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

A convolutional neural network (CNN) that classifies single blood cell images as parasitized or uninfected, with a test accuracy of **95.3%**.

<img src="img/cell_samples.png" alt="Sample cells with their labels" width="420"/>

---

## Overview

Malaria is often diagnosed by looking at blood smears under a microscope, which takes time and a trained person. This is a learning project that tests how well a small CNN can separate infected and healthy cells. It is not a diagnostic tool.

**Classification task:** Binary — *Parasitized* vs. *Uninfected* erythrocytes (red blood cells).

**Dataset:** [NIH Cell Image Library](https://ceb.nlm.nih.gov/repositories/malaria-datasets/) — 27,558 labelled cell images (loaded with TensorFlow Datasets, 80% training and 20% test).

---

## Model Architecture

A custom sequential CNN built with TensorFlow/Keras:

| Layer | Details |
|-------|---------|
| **Input** | 128×128 RGB images |
| **Conv Block 1** | Conv2D(32) → MaxPool |
| **Conv Block 2** | Conv2D(64) → MaxPool |
| **Conv Block 3** | Conv2D(128) → MaxPool |
| **Dense Head** | Flatten → Dense(128, ReLU) → Dense(1, Sigmoid) |

- **Parameters:** 3.3 million
- **Loss:** Binary cross-entropy
- **Optimizer:** Adam (default learning rate)
- **Training:** 5 epochs, batch size 32

---

## Results

| Metric | Value |
|--------|-------|
| **Test accuracy** | 95.3% |
| **Test loss** | 0.16 |

The validation accuracy during training is measured on the same test images. The model starts to overfit after about three epochs, so data augmentation or dropout would be a natural next step.

---

## Tech Stack

`Python` · `TensorFlow / Keras` · `TensorFlow Datasets` · `NumPy` · `Matplotlib`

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

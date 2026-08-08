# Malaria Parasite Detection using CNN 🦟 🔬

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avinash-chauhan-oss/Malaria-Detection-CNN/blob/main/notebooks/01_malaria_cnn_classifier.ipynb)
![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Library TensorFlow](https://img.shields.io/badge/Library-TensorFlow-orange.svg)
![Status Completed](https://img.shields.io/badge/Status-Completed-success.svg)

## 📌 Project Overview
Malaria is a life-threatening disease caused by parasites transmitted through the bites of infected female Anopheles mosquitoes. Manual diagnosis requires a pathologist to examine blood smears under a microscope, which is time-consuming and prone to error.

This project automates the detection process using **Deep Learning**. I built a Convolutional Neural Network (CNN) to classify microscopic images of erythrocytes (red blood cells) as either:
* **Parasitized:** Containing the Plasmodium parasite.
* **Uninfected:** Healthy cells.

## 🧠 Model Architecture
The model is a custom sequential CNN built with TensorFlow/Keras:
* **Input Layer:** Resized 128x128 RGB images.
* **Feature Extraction:** 3 Convolutional Blocks (Conv2D + ReLU + MaxPooling).
* **Classification Head:** Flatten -> Dense (128 units) -> Output (Sigmoid for binary classification).

## 📊 Visualizing the Dataset
*Sample microscopic images from the training set.*
![Blood Cell Samples](./img/cell_samples.png)

## 🚀 Key Results
* **Dataset:** Official NIH Malaria Dataset (via `tensorflow_datasets`).
* **Training Accuracy:** ~95% after 5 epochs.
* **Impact:** Demonstrates the potential of AI to assist in rapid medical diagnosis in resource-constrained regions.

## 🛠️ Tech Stack
* **Framework:** TensorFlow, Keras
* **Data Processing:** NumPy, TensorFlow Datasets
* **Visualization:** Matplotlib

## 💻 How to Run
Click the **"Open in Colab"** badge above to run the notebook directly in your browser. 

If running locally, you **must** install TensorFlow first:
```bash
git clone [https://github.com/avinash-chauhan-oss/Malaria-Detection-CNN.git](https://github.com/avinash-chauhan-oss/Malaria-Detection-CNN.git)
cd Malaria-Detection-CNN
pip install tensorflow tensorflow-datasets matplotlib numpy jupyter
jupyter notebook notebooks/01_malaria_cnn_classifier.ipynb

# Cell Infection Detection using Convolutional Neural Networks

## Overview

This project implements a **Convolutional Neural Network (CNN)** in Python to classify microscope images of blood cells as **parasitized (infected)** or **uninfected (healthy)**.
The goal is to demonstrate a simple machine learning pipeline for biological image classification.

The model is trained on the malaria cell image dataset available on **Kaggle**.

---

## Features

* Image preprocessing using OpenCV
* CNN built with TensorFlow / Keras
* Binary classification (infected vs healthy)
* Model evaluation using test accuracy

---

## Project Structure

```
ML-Cell-Detection/
│
├── ML infected cells.ipynb        # Main training notebook
├── initial.py             # Optional script version
├── README.md
└── dataset/               # Malaria cell images
```

---

## Installation

Clone the repository:

```
git clone https://github.com/yourusername/ML-Cell-Detection.git
cd ML-Cell-Detection
```

Install dependencies:

```
pip install tensorflow opencv-python numpy scikit-learn
```

---

## Usage

Run the Jupyter notebook:

```
jupyter notebook Notebook1.ipynb
```

The notebook will:

1. Load and preprocess cell images
2. Train a CNN classifier
3. Evaluate model accuracy

---

## Model Architecture

The CNN consists of:

* Convolutional layers for feature extraction
* MaxPooling layers for dimensionality reduction
* Dense layers for classification
* Sigmoid output for binary prediction

---

## Results

The trained model achieves **~90–96% test accuracy** on the malaria cell dataset.

---

## Future Improvements

* Data augmentation
* Transfer learning with pretrained CNNs
* Model interpretability (Grad-CAM visualization)

---

## Author

Connor Seckerson
Undergraduate Physics & Mathematics — Maynooth University

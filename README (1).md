# 🧠 Lecture 7 — AI & Neural Networks
## CNN Image Classification on Fashion-MNIST

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)](https://tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-Sequential_API-red?logo=keras)](https://keras.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A hands-on lecture notebook that walks through designing, training, and evaluating a **Convolutional Neural Network (CNN)** to classify grayscale clothing images from the [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) dataset.

---

## 📋 Overview

| | |
|---|---|
| **Dataset** | Fashion-MNIST — 70 000 images, 10 classes |
| **Model** | 2-block CNN + Dropout (421 K parameters) |
| **Framework** | TensorFlow / Keras |
| **Best Test Accuracy** | ~91–93 % |

---

## 🗂️ Table of Contents

1. [Project Structure](#project-structure)
2. [Learning Objectives](#learning-objectives)
3. [Dataset](#dataset)
4. [Model Architecture](#model-architecture)
5. [Results](#results)
6. [Getting Started](#getting-started)
7. [Requirements](#requirements)

---

## 📁 Project Structure

```
.
├── Lecture_7_AI_Neural_Networks.ipynb   # Main notebook
├── README.md                            # This file
└── requirements.txt                     # Python dependencies
```

---

## 🎯 Learning Objectives

By working through this notebook you will be able to:

- Load and explore an image dataset using Keras built-in utilities
- Preprocess image data (normalisation, channel expansion)
- Design a **Sequential CNN** in Keras layer by layer
- Train with **Early Stopping** to prevent overfitting automatically
- Evaluate with accuracy/loss curves, confusion matrix, and classification report
- Identify and inspect low-confidence predictions for human review

---

## 📦 Dataset

**Fashion-MNIST** is a direct drop-in replacement for the classic MNIST digits dataset, designed to be harder and more representative of real-world computer vision tasks.

| Split | Images |
|-------|--------|
| Training | 60 000 |
| Test | 10 000 |
| Image size | 28 × 28 px (grayscale) |

**10 classes:**

| Label | Class |
|-------|-------|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

---

## 🏗️ Model Architecture

```
Input (28 × 28 × 1)
        │
        ▼
Conv2D(32, 3×3, same) → ReLU → MaxPool(2×2)
        │
        ▼
Conv2D(64, 3×3, same) → ReLU → MaxPool(2×2)
        │
        ▼
Flatten → Dense(128) → ReLU → Dropout(0.3)
        │
        ▼
Dense(10, softmax)
```

| Layer | Output Shape | Parameters |
|-------|-------------|------------|
| Conv2D (32 filters) | 28 × 28 × 32 | 320 |
| MaxPooling2D | 14 × 14 × 32 | 0 |
| Conv2D (64 filters) | 14 × 14 × 64 | 18 496 |
| MaxPooling2D | 7 × 7 × 64 | 0 |
| Flatten | 3 136 | 0 |
| Dense (128) | 128 | 401 536 |
| Dropout (0.3) | 128 | 0 |
| Dense (10, softmax) | 10 | 1 290 |
| **Total** | | **421 642** |

**Training configuration:**

| Hyperparameter | Value |
|----------------|-------|
| Optimiser | Adam (lr = 0.001) |
| Loss | Sparse Categorical Cross-Entropy |
| Epochs | up to 12 (with Early Stopping) |
| Batch size | 128 |
| Validation split | 15 % |

---

## 📊 Results

- **Test accuracy:** ~91–93 %
- **Most common confusions:** Shirt ↔ T-shirt/top, Pullover ↔ Coat (visually similar garments)
- Low-confidence predictions are flagged for potential human review

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook Lecture_7_AI_Neural_Networks.ipynb
```

Or open directly in **Google Colab** by uploading the `.ipynb` file.

---

## 📦 Requirements

```
tensorflow>=2.10
numpy
matplotlib
scikit-learn
jupyter
```

See `requirements.txt` for pinned versions.

---

## 📚 Further Reading

- [Fashion-MNIST GitHub](https://github.com/zalandoresearch/fashion-mnist)
- [Keras Conv2D documentation](https://keras.io/api/layers/convolution_layers/convolution2d/)
- [CS231n — Convolutional Neural Networks for Visual Recognition](https://cs231n.github.io/)

---

*Lecture 7 · Introduction to Artificial Intelligence*

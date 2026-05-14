# CS5720 - Neural Network and Deep Learning | Home Assignment 3

**Name:** Satya Sri Lasya Mundru  
**Course:** CS5720 Neural Network and Deep Learning (Spring 2025)  
**University:** University of Central Missouri  
**GitHub:** [SATYAMUNDRU](https://github.com/SATYAMUNDRU)

---

## Overview

This repository contains all three questions of Home Assignment 3, implemented in a single Jupyter Notebook. The assignment covers core deep learning concepts — autoencoders for image reconstruction, denoising, and LSTM-based sequence classification.

---

## Contents

| Question | Topic | Dataset |
|----------|-------|---------|
| Q1 | Basic Autoencoder | MNIST |
| Q2 | Denoising Autoencoder | MNIST |
| Q4 | Sentiment Classification using LSTM | IMDB |

---

## Q1 — Basic Autoencoder on MNIST

Builds a fully connected autoencoder that compresses 28×28 digit images into a low-dimensional latent space and reconstructs them.

**Architecture:** `784 → 32 (latent) → 784`  
**Key concept:** Effect of latent dimension size (16, 32, 64) on reconstruction quality  
**Loss:** Binary Cross-Entropy | **Optimizer:** Adam

---

## Q2 — Denoising Autoencoder on MNIST

Extends the autoencoder to remove Gaussian noise from images, training the model to reconstruct clean outputs from noisy inputs.

**Architecture:** `784 → 128 → 64 → 32 (latent) → 64 → 128 → 784`  
**Key concept:** Noisy input → clean output; comparison with basic autoencoder  
**Real-world application:** Medical imaging (MRI/CT scan denoising)

---

## Q4 — Sentiment Classification using LSTM (IMDB)

Trains an LSTM-based model to classify 50,000 IMDB movie reviews as positive or negative. Evaluates using confusion matrix, classification report, and discusses the precision-recall tradeoff.

**Architecture:** `Embedding(128) → LSTM(64) → Dense(sigmoid)`  
**Key concept:** Precision-recall tradeoff in NLP classification tasks  
**Metrics:** Accuracy, Precision, Recall, F1-Score

---

## Requirements

```bash
pip install tensorflow scikit-learn matplotlib seaborn numpy
```

---

## How to Run

**Option 1 — Google Colab (recommended):**  
Open `Neural_Network_Deep_Learning_Assignment3.ipynb` directly in Colab — no setup needed.

**Option 2 — Local:**
```bash
git clone https://github.com/SATYAMUNDRU/Neural-Network-Deep-Learning-Assignments
cd Neural-Network-Deep-Learning-Assignments
jupyter notebook Neural_Network_Deep_Learning_Assignment3.ipynb
```

---

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Jupyter](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)

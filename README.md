# Data Science Diploma
## University of Clermont Auvergne (UCA) | IMAPP Program

### Overview
This repository contains projects and laboratory notebooks completed during my residency at the **École Universitaire de Physique et d'Ingénierie (UCA)**. This work was part of the **Erasmus Mundus Joint Master Degree in "Advanced Methods in Particle Physics" (IMAPP)** and the **DU Data Scientist** curriculum.

The modules cover the intersection of rigorous statistical physics, mathematical foundations, and modern computational learning techniques.

---

## 1. Statistics
This module focused on the limits of standard statistical theorems, likelihood methods, and data fitting in high-energy physics contexts.

### Key Laboratory Projects:
* **Central Limit Theorem (CLT) & The Cauchy Distribution:** * Studied the sum, product, and ratio of Normal random variables.
    * Demonstrated the failure of the CLT when dealing with the **Cauchy Distribution** (ratio of two Normals), where the mean is undefined and variance diverges.
    * Implemented **Binned Least-Squares fits** for Gaussian, Bessel-product, and Lorentzian (Cauchy) profiles.
* **Two-Dimensional Normal Distributions:**
    * Performed "blind" analysis to estimate unknown correlation parameters ($\rho$) using **Maximum Likelihood Estimation (MLE)**.
    * Calculated and visualized **confidence ellipses** and conducted coverage studies to validate frequentist 90% Confidence Level (CL) contours.
* **Digits Density & Benford’s Law:**
    * Investigated the **Normality hypothesis** (digit equiprobability) for irrational numbers like $\pi$, $e$, and $\sqrt{2}$.
    * Verified the **Newcomb-Benford Law** for Fibonacci sequences and products of independent random variables.
* **Physics Applications:** * Performed correlated averaging of 2D measurements ($S_{CP}$ and $C_{CP}$) from experiments like BaBar, Belle, and LHCb to observe CP symmetry violations.

---

## 2. Machine Learning
Development of fundamental learning algorithms from scratch and using high-level frameworks.

### Core Topics:
* **Linear & Logistic Models:** Implementation of **Linear Regression** and **(Binary) Classification** using the ReLU, Sigmoid or SoftMax activations and MSE or (Binary) Cross-Entropy loss.
* **Optimization:** Manual implementation of the **Gradient Descent** algorithm for cost function minimization.
* **Neural Architectures:** Building **Shallow Neural Networks** in **PyTorch**.
* **Anomaly Detection:** Design of an **Autoencoder** architecture applied to financial fraud detection.

---

## 3. Deep Learning
Focus on advanced computer vision architectures and representation learning.

### Core Topics:
* **Computer Vision:** Training **Convolutional Neural Networks (CNNs)** for image classification (MNIST).
* **Autoencoders:** Implementation of architectures for dimensionality reduction and feature extraction.
* **Generative & Latent Space Operations:** * Image **Denoising** techniques using bottleneck architectures.
    * Exploration of the **Latent Space** for data generation and manifold analysis.

---

## Technologies Used
* **Language:** Python
* **Scientific Stack:** NumPy, SciPy (Optimization, Special Functions & Stats), Matplotlib, Pandas
* **Deep Learning Frameworks:** PyTorch, Torchvision

---

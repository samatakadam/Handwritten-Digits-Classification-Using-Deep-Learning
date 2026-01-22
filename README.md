# 🧠 Handwritten Digit Recognition (MNIST)

This project is an **end-to-end machine learning solution** for recognizing handwritten digits (0–9) using the **MNIST dataset**.
It demonstrates how deep learning performs on image data and compares it with classical machine learning models.

---

## 📌 Project Overview

The goal of this project is to classify handwritten digit images correctly.
A **Convolutional Neural Network (CNN)** is trained using TensorFlow and Keras, evaluated on test data, and saved for future inference.

Along with deep learning, the project also includes **baseline models** such as Logistic Regression, Linear SVM, and Random Forest for comparison.

---

## ⚙️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* Scikit-learn

---

## 🏗️ Project Features

* CNN model with:

  * Data augmentation
  * Convolution layers
  * Batch normalization
  * Dropout for regularization
* Training, validation, and testing pipeline
* Automatic saving of:

  * Best model
  * Final model
  * Accuracy and loss plots
  * Confusion matrix
  * Classification report
  * Misclassified samples
* Command-line interface (CLI) support
* Classical ML baseline comparison

---

## 📂 Project Structure

```
Handwritten.py
Artifacts_digits/
 ├── acc_curve.png
 ├── loss_curve.png
 ├── confusion_matrix.png
 ├── missclassification.png
 ├── classification_report.txt
 ├── label_map.txt
 ├── summary.txt
 ├── digits_cnn.h5
 └── digits_cnn_final.h5
```

---

## 🚀 How to Run the Project

### 1️⃣ Train the CNN model

```bash
python Handwritten.py --train
```

This will:

* Train the CNN
* Evaluate it on test data
* Save models and all performance artifacts

---

### 2️⃣ Run inference on test images

```bash
python Handwritten.py --infer -samples 9
```

This generates a grid of predictions using the trained model.

---

### 3️⃣ Run baseline ML models

```bash
python Handwritten.py --baselines
```

This trains and evaluates:

* Logistic Regression
* Linear SVM
* Random Forest

---

## 📊 Model Outputs

* **digits_cnn.h5** → Best-performing model (based on validation accuracy)
* **digits_cnn_final.h5** → Final trained model
* Accuracy & loss curves
* Confusion matrix
* Classification report
* Visualization of misclassified digits

---

## 🎯 Key Learnings

* How CNNs work for image classification
* Importance of data augmentation and regularization
* Model evaluation using multiple metrics
* Performance comparison between deep learning and classical ML
* Building a complete ML workflow from training to inference

---

## 📌 Dataset

* **MNIST Handwritten Digits Dataset**
* 60,000 training images
* 10,000 test images
* Image size: 28 × 28 (grayscale)

---

## 👩‍💻 Author

**Samata Kadam**




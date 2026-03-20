# 🧠 Facial Keypoints Detection

## 📌 Overview

This project focuses on detecting facial keypoints (such as eyes, nose, and lips) from grayscale face images using a Convolutional Neural Network (CNN).

The model predicts **30 coordinates (x, y pairs for 15 facial landmarks)** from 96x96 pixel images.

---

## 🚀 Features

* 📸 Input: 96x96 grayscale face images
* 🎯 Output: 30 facial keypoints (15 x,y pairs)
* 🧠 Model: Custom Convolutional Neural Network (CNN)
* 📉 Loss Function: Mean Squared Error (MSE)
* 📊 Evaluation Metric: RMSE

---

## 📂 Dataset

* Source: Kaggle Facial Keypoints Detection
* Training data includes:

  * Image column (9216 pixel values)
  * 30 keypoint coordinates
* Test data includes:

  * Only images (model predicts keypoints)

---

## ⚙️ Workflow

1. Data preprocessing (handling NaN values, normalization)
2. Image conversion (reshape to 96x96)
3. Model building using CNN
4. Training with MSE loss
5. Evaluation using RMSE
6. Prediction on test dataset
7. Submission file generation

---

## 🛠️ Tech Stack

* Python 🐍
* NumPy & Pandas
* Matplotlib
* TensorFlow / Keras (or PyTorch)
* Google Colab

---

## 📈 Results

* Successfully trained on ~7,000 images
* Generated predictions for Kaggle submission
* Learned spatial relationships of facial features

---

## 📌 Future Improvements

* Use advanced architectures (ResNet, MobileNet)
* Data augmentation for better accuracy
* Hyperparameter tuning
* Real-time face keypoint detection

---

## 🙌 Author

* **Parth (Parth-Coder5)**
* Aspiring AI Engineer 🚀

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share your feedback!

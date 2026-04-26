# Sinhala Character Recognition using KNN

A Machine Learning project that recognizes handwritten Sinhala characters using image preprocessing and the K-Nearest Neighbors (KNN) classification algorithm. This project includes a graphical user interface (GUI) built with Tkinter, allowing users to draw Sinhala characters and receive real-time predictions.

---

# Project Overview

This project focuses on handwritten Sinhala character recognition using image-based classification. The model is trained on grayscale images of Sinhala vowels, processed into fixed-size feature vectors for prediction.

The system allows users to:

* Draw Sinhala characters on a canvas
* Preprocess the image automatically
* Predict the character using a trained KNN model
* Interact with a simple desktop GUI

This project demonstrates practical implementation of:

* Machine Learning classification
* Image preprocessing
* Computer vision techniques
* GUI-based deployment
* Model saving and loading

---

# Features

* Handwritten Sinhala character recognition
* Image preprocessing with OpenCV
* KNN-based classification model
* Interactive Tkinter drawing canvas
* Real-time prediction system
* Model persistence using Joblib
* Lightweight desktop application

---

# Technologies Used

| Technology   | Purpose                |
| ------------ | ---------------------- |
| Python       | Programming Language   |
| NumPy        | Numerical operations   |
| OpenCV       | Image preprocessing    |
| Scikit-learn | Machine Learning model |
| Tkinter      | GUI development        |
| Pillow       | Image handling         |
| Joblib       | Model saving/loading   |
| Matplotlib   | Data visualization     |

---

# Dataset Structure

The dataset contains Sinhala vowel character images organized into separate folders.

```text
Dataset/
│
├── a/
├── ae/
├── e/
└── u/
```

Each folder contains images belonging to one Sinhala character class.

---

# Machine Learning Workflow

## 1. Data Collection

Images are collected and grouped by Sinhala character category.

## 2. Image Preprocessing

Each image is:

* Converted to grayscale
* Resized to 8×8 pixels
* Flattened into a feature vector

## 3. Model Training

The dataset is split into training and testing data.

KNN is used to classify images based on nearest neighbors.

## 4. Model Evaluation

Performance is measured using:

* Accuracy score
* Classification report

## 5. Model Saving

The trained model is saved for later use inside the GUI application.

---

# Project Structure

```text
Sinhala-Character-Recognition-KNN/
│
├── dataset/
│   ├── a/
│   ├── ae/
│   ├── e/
│   └── u/
│
├── model/
│   └── sinhala-character-KNN.sav
│
├── create_data_file.ipynb
│
├── train_KNN.py
├── GUI.ipynb
├── requirements.txt
├── README.md

```

---

# Installation Guide

## 1. Clone the Repository

```bash
git clone https://https://github.com/Sanjula2003/Sinhala-Character-Recognition-KNN
```

## 2. Navigate to Project Folder

```bash
cd Sinhala-Character-Recognition-KNN
```

## 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

---

# How to Run

## Train the Model

```bash
python training_KNN.ipynb
```

## Launch GUI Application

```bash
python GUI.ipynb
```


# Example Prediction

| Drawn Character   | Predicted Output        |
| ----------------- | ----------------------- |
| Sinhala Character | Predicted Sinhala Label |

---

# Future Improvements

Possible enhancements include:

* Increase dataset size
* Improve image resolution
* Add more Sinhala characters
* Replace KNN with CNN model
* Build a web-based version using Streamlit
* Add prediction confidence score
* Enable image upload prediction

---

# Learning Outcomes

This project helped develop understanding in:

* Machine Learning workflows
* Image preprocessing techniques
* Classification algorithms
* GUI integration with ML models
* Model deployment concepts

---

# Author

Sanjula Bandara

Data Science Undergraduate

---

# License

This project is open-source and available under the MIT License.

---

# Contact

If you would like to connect or discuss improvements:

* LinkedIn: https://www.linkedin.com/in/danushasanjula/


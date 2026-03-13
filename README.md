# AI-Based Tuberculosis Detection in Chest X-ray Images

## Overview

This project uses **Deep Learning (Convolutional Neural Networks)** to detect Tuberculosis from chest X-ray images.
The model processes medical images and predicts whether the X-ray indicates **Tuberculosis or a Normal condition**.

---

## Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Deep Learning (CNN)

---

## Project Structure

ai-tuberculosis-detection
│
├── dataset
│   ├── sample X-ray images
│
├── model
│   └── trained model file (tb_model.h5)
│
├── train_model.py        # Script for training the CNN model
├── predict.py            # Script for predicting TB from an X-ray image
├── requirements.txt      # Required Python libraries
└── README.md             # Project documentation

---

## Features

* Chest X-ray image preprocessing
* Convolutional Neural Network (CNN) model
* Model training and prediction system
* Deep learning based medical image classification

---

## Installation

Install required libraries:

pip install -r requirements.txt

---

## Usage

Train the model:

python train_model.py

Predict using an X-ray image:

python predict.py

---

## Future Improvements

* Use larger medical datasets for better accuracy
* Improve CNN architecture
* Deploy model as a web application
* Add real-time prediction interface

---

## Disclaimer

This project is for **educational and research purposes only** and should not be used for real medical diagnosis.

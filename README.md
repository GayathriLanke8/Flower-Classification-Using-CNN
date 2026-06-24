# 🌸 Flower Classification Using CNN

## 📌 Project Overview

This project implements a Convolutional Neural Network (CNN) for multiclass flower image classification. The model is trained to identify five different flower categories from images using deep learning techniques. Data augmentation, dropout regularization, and early stopping were used to improve generalization and reduce overfitting.

## 🎯 Objective

Develop a deep learning model capable of accurately classifying flower images into one of the following categories:

* Daisy
* Dandelion
* Rose
* Sunflower
* Tulip

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* OpenCV
* Matplotlib
* Jupyter Notebook

## 📂 Dataset

The dataset consists of flower images organized into five separate folders, one for each flower category.

Dataset Structure:

flowers/

├── daisy/

├── dandelion/

├── rose/

├── sunflower/

└── tulip/

Images were automatically loaded using TensorFlow's `image_dataset_from_directory()` utility.

## 🔍 Data Preprocessing

* Image resizing to 224 × 224 pixels
* Pixel value normalization (0–255 → 0–1)
* Data augmentation:

  * Random Horizontal Flip
  * Random Rotation
  * Random Zoom
* Training and validation split

## 🧠 Model Architecture

The CNN architecture consists of:

* Input Layer (224 × 224 × 3)
* Rescaling Layer
* Data Augmentation Layer
* Conv2D (32 Filters) + MaxPooling
* Conv2D (64 Filters) + MaxPooling
* Conv2D (128 Filters) + MaxPooling
* Flatten Layer
* Dense Layer (128 Neurons)
* Dropout Layer (0.5)
* Output Layer (5 Classes, Softmax)

## ⚙️ Training Configuration

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Evaluation Metric: Accuracy
* Batch Size: 32
* Early Stopping Applied
* Data Augmentation Enabled

## 📈 Results

| Metric              | Value     |
| ------------------- | --------- |
| Validation Accuracy | 95%       |
| Model Type          | CNN       |
| Number of Classes   | 5         |
| Image Size          | 224 × 224 |

The model achieved strong classification performance on unseen validation data, demonstrating effective feature extraction and generalization capabilities.

## 🚀 Features

* Automated image loading from directories
* Image preprocessing pipeline
* CNN-based multiclass classification
* Data augmentation for improved robustness
* Early stopping to prevent overfitting
* Prediction on custom flower images
* Model saving and loading support

## 📊 Sample Prediction

Input: Flower Image

Output:

Predicted Flower: Rose

Confidence: 98.4%

## 💡 Key Learnings

* Building CNN architectures for image classification
* Image preprocessing and augmentation techniques
* Preventing overfitting using dropout and early stopping
* Model evaluation and performance analysis
* Deep learning workflow using TensorFlow and Keras

## 📁 Project Structure

flower-classification-cnn/

│

├── data/

├── notebooks/

├── models/

├── flower_classifier.keras

├── README.md

└── requirements.txt

## 🔮 Future Improvements

* Transfer Learning using EfficientNetB0 or ResNet50
* Hyperparameter Optimization
* Model Deployment using Streamlit or Flask
* Real-time Flower Classification Application

## 👨‍💻 Author

Gaya3

Deep Learning | Data Science | Machine Learning Enthusiast

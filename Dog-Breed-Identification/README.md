# Dog Breed Identification Using Deep Learning

## Overview

This project uses Deep Learning and Transfer Learning to identify dog breeds from images.

The model uses MobileNetV2 with TensorFlow and Keras to classify images into 120 different dog breeds.

## Dataset

The project uses the Kaggle Dog Breed Identification dataset.

- Training images: 10,222
- Testing images: 10,357
- Number of dog breeds: 120

Dataset: https://www.kaggle.com/competitions/dog-breed-identification

## Technologies Used

- Python
- TensorFlow
- Keras
- TensorFlow Hub
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Loading and exploring the dataset.
2. Preparing image file paths and labels.
3. Preprocessing images.
4. Splitting data into training and validation sets.
5. Using MobileNetV2 for transfer learning.
6. Training the deep learning model.
7. Generating predictions for test images.

## Model Evaluation

An initial experiment using a subset of 1,000 images achieved approximately 66% validation accuracy.

The model was subsequently trained using the full labelled training dataset. This full-dataset training did not use an independent validation set.

## What I Learned

- Working with image datasets.
- Image preprocessing using TensorFlow.
- Understanding transfer learning.
- Using MobileNetV2 for image classification.
- Training deep learning models.
- Generating predictions using a trained model.

## Author

Kavya Tanwar

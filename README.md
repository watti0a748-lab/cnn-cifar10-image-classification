
# CNN CIFAR-10 Image Classification

## Overview
This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify images from the CIFAR-10 dataset into 10 different categories.

## Dataset
The CIFAR-10 dataset contains 60,000 color images:
- 50,000 training images
- 10,000 testing images
- Image dimensions: 32 × 32 pixels
- 10 classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, and Truck.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

## Model Architecture
The CNN consists of:
- 3 Convolutional layers (Conv2D)
- 3 MaxPooling layers
- Flatten layer
- Dropout layers
- Dense layer
- Softmax output layer

## Features
- Data normalization
- Data augmentation using ImageDataGenerator
- CNN model training for 10 epochs
- Training and validation accuracy visualization
- Training and validation loss visualization
- Test dataset evaluation
- Confusion matrix
- Sample image predictions
- Model saving in H5 format

## How to Run
1. Open the notebook in Google Colab.
2. Run the cells sequentially.
3. The CIFAR-10 dataset is downloaded automatically.
4. Train the CNN for 10 epochs.
5. View the evaluation results and visualizations.

## Model Output
The trained model is saved as:

`cnn_model.h5`

## Author
Watti

## License
MIT License

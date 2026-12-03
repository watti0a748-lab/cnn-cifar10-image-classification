# CNN CIFAR-10 Image Classification

## Overview
This project uses Convolutional Neural Networks (CNNs) built with TensorFlow and Keras to classify images from the CIFAR-10 dataset into 10 categories. It includes a baseline model and an improved experiment focused on better training control and performance.

## Dataset
CIFAR-10 contains 60,000 colour images:
- 50,000 training images
- 10,000 test images
- Image dimensions: 32 × 32 pixels
- 10 classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, and Truck.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

## Project Notebooks
- **Original CNN:** `cnn_cifar10_image_classification.ipynb` — baseline implementation.
- **Improved CNN:** `cnn_cifar10_improved.ipynb` — training callbacks, evaluation and performance analysis.

## Model Architecture
The original CNN consists of:
- 3 convolutional layers
- 3 max-pooling layers
- Flatten layer
- Dropout layers
- Dense layer
- Softmax output layer

## Features
- CIFAR-10 dataset loading and normalization
- Data augmentation using ImageDataGenerator
- CNN model training
- Training and validation accuracy/loss visualizations
- Test dataset evaluation
- Confusion matrix and classification report
- Sample image predictions
- Model saving

## Improved Training Experiment
The improved notebook introduces:
- EarlyStopping to stop training when validation loss stops improving.
- Restore best weights to retain the best-performing training state.
- ReduceLROnPlateau to reduce the learning rate when validation loss stops improving.
- Training for up to 20 epochs, with callbacks controlling training.

### Performance Comparison

| Model | Test Accuracy |
|---|---:|
| Original CNN | 69% |
| Improved CNN | 74% |

The improved experiment achieved a 5-percentage-point increase in test accuracy compared with the baseline.

### Class-Level Observations
The improved model performed relatively well on automobiles, frogs and trucks. Cats and birds remained more challenging classes, indicating areas for further improvement.

## How to Run
1. Open either notebook in Google Colab.
2. Run the cells sequentially.
3. The CIFAR-10 dataset is downloaded automatically.
4. Review the training history, test evaluation and visualizations.

## Saved Model
The improved model is saved in Keras format as:

`cnn_cifar10_improved.keras`

The model file is generated when the save-model cell is run; it is not automatically included in this repository.

## Future Improvements
- Experiment with deeper CNN architectures and residual connections.
- Tune data augmentation and hyperparameters.
- Improve classification performance on visually similar classes.
- Compare additional evaluation metrics and model architectures.

## Author
Watti

## License
MIT License

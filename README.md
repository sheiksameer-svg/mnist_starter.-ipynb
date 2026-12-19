# mnist_starter.-ipynb
MNIST Handwritten Digit Classification

Project Overview

This project uses Machine Learning and Deep Learning to recognize handwritten digits (0–9) using the MNIST dataset.

Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib

Dataset

- Training images: 60,000
- Testing images: 10,000
- Image size: 28 × 28 pixels
- Classes: 0 to 9

Models Implemented

1. Dense Neural Network

- Flatten layer
- Dense layer (128 neurons, ReLU)
- Output layer (10 neurons, Softmax)
- Training: 5 epochs

Test Accuracy: 97.91%

2. Convolutional Neural Network (CNN)

- Two Conv2D layers
- MaxPooling layers
- Model evaluation on test data

Test Accuracy: 98.70%

Accuracy Improvement

Approximately 1.06% improvement using CNN.

Project Features

- Image normalization (0–1)
- Display 10 sample images
- Train Dense Neural Network
- Train CNN model
- Plot training and validation accuracy and loss
- Display five incorrectly predicted images

How to Run

1. Open the notebook in Google Colab.
2. Run all cells in sequence.
3. View model accuracy, graphs and predictions.

Conclusion

The CNN model achieved better test accuracy than the Dense Neural Network for handwritten digit classification.

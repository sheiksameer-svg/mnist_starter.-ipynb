MNIST Handwritten Digit Classification

Project Overview

This project uses Machine Learning and Deep Learning techniques to recognize handwritten digits (0–9) using the MNIST dataset.

The project implements both a Dense Neural Network and a Convolutional Neural Network (CNN) and compares their performance.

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
- Optimizer: Adam
- Loss function: Sparse Categorical Crossentropy
- Training: 5 epochs

Test Accuracy: 97.91%

2. Convolutional Neural Network (CNN)

- Two Conv2D layers
- MaxPooling layers
- Flatten layer
- Dense layer (64 neurons)
- Output layer (10 neurons, Softmax)
- Training: 5 epochs

Test Accuracy: 98.97%

Accuracy Improvement

The CNN model achieved approximately 1.06 percentage points higher test accuracy than the Dense Neural Network.

Project Features

- Image normalization (0–1)
- Display 10 sample handwritten digit images
- Train a Dense Neural Network
- Train a CNN model
- Plot training and validation accuracy and loss
- Compare the performance of both models
- Display five incorrectly predicted images

Project Files

1. "mnist_starter.ipynb"

Contains the complete Python source code, including:

- Data loading and preprocessing
- Dense Neural Network implementation
- CNN implementation
- Model training and evaluation
- Accuracy comparison
- Prediction analysis

2. "mnist_starter.pdf"

Contains the project code and execution results for reference, including:

- Sample handwritten digit images
- Training and validation graphs
- Model accuracy results
- Prediction outputs

3. "README.md"

Provides the project overview, technologies used, dataset details, model performance, project files, and instructions to run the notebook.

How to Run

1. Open "mnist_starter.ipynb" using Google Colab.
2. Run all cells in sequence.
3. View the model accuracy, training graphs, and prediction results.

Conclusion

This project demonstrates how Deep Learning models can recognize handwritten digits usin the MNIST dataset. The CNN model achieved better test accuracy (98.97%) compared to the Dense Neural Network (97.91%).

Both models were successfully trained and evaluated.

# Fully Connected Neural Network

## Overview

An independently implemented Fully Connected Neural Network for image classification, developed using NumPy and SciPy without deep learning frameworks.

The project focuses on classifying 28×28 grayscale images of clothing items into 10 categories, using a neural network implemented from scratch.

## Methodology

- Normalization of training images to the [0,1] range.
- Implementation of a three-layer neural network (784–40–10) with Sigmoid hidden activation and Softmax output.
- Manual implementation of forward propagation, backpropagation, and gradient updates.
- Training with mini-batch gradient descent using a learning rate of 0.04, batch size of 28, and 100 epochs.

## Usage

Before running, extract `train_x` from the ZIP archive into the project directory.

Run `main.py` to train the neural network using the training examples in `train_x` and their corresponding labels in `train_y`. The model predicts labels for the test examples in `test_x` and saves the predictions to `test_y`.

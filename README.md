# Fully Connected Neural Network

## Overview

An independently implemented Fully Connected Neural Network for image classification, developed using NumPy and SciPy without deep learning frameworks.

The project focuses on classifying 28×28 grayscale images of clothing items into 10 categories, using a neural network implemented from scratch.

## Methodology

- Data preprocessing and pixel normalization to the [0,1] range.
- Implementation of a three-layer fully connected neural network with 784 input neurons, 40 hidden neurons, and 10 output neurons.
- Implementation of forward propagation using Sigmoid and Softmax activation functions.
- Manual implementation of backpropagation and gradient calculations.
- Weight and bias initialization using random values drawn from a normal distribution.
- Model training using mini-batch gradient descent with a learning rate of 0.04 and a batch size of 28.
- Training over 100 epochs and generation of predictions for the test set.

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

Place `train_x`, `train_y`, and `test_x` in the project directory, then run `python main.py` to train the network and generate `test_y`.

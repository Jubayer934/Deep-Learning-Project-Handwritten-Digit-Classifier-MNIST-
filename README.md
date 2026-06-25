# Handwritten Digit Classifier (MNIST)

A deep learning project that trains a neural network to recognize handwritten digits (0–9) using the MNIST dataset.

## Overview

This project builds and trains a fully connected neural network with TensorFlow/Keras to classify 28×28 grayscale images of handwritten digits. The model achieves strong accuracy on the MNIST benchmark.

## Dataset

- **MNIST** — 70,000 grayscale images (60,000 training / 10,000 test)
- Each image is 28×28 pixels, labeled with a digit from 0 to 9

## Model Architecture

| Layer | Units | Activation |
|-------|-------|------------|
| Input | 784 (flattened) | — |
| Dense + BatchNorm + Dropout (0.4) | 512 | ReLU |
| Dense + BatchNorm + Dropout (0.3) | 256 | ReLU |
| Dense + BatchNorm + Dropout (0.2) | 128 | ReLU |
| Output | 10 | Softmax |

## Training

- **Optimizer:** Adam
- **Loss:** Categorical Crossentropy
- **Epochs:** 20
- **Batch size:** 64
- **Validation split:** 20%

## Project Structure

```
notebook.ipynb          # Main Jupyter notebook
├── Install & Import    # Library setup
├── 1. Dataset Loading  # Load and explore MNIST
├── 2. Preprocessing    # Normalize and flatten images
├── 3. Model Architecture  # Define the neural network
├── 4. Training         # Compile and train the model
├── 5. Visualization    # Plot accuracy and loss curves
└── 6. Evaluation       # Test set accuracy
```

## Requirements

```
numpy
matplotlib
tensorflow
```

## Usage

Open and run the Jupyter notebook top to bottom. All data is downloaded automatically via `keras.datasets.mnist`.
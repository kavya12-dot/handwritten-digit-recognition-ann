# Handwritten Digit Recognition using Artificial Neural Network (ANN)

## Project Overview
This project uses an Artificial Neural Network (ANN) built with PyTorch to recognize handwritten digits (0–9) from the MNIST dataset.

## Dataset
- Dataset: MNIST
- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Number of classes: 10

## Model Architecture
- Input layer: 784 neurons
- Hidden layer: 128 neurons
- Activation function: ReLU
- Output layer: 10 neurons

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Training Configuration
- Optimizer: Adam
- Learning rate: 0.001
- Loss function: CrossEntropyLoss
- Epochs: 5
- Batch size: 64

## Results
- Test Accuracy: **97.57%**
- Confusion matrix used for evaluation.
- Model saved and loaded successfully using PyTorch.

## Project Files
- `Handwritten_Digit_Recognition_ANN.ipynb` – Complete implementation and analysis.
- `README.md` – Project documentation.

## How to Run
1. Download the notebook.
2. Open it using Google Colab.
3. Run the cells sequentially.
4. The MNIST dataset will download automatically.

## Future Improvements
- Build a CNN model and compare its performance with the ANN.
- Create a simple web interface for digit prediction.
- Test the model on custom handwritten images.

## Author
Machine Learning Project

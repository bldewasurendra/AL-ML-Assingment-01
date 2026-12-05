# Assessment 1 – CIFAR-10 Image Classification

## Overview
This coursework investigates the performance of neural network models and different training techniques for image classification using the CIFAR-10 dataset and PyTorch.

Four experiments were conducted to compare different architectures and training methods.

## Exercises

### Exercise 01 – Multi-Layer Perceptron (MLP)
- Implemented an MLP with three trainable layers.
- Trained and evaluated the model using CIFAR-10.
- Recorded training and testing performance.

### Exercise 02 – Convolutional Neural Network (CNN)
- Implemented a CNN with convolutional and fully connected layers.
- Compared its performance with the MLP model.
- Evaluated classification accuracy and loss.

### Exercise 03 – Regularisation and Generalisation
- Implemented a baseline CNN.
- Applied Dropout regularisation.
- Applied data augmentation.
- Compared the performance of all three models.

### Exercise 04 – Network Width and Depth
- Evaluated three network width variations.
- Evaluated three network depth variations.
- Compared validation accuracy, training loss and trainable parameters.

## Dataset
The experiments use the CIFAR-10 dataset, which contains 60,000 colour images across 10 classes.

- Training dataset: 45,000 images
- Validation dataset: 5,000 images
- Testing dataset: 10,000 images

The original test dataset was kept separate from training and validation.

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
Assessment 1/
│
├── Exercise 01 - MLP/
│   ├── Exercise_01_MLP.ipynb
│   └── Results/
│
├── Exercise 02 - CNN/
│   ├── Exercise_02_CNN.ipynb
│   └── Results/
│
├── Exercise 03 - Regularisation/
│   ├── Exercise_03_Regularisation.ipynb
│   └── Results/
│
├── Exercise 04 - Width and Depth/
│   ├── Exercise_04_Width_Depth.ipynb
│   └── Results/
│
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install torch torchvision numpy pandas matplotlib scikit-learn jupyter
```

## How to Run

1. Download or clone this repository.
2. Open the project folder in VS Code or Jupyter Notebook.
3. Install the required Python libraries.
4. Open each exercise notebook.
5. Run the notebook cells in order.

The CIFAR-10 dataset will be downloaded automatically when required.

## Results
Each exercise contains saved experimental results, including model files, CSV tables and visualisations where applicable.

## Conclusion
This coursework provides practical experience in implementing, training and evaluating neural network models. It demonstrates how architecture, regularisation, network width and depth can influence image classification performance.
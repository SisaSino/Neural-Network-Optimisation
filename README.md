# CSC2042S Assignmnent 4: Fashion-MNIST Neural Network Optimisation

## Author
Sisa Sinovuyo Shibane
SHBSIS002
17 October 2025

## Overview
This project implements and optimises a Multi-Layer Perceptron for image classification on the Fashion-MNIST dataset. The assignment explores hyperparameter tuning to maximize model performance.

## Files Included
- `SHBSIS002_AI4.ipynb` - Notebook with all code and experiments
- `SHBSIS002.pdf` - report analyzing results and findings
- `README.md` - This file

## Requirements
- Python 3.8+
- PyTorch
- torchvision
- matplotlib
- pandas
- seaborn
- scikit-learn
- numpy

## Usage

1. Open the Jupyter notebook
2. Run all Python cells in order:
   - Task 1: Data Processing
   - Task 2: Baseline Model Training
   - Task 3: Hyperparameter Optimization
   - Task 4: Analysis and Visualizations

3. The notebook will automatically:
   - Download Fashion-MNIST dataset if it is not present
   - Train 28 model configurations; 1 baseline + 27 optimized configs
   - Generate visualizations and save them as PNG files

## Output Files
The notebook generates the following visualizations:
- `hyperparameter_heatmap.png` or `hyperparameter_barchart.png`
- `loss_curves.png`
- `confusion_matrix.png`

## Dataset
Fashion-MNIST is automatically downloaded via PyTorch:
- Training: 60,000 images
- Validation: 10,000 images
- Image size: 28×28 grayscale
- Classes: 10 (T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot)

## Results Summary
- Baseline Accuracy: 87.58%
- Best Model Accuracy: 87.86%
- Optimal Hyperparameters: LR=0.001, 128 neurons, Dropout=0.0

## Note on reproducibility
Due to the random initialization of weight and the stochastic nature of my training process, the exact confusion matrix and final accuract my mary (slightly) each time the notebook is re-run. However the overall patterns regrading hyperparameter performance remain consistent.

## Use of AI
A few AI tools were used to understand how the libraries used work and PyTorch syntax instead of visiting formal documentation, and it was used heavily to debug and interpreting error messages. All experimental decisions and tasks are my own work. The AI was not used to generate any part of the final solution or write any sections of the report.


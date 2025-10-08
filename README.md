# Fresh & Rotten Fruit Classification
This repository contains the code for a deep learning project. The goal is to classify fruit images into nine different categories and determine their freshness (fresh or rotten) using a multi-task PyTorch model.

## Files
- `rotten_fruit_classification.ipynb`: This is the main notebook where I've documented the entire process, from loading the data to training the model and checking the results.

- `rotten_fruit_classification.py`: A clean Python script version of the notebook, useful if you just want to run the training.

- `prediction_example.ipynb`: A simple notebook showing you how to load up the trained model and test it on your own images.

- `model.pth`: These are the final, trained weights for the model.

- `requirements.txt`: A list of all the Python packages you'll need to run the code.

## Usage
Each notebook contains code and explanations for different aspects of the project. Users can explore these notebooks to understand the data processing, model building, and evaluation steps involved.

## Potential Application
A practical application for this model is to integrate it into a smart refrigerator system. By combining the model with a camera and a microcontroller like an Arduino, the system could periodically scan its contents and remind users about fruits that have started to spoil.

## Dependencies
The code in the notebooks requires the following dependencies:

- Python 3.8+

- Libraries such as PyTorch, torchvision, NumPy, pandas, scikit-learn, matplotlib, and seaborn.

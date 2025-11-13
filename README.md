# Otomoto Marketing Segmentation – Milestone 6 Assignment

This project contains a complete customer segmentation pipeline developed for Otomoto, using an Artificial Neural Network (ANN) trained with the Adagrad optimiser. The model segments users into four classes: At-Risk, Loyal, Engaged, and New.

## Project Structure

Milestone_6_assignment/
│
├── Otomoto_Final.ipynb              # Jupyter notebook with full segmentation pipeline
├── otomoto_adagrad_model.keras      # Saved ANN model trained using Adagrad
├── teleconnect.csv                  # Customer dataset used for training and evaluation
└── README.md                        # Project documentation

## How to Use

1. Open `Otomoto_Final.ipynb` to review the full machine learning workflow:
   - Data loading and preprocessing
   - Customer segmentation logic
   - ANN model construction, training, and evaluation
   - Model saving and verification

2. Use `teleconnect.csv` as the input dataset.

3. Load `otomoto_adagrad_model.keras` for predictions or continued training.

## Model Summary

- Architecture:
  - Input Layer → Dense(64, ReLU)
  - Hidden Layer → Dense(32, ReLU)
  - Output Layer → Dense(4, Softmax)

- Optimiser: Adagrad
- Loss Function: Categorical Crossentropy
- Performance:
  - Test Accuracy: 0.9950
  - Macro-Average Recall: 0.96

## Objective

The objective of this assignment was to transition from churn prediction to a more effective multi-class customer segmentation model, enabling targeted marketing strategies through improved classification accuracy and segment-specific insights.

# PreprocessingTechniques

MATLAB-based pipeline for applying and evaluating data preprocessing techniques in linear regression models.

## Overview

PreprocessingTechniques is a machine learning project designed to explore the impact of data preprocessing on regression model performance.

The project implements a collection of data cleaning, feature transformation, feature selection and dimensionality reduction techniques, combined with a custom linear regression model.

The experimental framework explores different preprocessing strategies and model configurations through cross-validation, grid search and statistical evaluation.

## Key Features

- Missing value detection and handling.
- Outlier detection and management.
- Categorical feature conversion and one-hot encoding.
- Min-Max normalization and Z-Score standardization.
- Manual and automatic feature selection.
- Correlation-based feature selection.
- Principal Component Analysis (PCA).
- Dataset segmentation and partitioning.
- Custom linear regression implementation.
- Full-batch gradient descent and L2 regularization.
- Cross-validation and hyperparameter tuning.
- Model evaluation and training cost visualization.

## Architecture

The project is organized into three main components:

### Data Preprocessing

The `src` directory contains modular functions for dataset preparation, feature transformation, feature selection and dimensionality reduction.

### Regression Model

The `model` directory contains a custom linear regression class implemented in MATLAB, including model training, prediction, regularization and performance evaluation.

### Experimental Workflow

The `PreprocessingTechniques.mlx` MATLAB Live Script provides the main environment for organizing and conducting preprocessing and regression experiments.

### Processing Workflow

```text
Raw Dataset
     |
     v
Data Exploration and Cleaning
     |
     v
Feature Encoding and Transformation
     |
     v
Feature Selection / Dimensionality Reduction
     |
     v
Dataset Partitioning
     |
     v
Model Training and Hyperparameter Tuning
     |
     v
Model Evaluation
```

## Preprocessing Techniques

| Technique | Purpose |
| --- | --- |
| Missing Value Handling | Address incomplete observations |
| Outlier Handling | Identify and manage anomalous values |
| Categorical Conversion | Transform categorical variables into numerical representations |
| One-Hot Encoding | Encode categorical features without imposing an ordinal relationship |
| Min-Max Normalization | Rescale numerical features |
| Z-Score Standardization | Standardize feature distributions |
| Feature Selection | Identify relevant input variables |
| Correlation Analysis | Explore relationships and redundancy between features |
| Principal Component Analysis | Reduce feature dimensionality |
| Dataset Partitioning | Prepare datasets for training, validation and testing |

## Linear Regression Model

The regression model is implemented as a custom MATLAB class rather than relying exclusively on predefined regression functions.

The implementation includes:

- Weight initialization and iterative optimization.
- Full-batch gradient descent.
- Configurable learning rate and number of training epochs.
- L2 regularization.
- Model prediction.
- Training and validation cost tracking.

## Hyperparameter Optimization

The project includes dedicated grid search routines for exploring different model and preprocessing configurations.

The configurable parameters include:

- Learning rate.
- Number of training epochs.
- Regularization factor.
- Feature correlation threshold.
- Number of principal components.

Cross-validation routines are included to support experimental model evaluation.

## Evaluation Metrics

| Metric | Purpose |
| --- | --- |
| R² Score | Measure the proportion of target variance explained by the model |
| Root Mean Squared Error (RMSE) | Quantify prediction error in the original target units |
| Training Cost | Monitor the evolution of the training objective |
| Validation Cost | Monitor model performance during training |

Training and validation cost curves can be visualized to analyze convergence and learning behaviour.

## Dataset

The project includes a house price dataset stored in:

```text
data/HousePrices.csv
```

The dataset provides a practical regression problem for investigating the effects of preprocessing and feature transformation on numerical prediction.

## Technologies

| Technology | Purpose |
| --- | --- |
| MATLAB | Numerical computing and algorithm implementation |
| MATLAB Live Editor | Experimental workflow and result visualization |
| Linear Algebra | Matrix operations and dimensionality reduction |
| Statistical Methods | Feature analysis and model evaluation |
| Numerical Optimization | Gradient descent and hyperparameter exploration |

## Project Structure

```text
PreprocessingTechniques/
├── data/
│   └── HousePrices.csv
├── model/
│   └── LinearRegression.m
├── src/
│   ├── AutoSelectFeatures.m
│   ├── CV.m
│   ├── ConvertCategoricalFeatures.m
│   ├── CorrelationGridSearch.m
│   ├── FeatureDistribution.m
│   ├── GridSearch.m
│   ├── HandleMissingValues.m
│   ├── HandleOutliers.m
│   ├── MinMaxNormalization.m
│   ├── OneHotEncoding.m
│   ├── PCAGridSearch.m
│   ├── SegmentDataset.m
│   ├── SelectFeatures.m
│   ├── SplitDataset.m
│   └── ZScoreStandardization.m
├── LICENSE
├── PreprocessingTechniques.mlx
└── README.md
```

## Installation

### Prerequisites

- MATLAB
- MATLAB Live Editor
- Git (optional)

Additional MATLAB toolboxes may be required depending on the selected preprocessing functions.

### Clone the Repository

```bash
git clone https://github.com/michelesvn/PreprocessingTechniques.git
```

Alternatively, download the repository directly from GitHub.

## Usage

1. Open MATLAB and navigate to the project root directory.
2. Add the source and model directories to the MATLAB path:

```matlab
addpath('src');
addpath('model');
```

3. Open `PreprocessingTechniques.mlx` in the MATLAB Live Editor.
4. Review the experimental configuration.
5. Execute the Live Script sections to explore the preprocessing techniques and regression model.

The individual functions can also be inspected and used independently for experimentation.

## Academic Context

PreprocessingTechniques was developed as an academic machine learning project within the Master's degree programme in Computer Engineering at Politecnico di Bari.

The project focuses on the relationship between data quality, feature representation, numerical optimization and regression model performance.

It is intended for educational and experimental purposes.

## License

This project is licensed under the Apache License 2.0.

See the [LICENSE](LICENSE) file for details.

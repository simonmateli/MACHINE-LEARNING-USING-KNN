# iPhone Purchase Prediction using K-Nearest Neighbors (KNN)

## Project Overview
This project builds a machine learning model to predict whether a customer will purchase an iPhone based on customer attributes.

The workflow includes:
- Data loading
- Exploratory Data Analysis (EDA)
- Data cleaning
- Feature engineering and scaling
- Data visualization
- K-Nearest Neighbors (KNN) modelling
- Model evaluation using accuracy and confusion matrix

## Dataset
The dataset contains customer information including:
- Gender
- Age
- Salary
- Purchase Iphone (Target Variable)

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure
```
Notebook
├── Import Libraries
├── Import Dataset
├── Exploratory Data Analysis
├── Data Cleaning
├── Data Transformation & Feature Engineering
├── Data Visualization
├── KNN Model Training
├── Model Evaluation
└── Confusion Matrix Visualization
```

## Data Preparation
### Cleaning
- Checked missing values
- Checked NA values
- Removed duplicate records

### Feature Engineering
- Encoded Gender into numerical format
- Applied StandardScaler for feature normalization

## Exploratory Analysis
Visualizations include:
- Age distribution
- Salary distribution
- Purchase distribution
- Correlation heatmap
- Scatter matrix
- 3D scatter plot

## Machine Learning Model
Algorithm used:
**K-Nearest Neighbors (KNN)**

Features tested:
- Gender
- Age
- Salary
- Feature combinations

Experiments included:
- K = 1
- K = 3
- K = 5

Additional evaluation was performed using Age as a standalone predictor.

## Evaluation
Model performance was assessed using:
- Accuracy score
- Confusion Matrix
- Heatmap visualization

## Example Libraries Import
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.neighbors import KNeighborsClassifier
```

## How to Run
1. Clone/download the project
2. Install dependencies:
   pip install pandas numpy matplotlib seaborn scikit-learn
3. Open the notebook
4. Run cells sequentially

## Key Learning Outcomes
- Data preprocessing
- Feature scaling
- Visualization techniques
- KNN classification
- Model evaluation and interpretation

## Author
Prepared as a machine learning and data analytics project.

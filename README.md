# breast_canser_classification
Project Overview

The dataset contains medical diagnostic data used to classify breast tumors into two categories:

Malignant
Benign

It is commonly used for practicing machine learning, data analysis, and model evaluation.

Dataset Information
Total Samples: 569
Features: 30 numeric features
Target Classes: 2
Features Include
Mean radius
Mean texture
Mean perimeter
Mean area
Mean smoothness
Worst radius
Worst texture

and more.

Target Labels
0 = Malignant
1 = Benign
Example Usage
from sklearn.datasets import load_breast_cancer

data = load_breast_cancer()

X = data.data
y = data.target

print(data.feature_names)
print(data.target_names)
Applications
Classification Algorithms
Logistic Regression
Decision Trees
Random Forest
Support Vector Machine
Model Evaluation
Requirements

Install dependencies:

pip install scikit-learn pandas numpy matplotlib seaborn
License

This dataset is publicly available through Scikit-learn.

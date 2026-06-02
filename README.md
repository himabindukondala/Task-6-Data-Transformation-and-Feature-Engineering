# Task-6-Data-Transformation-and-Feature-Engineering
# Objective
Perform feature engineering on the Housing Dataset to improve data quality and prepare it for machine learning models.

# Tools Used
- Python
- Pandas
- Scikit-learn

# Dataset
Housing Dataset containing features such as area, bedrooms, bathrooms, parking, furnishing status, and price.

# Steps Performed

# Data Loading
- Loaded the Housing Dataset using Pandas.
- Checked data types and dataset structure.

# One-Hot Encoding
- Converted categorical features into numerical format using one-hot encoding.
- Created binary columns for categorical variables.

# Feature Scaling
- Applied StandardScaler to numerical features.
- Standardized feature values for better model performance.

# Interaction Terms
- Created new features by combining existing features:
  - Area × Bedrooms
  - Area × Bathrooms
  - Bathrooms × Bedrooms

# Dataset Export
- Saved the transformed dataset as `engineered_Housing_Dataset.csv`.

# Output
- Engineered Housing Dataset (`engineered_Housing_Dataset.csv`)
- Python Code for Feature Engineering

## Outcome
The dataset was successfully enhanced through encoding, scaling, and interaction feature creation, making it suitable for machine learning and predictive modeling tasks.

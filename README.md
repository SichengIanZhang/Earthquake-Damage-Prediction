# STA521 Final Project – Earthquake Damage Prediction

## Overview
This project focuses on predicting building damage severity following the 2015 Nepal earthquake, one of the most destructive natural disasters in recent history. The dataset contains building and geographic features collected after the disaster.

The objective is to predict **damage_grade**, an ordinal variable representing the level of structural damage:
- 1 = low damage  
- 2 = moderate damage  
- 3 = severe damage  

This type of prediction can help prioritize inspections and allocate reconstruction resources more efficiently.

## Data & Preprocessing
- No missing values detected
- Significant class imbalance (~9.6% in class 1)
- Applied **SMOTE** to balance class distribution
- Standardized numerical features

## Models
We evaluated multiple machine learning models:

- Multinomial Logistic Regression (GLM)
- Random Forest (randomForest & ranger)
- CatBoost
- XGBoost

### Key techniques:
- Feature selection for interpretable models
- Variable importance analysis (Random Forest)
- Hyperparameter tuning (XGBoost)
- Handling categorical variables (CatBoost)

## Results
Performance evaluated on a held-out test set:

| Model | Accuracy | Balanced Accuracy |
|------|--------|------------------|
| GLM | 0.564 | 0.626 |
| Random Forest | 0.805 | 0.837 |
| CatBoost | 0.817 | 0.849 |
| XGBoost | **0.827** | **0.857** |

👉 **Best model: XGBoost**

## Key Insights
- Tree-based models significantly outperform linear models
- Boosting methods capture complex feature interactions effectively
- A small subset of features contributes most of the predictive power
- Hyperparameter tuning plays a critical role in performance

## Discussion
The XGBoost model achieved strong performance:
- Accuracy ≈ 82.8%
- Balanced Accuracy ≈ 85.8%
- Macro AUC ≈ 0.937

The model shows strong class separation with minor confusion between adjacent damage levels, which is expected given the ordinal nature of the problem. Overall, the model demonstrates strong potential for real-world deployment.

## Collaboration
This project was completed as part of a group for STA521 at Duke University with Tianle Chen and Zixuan Lin.

## My Contribution
- Contributed to model development and comparison across multiple machine learning approaches  
- Worked on data preprocessing and feature engineering  
- Participated in model evaluation using metrics such as accuracy, balanced accuracy, and additional performance measures 

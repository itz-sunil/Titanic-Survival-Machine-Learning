
# Titanic Survival Prediction – Machine Learning Report

## 1. Project Overview

This project uses a Decision Tree Classifier to predict whether a
Titanic passenger survived based on passenger class, sex, age and fare.

## 2. Dataset

- Dataset: Seaborn Titanic dataset
- Cleaned passenger records: 714
- Training samples: 571
- Testing samples: 143
- Features: pclass, sex, age, fare
- Target: survived

## 3. Model Development

- Algorithm: Decision Tree Classifier
- Maximum depth: 4
- Random state: 42
- Train/test split: 80% / 20%
- Stratified sampling: Yes

## 4. Model Evaluation

- Baseline accuracy: 59.44%
- Decision Tree accuracy: 79.72%
- Best testing accuracy across depths 1–12: 81.12%
- Best tree depth: 3

### Confusion Matrix

| Metric | Value |
|---|---:|
| True Negatives | 72 |
| False Positives | 13 |
| False Negatives | 16 |
| True Positives | 42 |

### Interpretation

- True Negatives: Correctly predicted passengers who did not survive.
- False Positives: Predicted survival when the passenger did not survive.
- False Negatives: Predicted non-survival when the passenger survived.
- True Positives: Correctly predicted passengers who survived.

## 5. Feature Importance

The most important feature identified by the model was
**sex**, with an importance score of
0.545.

- sex: 0.545
- pclass: 0.235
- age: 0.138
- fare: 0.082

## 6. Overfitting Analysis

Training and testing accuracy were compared for tree depths 1 to 12.
Increasing tree depth can improve training performance while reducing
performance on unseen data. This indicates possible overfitting.

The best testing accuracy in this experiment occurred at depth
3. The depth-4 model was also evaluated separately.

## 7. Limitations

- Missing values were removed, reducing the available dataset.
- Only four passenger features were used.
- The dataset is relatively small and historical.
- Accuracy alone does not capture every aspect of classification performance.
- Results may not generalize to other populations or situations.

## 8. Conclusion

This project demonstrates a complete supervised Machine Learning
workflow using Scikit-Learn, including data preparation, train/test
splitting, baseline comparison, Decision Tree training, evaluation,
confusion matrix analysis, and overfitting investigation.

**Tools:** Python, Pandas, NumPy, Seaborn, Matplotlib, Scikit-Learn.

**Internship:** InternCircle – Data Science & AI Internship  
**Project:** Project 04 – First Machine Learning Classifier

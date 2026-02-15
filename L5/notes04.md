# Practice Questions for Machine Learning Models

## Instructions

These practice questions are designed to test your understanding of the material covered in Machine Learning Models lecture notes. Work through each question carefully and show your reasoning.

---

## Part 1: True/False Questions

**Question 1:** A model is a mathematical tool that provides a perfect representation of real-world phenomena.

**Question 2:** In supervised machine learning, a model is a mathematical mapping that transforms a vector of features to its corresponding label.

**Question 3:** Parametric models can change the number of parameters they need based on the amount of training data provided.

**Question 4:** Linear regression and logistic regression are both examples of parametric models that use a weighted sum of features.

**Question 5:** In linear classification with two features, the equation **x**ᵀ**w** + w₀ = 0 represents a hyperplane that divides the feature space into two half-spaces.

---

## Part 2: Explanatory Questions

**Question 6:** Explain the difference between parametric and non-parametric machine learning models. Give at least one example of each type and describe how they differ in their approach to representing the relationship between features and labels.

**Question 7:** Describe the geometric interpretation of linear regression models. How does the interpretation change when moving from one feature (simple linear regression) to two features (multiple linear regression)?

**Question 8:** Compare and contrast linear regression and linear classification models in terms of how they use the weighted sum **x**ᵀ**w** + w₀. What additional step do classification models require?

**Question 9:** Explain what is meant by "training a linear model." What are the parameters being learned, and what criterion is typically used to determine the best parameters?

**Question 10:** What are the advantages and disadvantages of linear models? In what scenarios would a linear model be appropriate, and when might it fail to adequately represent the data?

---

## Part 3: Coding Question

**Question 11: Implement Simple Linear Regression**

Implement a simple linear regression model from scratch that finds the optimal weights (w₁ and w₀) for a single feature using the method of minimizing the sum of squared errors.

**Steps:**
1. Create a function that calculates the predicted values given the feature vector, slope, and intercept
2. Implement a function that computes the sum of squared errors between predicted and actual labels
3. Find the optimal slope (w₁) and intercept (w₀) using the closed-form solution for simple linear regression
4. Test your implementation on sample data and visualize the fitted line

**Function Signatures:**
```python
def predict(X, w1, w0):
    """
    Calculate predicted values using linear model
    
    Args:
        X: numpy array of shape (n,) containing feature values
        w1: slope parameter
        w0: intercept parameter
    
    Returns:
        numpy array of shape (n,) containing predicted values
    """
    pass

def compute_sse(y_true, y_pred):
    """
    Compute sum of squared errors
    
    Args:
        y_true: numpy array of true labels
        y_pred: numpy array of predicted labels
    
    Returns:
        float representing the sum of squared errors
    """
    pass

def fit_simple_linear_regression(X, y):
    """
    Find optimal parameters for simple linear regression
    
    The closed-form solution for simple linear regression is:
    w1 = sum((x_i - mean(x)) * (y_i - mean(y))) / sum((x_i - mean(x))^2)
    w0 = mean(y) - w1 * mean(x)
    
    Args:
        X: numpy array of shape (n,) containing feature values
        y: numpy array of shape (n,) containing labels
    
    Returns:
        tuple (w1, w0) containing the optimal slope and intercept
    """
    pass
```

**Example:**
```python
import numpy as np

# Sample data: car weight (in 1000 lbs) vs fuel consumption (MPG)
X = np.array([2.5, 3.0, 3.5, 4.0, 4.5])
y = np.array([30, 28, 25, 23, 20])

# Fit the model
w1, w0 = fit_simple_linear_regression(X, y)

# Make predictions
y_pred = predict(X, w1, w0)

# Output
print(f"Slope (w1): {w1:.2f}")
print(f"Intercept (w0): {w0:.2f}")
print(f"Predictions: {y_pred}")
# Expected: negative slope (heavier cars consume more fuel, so lower MPG)
```

**Hints:**
- The sum of squared errors is the sum of (y_true - y_pred)² for all data points
- Use numpy's mean() function to calculate averages
- The closed-form solution avoids the need for iterative optimization
- Verify your results make intuitive sense (e.g., negative slope for weight vs MPG)

---

## Part 4: Use Case Application

**Question 12: Predicting Graduate School Admission**

**Scenario:**

You are working as a data scientist for a university admissions office. The office wants to develop a tool to help predict whether applicants will be admitted to graduate school based on their GRE score, TOEFL score, and undergraduate GPA. This will help both applicants understand their chances and help the office prioritize applications for detailed review.

**Data:**

You have historical data from previous applicants including their test scores and admission decisions.

```python
import numpy as np
import pandas as pd
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score, confusion_matrix

# Generate sample data (in a real scenario, this would be historical data)
np.random.seed(42)
n_samples = 500

# Generate features: GRE (260-340), TOEFL (80-120), GPA (2.5-4.0)
gre_scores = np.random.normal(310, 15, n_samples)
toefl_scores = np.random.normal(105, 10, n_samples)
gpa = np.random.normal(3.3, 0.4, n_samples)

# Clip values to realistic ranges
gre_scores = np.clip(gre_scores, 260, 340)
toefl_scores = np.clip(toefl_scores, 80, 120)
gpa = np.clip(gpa, 2.5, 4.0)

# Generate admission decisions (1 = admitted, 0 = not admitted)
# Higher scores increase probability of admission
admission_score = (gre_scores - 260)/80 + (toefl_scores - 80)/40 + (gpa - 2.5)/1.5
admission_prob = 1 / (1 + np.exp(-2*(admission_score - 1.5)))
admitted = (np.random.random(n_samples) < admission_prob).astype(int)

# Create DataFrame
data = pd.DataFrame({
    'GRE': gre_scores,
    'TOEFL': toefl_scores,
    'GPA': gpa,
    'Admitted': admitted
})

print(data.head())
print(f"\nAdmission rate: {admitted.mean():.2%}")
```

**Task:**

Build and evaluate a linear classification model to predict graduate school admission. Your solution should train a logistic regression model, evaluate its performance, and analyze which features are most important for admission decisions.

**Requirements:**
- Split the data into training (80%) and test (20%) sets
- Standardize the features before training (feature scaling is important for linear models)
- Train a logistic regression model on the training data
- Evaluate the model on the test set using accuracy and confusion matrix
- Interpret the model coefficients to understand which features have the strongest impact on admission decisions
- For a new applicant with GRE=320, TOEFL=110, GPA=3.5, predict their admission probability

**Hints:**
- Use `StandardScaler` to normalize features - this ensures all features are on the same scale
- The `predict_proba()` method of logistic regression gives probability estimates rather than just binary predictions
- Larger absolute values of coefficients (after standardization) indicate more important features
- The sign of the coefficient tells you whether the feature has a positive or negative relationship with admission
- A confusion matrix helps you understand not just overall accuracy but also false positives and false negatives

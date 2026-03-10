# Customer Churn Prediction using Machine Learning

## Project Overview

Customer churn occurs when customers stop using a company's services. Predicting churn is extremely important for businesses because retaining customers is usually more cost-effective than acquiring new ones.

This project builds a **machine learning model** to predict whether a telecom customer will churn based on demographic information, service usage, contract details, and billing data.

The goal is to help companies **identify customers who are likely to leave and take proactive actions to retain them**.

---

## Dataset

This project uses the **Telco Customer Churn Dataset**, which contains information about telecom customers.

The dataset includes features such as:

- Customer demographics
- Account details
- Service subscriptions
- Contract type
- Payment methods
- Monthly and total charges
- Churn status

### Target Variable

`Churn`

- **0 → Customer stays**
- **1 → Customer leaves**

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Loading
The dataset is loaded using the Pandas library and inspected to understand its structure.

### 2. Data Cleaning
Several preprocessing steps were applied:

- Converted `TotalCharges` from string to numeric
- Handled missing values
- Removed unnecessary column (`customerID`)

### 3. Data Preprocessing
Categorical variables were converted to numerical values using **Label Encoding** to make them suitable for machine learning models.

### 4. Exploratory Data Analysis (EDA)

EDA was performed to understand patterns and relationships in the data. This included:

- Distribution of churn vs non-churn customers
- Correlation heatmaps
- Visual analysis of customer behavior

### 5. Feature Selection

Important features used in the model include:

- Gender
- Tenure
- Internet service type
- Contract type
- Payment method
- Monthly charges
- Technical support and security services

### 6. Train-Test Split

The dataset was split into:

- **80% Training Data**
- **20% Testing Data**

This allows the model to learn from training data and evaluate performance on unseen data.

### 7. Machine Learning Model

A **Logistic Regression model** was trained to classify whether a customer is likely to churn.

### 8. Model Evaluation

The model performance was evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

These metrics help assess how well the model predicts customer churn.

---

## Model Performance

Example results obtained from the model:

- **Accuracy:** ~82%
- **Precision:** ~0.75
- **Recall:** ~0.70
- **F1 Score:** ~0.72

These results indicate that the model performs reasonably well in identifying customers who are likely to leave.

---

## Visualizations

The project includes several visualizations to better understand the data and model performance:

- Churn distribution charts
- Correlation heatmap
- Confusion matrix
- Feature relationships

These visualizations provide insights into customer behavior and churn patterns.

---

## Key Insights

Some insights obtained from the analysis:

- Customers with **month-to-month contracts** have higher churn rates.
- Customers with **higher monthly charges** are more likely to churn.
- Customers with **long-term contracts** are less likely to leave.
- Lack of technical support services may increase churn probability.

---
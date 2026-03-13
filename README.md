# Customer Churn Prediction & Customer Segmentation

# Project Overview

Customer churn is a major challenge for many businesses, as losing customers directly affects revenue and growth. This project aims to analyze customer behavior and predict the likelihood of customer churn using machine learning techniques.

In addition to predictive modeling, customer segmentation was performed using K-Means Clustering to identify distinct customer groups and better understand behavioral patterns. This approach helps businesses design targeted retention strategies for high-risk customers.

# Dataset

The project uses a telecommunication customer dataset that includes information about:

- Customer demographics

- Account information

- Service subscriptions

- Billing details

- Customer churn status

The target variable is Churn, which indicates whether a customer left the service.

# Project Workflow

1. Data Preprocessing

- Removed irrelevant columns such as customerID

- Handled missing values

- Converted categorical variables using one-hot encoding

- Scaled numerical features using StandardScaler

2. Exploratory Data Analysis (EDA)

- Explored the dataset to understand:

- Feature distributions

- Relationships between variables

- Patterns related to customer churn

3. Customer Segmentation

- Customer segmentation was performed using K-Means clustering.

- Steps included:

 - Encoding categorical variables

 - Scaling features

 - Determining the optimal number of clusters using the Elbow Method

 - Visualizing clusters using Principal Component Analysis (PCA)

This helped identify groups of customers with different behaviors and churn tendencies.

4. Machine Learning Models

- Several machine learning models were trained and compared:

- LogisticRegression

- KNeighborsClassifier

- RandomForestClassifier

- XGBClassifier

A preprocessing pipeline using ColumnTransformer and Pipeline was built to ensure consistent data transformation.

5. Model Optimization

- Hyperparameter tuning was performed using GridSearchCV with cross-validation to find the best model configuration.

# Final Model Performance

The Logistic Regression model achieved the best overall performance and was selected as the final model.

- Test Results

 - Metric	Score
 - Accuracy	0.80
 - Precision (Non-Churn)	0.82
 - Recall (Non-Churn)	0.92
 - Precision (Churn)	0.68
 - Recall (Churn)	0.46

The model performs well in identifying customers who are likely to stay, while still providing useful predictions for identifying customers at risk of churning.

# Key Insights

- Customer behavior varies across different segments identified through clustering.

- Certain clusters show significantly higher churn rates.

- Machine learning models can effectively predict churn with reasonable accuracy.

- Combining customer segmentation and predictive modeling provides deeper business insights.

- Technologies Used

 - Python

 - Pandas

 - NumPy

 - Scikit-learn

 - XGBoost

 - Matplotlib

 - Seaborn

# Future Improvements

- Improve churn detection using advanced models such as Gradient Boosting or Neural Networks

- Address class imbalance using techniques like SMOTE

- Deploy the model as a web application for real-time predictions

- Perform deeper customer behavior analysis

# Author

This project was developed as part of a machine learning and data science learning journey focused on building practical predictive analytics solutions.
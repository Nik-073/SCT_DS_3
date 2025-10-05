# SCT_DS_3
Decision Tree Classifier – Customer Purchase Prediction
📌 Project Overview

This project aims to build a Decision Tree Classifier to predict whether a customer will purchase a product or service based on their demographic and behavioural data.

We use the Bank Marketing Dataset from the UCI Machine Learning Repository, which contains information collected during direct marketing campaigns by a Portuguese banking institution.

🔗 Dataset Link: https://archive.ics.uci.edu/ml/datasets/Bank+Marketing

🎯 Objective

Input: Customer attributes such as Age, Job, Marital Status, Education, Previous Campaign Interaction, etc.

Output: Yes / No → Whether the customer will purchase the product (subscribe to term deposit).

Goal: Help businesses identify high-potential customers for better marketing strategies.

🛠️ Technologies Used
Category	Tools / Libraries
Programming	Python
Data Handling	pandas, numpy
Visualization	matplotlib, seaborn
Model Building	scikit-learn
Evaluation	accuracy_score, confusion_matrix, classification_report
📂 Project Workflow

Import Libraries & Load Dataset

Data Cleaning & Preprocessing

Handling missing values

Encoding categorical variables (Label Encoding / One-Hot Encoding)

Splitting data into Train/Test sets

Model Training – Decision Tree Classifier

Model Evaluation

Accuracy

Confusion Matrix

Classification Report

Visualization of Decision Tree (Optional)

Conclusion & Insights

✅ Sample Model Code (Core Part)
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix

# Split dataset
X = df.drop('y', axis=1)  # Features
y = df['y']               # Target

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train Model
clf = DecisionTreeClassifier()
clf.fit(X_train, y_train)

# Predictions
y_pred = clf.predict(X_test)

# Evaluation
print("Accuracy:", accuracy_score(y_test, y_pred))
print(confusion_matrix(y_test, y_pred))
print(classification_report(y_test, y_pred))

📊 Results & Insights

The Decision Tree model allows easy interpretability for marketing teams.

Features like previous campaign contact, age group, and job type strongly influence purchase decisions.

Model can be further improved using Random Forest or Hyperparameter Tuning.

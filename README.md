# 📌 Rock vs Mine Prediction using Machine Learning


🔹 Project Summary -

This project focuses on building a machine learning classification system to distinguish between rocks and underwater mines using sonar signal data. The model learns patterns from sonar frequency responses and predicts whether an object is a rock (R) or a mine (M).

The system is developed using Python and Logistic Regression, and it follows a complete ML workflow:
data loading, preprocessing, model training, evaluation, and prediction.



🔹 Key Steps in the Project

1. Data Collection & Processing -

• Dataset loaded from sonar_data.csv

• 60 numerical features + 1 target column (R or M)

• Converted labels into machine-readable format


2. Train-Test Split -

• Dataset split into training and testing sets

• Ensures unbiased evaluation of the model


3. Model Training -

• Used Logistic Regression from sklearn

• Trained on sonar signal features


4. Model Evaluation -

• Performance measured using accuracy score

• Compared training and testing accuracy


5. Prediction System -

• Built a predictive system that takes new sonar input

• Outputs whether the object is a Rock or a Mine



🔹 Tools & Technologies -

• Python

• Pandas, NumPy

• Scikit-learn

• Jupyter Notebook



🔹 Use Case -

This model can be used in naval defense systems, underwater exploration, and marine safety to detect hazardous objects using sonar data.


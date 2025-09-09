# AI-ML-internship-task6
Objective

To build a reusable, production-ready ML pipeline that predicts customer churn using the Telco dataset.

Ensure the pipeline handles preprocessing, model training, tuning, and saving for deployment.



---

Methodology / Approach

1. Data Preparation

Dropped irrelevant columns (customerID).

Converted target (Churn) to binary (Yes → 1, No → 0).

Handled missing values in TotalCharges.

Split into train/test sets.



2. Preprocessing with Pipeline

Numerical features → standardized using StandardScaler.

Categorical features → encoded using OneHotEncoder.

Combined using ColumnTransformer.



3. Model Training

Built Logistic Regression and Random Forest pipelines.

Used GridSearchCV for hyperparameter tuning.



4. Evaluation

Measured performance with Accuracy and Classification Report (Precision, Recall, F1-score).



5. Deployment

Saved the best pipeline using joblib for future use.





---

Key Results

The pipeline successfully automated preprocessing + model training.

Both Logistic Regression and Random Forest performed well, but the best model depends on hyperparameters.

Typically:

Logistic Regression achieves ~80–82% accuracy.

Random Forest can achieve ~82–85% accuracy.


Pipeline can be easily reused for new data prediction in production.

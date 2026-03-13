\# MLflow Iris Classification Experiment



\## Overview



This project demonstrates the \*\*complete MLflow experiment tracking and model lifecycle workflow\*\* using the \*\*Iris dataset\*\* from scikit-learn. The goal is to train multiple machine learning models, track experiments, log parameters and metrics, store artifacts, validate inference payloads, and register the best model in the MLflow Model Registry.



\## Workflow Explanation



\### 1. Experiment Tracking



An MLflow experiment named \*\*Iris\_Experiment\*\* was created to track model training runs. Each run records parameters, metrics, artifacts, and model outputs.



\### 2. Model Training



Two machine learning models were trained for comparison:



\* \*\*Logistic Regression\*\*

\* \*\*Random Forest\*\*



The Iris dataset was split into training and testing sets using `train\_test\_split()`.



\### 3. Parameter and Metric Logging



For each model, important parameters and metrics were logged using MLflow:



\* Parameters: model type, C value (Logistic Regression), number of estimators and max depth (Random Forest)

\* Metrics: Accuracy and F1 Score



\### 4. Artifact Logging



Two visual artifacts were generated and logged:



\* \*\*Confusion Matrix Plot\*\*

\* \*\*Model Performance Comparison Plot\*\*



These artifacts help visualize model performance and were stored in MLflow under the Artifacts section.



\### 5. Model Logging



The trained Random Forest model was logged using:

`mlflow.sklearn.log\_model()`



This saved the model files and environment configuration for reproducibility.



\### 6. Payload Validation for Inference



A payload validation function was implemented to ensure that:



\* The input contains the correct number of features

\* No missing values exist

\* All inputs are numeric



Prediction is performed only after the input passes validation.



\### 7. Model Registration



The trained model was registered in the \*\*MLflow Model Registry\*\* with the name:



\*\*MLflow\_Iris\_Classifier\*\*



This allows version control and lifecycle management of the model.



\### 8. Model Comparison



The MLflow UI comparison feature was used to compare runs from both models using recorded metrics.



\## Best Performing Model



After comparing the results in the MLflow UI, the \*\*Random Forest model performed the best\*\*.



\### Evaluation Metrics



\* \*\*Accuracy\*\*

\* \*\*F1 Score\*\*



The Random Forest model achieved the highest accuracy and F1 score, making it the best-performing model for this experiment.



\## Conclusion



This project successfully demonstrates the \*\*end-to-end MLflow workflow\*\*, including experiment tracking, model training, parameter and metric logging, artifact management, model registration, and run comparison. MLflow provides an efficient way to manage machine learning experiments and track model performance throughout the development lifecycle.




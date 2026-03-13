MLflow Iris Classification Experiment

Overview
This project demonstrates an end-to-end MLflow workflow using the Iris dataset from scikit-learn. The goal was to train multiple machine learning models, track experiments, log parameters and metrics, store artifacts, validate inference inputs, and manage the model lifecycle using the MLflow Model Registry.

Workflow Summary
First, an MLflow experiment named "Iris_Experiment" was created to track runs and store parameters, metrics, artifacts, and model outputs.
Two machine learning models were then trained for comparison: Logistic Regression and Random Forest. The Iris dataset was split into training and testing sets using train_test_split.

During training, important parameters such as model type, C value for Logistic Regression, and number of estimators for Random Forest were logged. Performance metrics including Accuracy and F1 Score were also recorded in MLflow.

Visual artifacts were generated to analyze model performance. These included a confusion matrix and a model comparison chart, which were saved and logged in MLflow.

The trained Random Forest model was logged using MLflow and stored along with its configuration files. A payload validation function was also implemented to ensure that prediction inputs have the correct shape, contain no missing values, and include only numeric data.

Finally, the trained model was registered in the MLflow Model Registry with the name "MLflow_Iris_Classifier", allowing version tracking and lifecycle management.

Best Performing Model
After comparing experiment runs in the MLflow UI, the Random Forest model performed better than Logistic Regression. The decision was based on evaluation metrics such as Accuracy and F1 Score, where Random Forest achieved the highest performance.

Tools Used
Python, Scikit-learn, MLflow, Matplotlib, Seaborn, and Jupyter Notebook.

Conclusion
This project demonstrates how MLflow can be used to manage the entire machine learning workflow, from experiment tracking and model training to artifact logging and model registration.

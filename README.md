# MLflow Iris Classification Experiment

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-green)
![Status](https://img.shields.io/badge/Project-Complete-brightgreen)

## Project Overview

This project demonstrates a **complete MLflow workflow for machine learning experiment tracking and model lifecycle management** using the **Iris dataset** from Scikit-learn.

The goal of the project is to show how MLflow can be used to manage the **entire machine learning pipeline**, including experiment tracking, model comparison, artifact logging, inference validation, and model registration.

The workflow simulates a **real-world ML experiment pipeline**, where multiple models are trained, evaluated, tracked, and the best model is registered for future use.

---

## Key Features

* MLflow experiment tracking
* Training multiple ML models for comparison
* Parameter and metric logging
* Artifact logging (visualizations)
* Model versioning and registration
* Payload validation before inference
* Model run comparison through MLflow UI

---

## Dataset

The project uses the **Iris dataset**, a well-known dataset in machine learning used for classification tasks.

| Property | Value        |
| -------- | ------------ |
| Dataset  | Iris Dataset |
| Source   | Scikit-learn |
| Samples  | 150          |
| Features | 4            |
| Classes  | 3            |

### Feature Description

| Feature      | Description           |
| ------------ | --------------------- |
| Sepal Length | Length of sepal in cm |
| Sepal Width  | Width of sepal in cm  |
| Petal Length | Length of petal in cm |
| Petal Width  | Width of petal in cm  |

### Target Classes

| Class ID | Flower     |
| -------- | ---------- |
| 0        | Setosa     |
| 1        | Versicolor |
| 2        | Virginica  |

---

## Machine Learning Models

Two classification models were trained and evaluated.

| Model               | Description                                 |
| ------------------- | ------------------------------------------- |
| Logistic Regression | Baseline classification algorithm           |
| Random Forest       | Ensemble model with multiple decision trees |

These models were compared using MLflow's **run comparison tools**.

---

## Experiment Workflow

| Task   | Description                                        |
| ------ | -------------------------------------------------- |
| Task 1 | Create MLflow experiment and track runs            |
| Task 2 | Train Logistic Regression and Random Forest models |
| Task 3 | Log model parameters and performance metrics       |
| Task 4 | Generate and log visual artifacts                  |
| Task 5 | Log trained model using MLflow                     |
| Task 6 | Implement payload validation before prediction     |
| Task 7 | Register trained model in MLflow Model Registry    |
| Task 8 | Compare model runs using MLflow UI                 |

---

## Logged Parameters

| Model               | Parameters              |
| ------------------- | ----------------------- |
| Logistic Regression | C, max_iter             |
| Random Forest       | n_estimators, max_depth |

---

## Evaluation Metrics

| Metric    | Purpose                              |
| --------- | ------------------------------------ |
| Accuracy  | Overall prediction correctness       |
| Precision | Correct positive predictions         |
| Recall    | Ability to detect true positives     |
| F1 Score  | Balance between precision and recall |

---

## Artifact Logging

The following visual artifacts were generated and logged in MLflow:

| Artifact               | Purpose                      |
| ---------------------- | ---------------------------- |
| Confusion Matrix       | Visualize prediction results |
| Model Comparison Chart | Compare model performance    |

Artifacts are stored in the **MLflow UI under the Artifacts tab**.

---

## Model Registration

The best performing model was registered in the **MLflow Model Registry**.

| Model Name             | Version   |
| ---------------------- | --------- |
| MLflow_Iris_Classifier | Version 1 |

Model registration allows:

* Model versioning
* Lifecycle management
* Deployment readiness

---

## Best Performing Model

After comparing runs in MLflow:

**Random Forest performed the best.**

| Model               | Accuracy | F1 Score |
| ------------------- | -------- | -------- |
| Logistic Regression | High     | High     |
| Random Forest       | Highest  | Highest  |

Random Forest achieved the best performance across the evaluation metrics.

---

## Project Structure

```
ml_flow_project
│
├── iris_mlflow.ipynb
├── README.md
└── screenshots
```

---

## Technologies Used

| Technology       | Purpose                              |
| ---------------- | ------------------------------------ |
| Python           | Programming language                 |
| Scikit-learn     | Machine learning models              |
| MLflow           | Experiment tracking & model registry |
| Matplotlib       | Data visualization                   |
| Seaborn          | Statistical visualization            |
| Jupyter Notebook | Development environment              |

---

## How to Run the Project

Clone the repository:

```
git clone https://github.com/your-username/your-repo-name.git
```

Navigate to the project directory:

```
cd ml_flow_project
```

Run the notebook:

```
jupyter notebook
```

Start the MLflow UI:

```
mlflow ui
```

Open in browser:

```
http://127.0.0.1:5000
```

---

## Conclusion

This project demonstrates how **MLflow can be used to manage the complete machine learning experiment lifecycle**. From training models to tracking experiments, logging artifacts, validating inference inputs, and registering models, MLflow provides a powerful framework for building reproducible and well-managed machine learning pipelines.

---

## Author

Machine Learning Experiment using **MLflow + Scikit-learn**
Built as part of a hands-on ML workflow demonstration.

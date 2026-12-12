# Breast Cancer Classification Using PySpark ML

A Big Data Analytics and Machine Learning project that uses **Apache Spark (PySpark)** to classify breast cancer tumors as Benign or Malignant using machine learning algorithms.

## Project Overview

This project demonstrates how PySpark can be used for data processing, data cleaning, exploratory data analysis, feature engineering, and machine learning classification.

The project uses the **Breast Cancer Wisconsin dataset** to build classification models that predict whether a tumor is:

- **Benign (0):** Non-cancerous tumor.
- **Malignant (1):** Cancerous tumor.

Four machine learning classification algorithms are implemented and evaluated using PySpark MLlib.

## Technologies Used

- Python
- Apache Spark
- PySpark
- PySpark SQL
- PySpark ML
- Jupyter Notebook
- CSV Dataset

## Dataset Information

**Dataset:** Breast Cancer Wisconsin Dataset

The dataset contains tumor-related attributes used to classify tumors into benign and malignant categories.

**Total Records:** 699

**Features used for prediction:**

1. Clump Thickness
2. Uniform Cell Size
3. Uniform Cell Shape
4. Marginal Adhesion
5. Single Epithelial Cell Size
6. Bare Nuclei
7. Bland Chromatin
8. Normal Nucleoli
9. Mitoses

**Target Column:** `benormal`

- Original value `2` represents Benign.
- Original value `4` represents Malignant.

The ID column is removed before model training.

## Project Workflow

### 1. Data Loading

- Create a SparkSession.
- Load the CSV dataset into a PySpark DataFrame.
- Display the dataset and inspect its structure.

### 2. Data Cleaning and Preprocessing

- Remove the unnecessary ID column.
- Replace missing-value markers (`?`) in the `barenuclei` column with `0`.
- Convert the `barenuclei` column into an integer.
- Calculate the mean and replace zero values with the calculated mean.
- Convert predictor columns into numeric data types.
- Convert the target column into binary labels.

### 3. Data Analysis Using PySpark SQL

The notebook performs different DataFrame operations, including:

- `select()` – Select specific columns.
- `filter()` – Filter records based on conditions.
- `groupBy()` – Group records by diagnosis.
- `count()` – Count records.
- `avg()` – Calculate average values.
- `max()` – Find maximum values.
- `isin()` – Filter records matching specified values.
- `between()` – Filter values within a range.
- `agg()` – Perform multiple aggregate operations.

### 4. Feature Engineering

- Use PySpark `VectorAssembler`.
- Combine the nine predictor columns into a single feature vector.
- Store the assembled features in the `feature` column.

### 5. Train-Test Split

The dataset is divided into:

- **80% Training Data:** 555 records.
- **20% Testing Data:** 144 records.

### 6. Machine Learning Models

Four classification algorithms are implemented using PySpark MLlib:

1. Random Forest Classifier
2. Logistic Regression
3. Decision Tree Classifier
4. Gradient-Boosted Tree (GBT) Classifier

### 7. Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Area Under ROC (AUC)
- Area Under PR (AUPR)

## Model Performance

The following results are recorded in the notebook's existing output.

| Algorithm | Accuracy |
|---|---:|
| Random Forest | 98.61% |
| Logistic Regression | 97.92% |
| Decision Tree | 97.22% |
| Gradient-Boosted Tree | 97.22% |

**Best recorded accuracy:** Random Forest Classifier (98.61%).

*Note: These are the results from the notebook's recorded execution. The train-test split does not specify a random seed, so results may vary when the notebook is executed again.*

## Prerequisites

- Python
- Java (required by Apache Spark)
- Jupyter Notebook
- PySpark

## Learning Outcomes

Through this project, I practiced:

- Working with Apache Spark and PySpark.
- Loading and processing CSV datasets.
- Cleaning and transforming data.
- Performing DataFrame operations and aggregations.
- Handling missing values.
- Feature engineering using VectorAssembler.
- Training classification models using PySpark MLlib.
- Evaluating machine learning model performance.

## Disclaimer

This project is developed for academic and educational purposes. The classification results are not intended for medical diagnosis or clinical decision-making.

---

**Project Category:** Big Data Analytics & Machine Learning  
**Tools:** Python, PySpark, Apache Spark, Jupyter Notebook  
**Dataset:** Breast Cancer Wisconsin

# Student academic performance model

This project explores the application of machine learning techniques to predict students' academic outcomes based on their demographic, socioeconomic, family and academic characteristics.

The objective is to develop predictive models capable of classifying students into three academic outcome categories:

Dropout: Students who discontinue their studies before completion.

Enrolled: Students who remain enrolled in the school.

Graduate: Students who successfully complete their studies.

The project also investigates the factors associated with student academic outcomes and evaluates how different machine learning algorithms perform in predicting these outcomes.

## Project Objectives

The major objectives of this project are to:

1. Explore student demographic, academic and socioeconomic characteristics.

2. Identify patterns and relationships between student characteristics and academic outcomes with statistical tests.

3. Perform data cleaning and preprocessing to prepare the dataset for modelling.

4. Develop and compare different machine learning classification algorithms.

5. Evaluate model performance using appropriate classification metrics.

6. Conduct error analysis to understand model limitations and misclassification patterns.

7. Feature Importance - Which academic vs financial vs behavioural signals matter most?

## Information on features in the table
- Marital status
- Application mode
- Application order
- Course
- Daytime/evening attendance
- Previous qualification
- Previous qualification (grade)
- Nacionality
- Mother's qualification
- Father's qualification
- Mother's occupation
- Father's occupation
- Admission grade
- Displaced
- Educational special needs
- Debtor
- Tuition fees up to date
- Gender
- Scholarship holder
- Age at enrollment
- International
- Curricular units 1st sem (credited)
- Curricular units 1st sem (enrolled)
- Curricular units 1st sem (evaluations)
- Curricular units 1st sem (approved)
- Curricular units 1st sem (grade)
- Curricular units 1st sem (without evaluations)
- Curricular units 2nd sem (credited)
- Curricular units 2nd sem (enrolled)
- Curricular units 2nd sem (evaluations)
- Curricular units 2nd sem (approved)
- Curricular units 2nd sem (grade)
- Curricular units 2nd sem (without evaluations)
- Unemployment rate
- Inflation rate
- GDP

## Target column
- Target (Dropout, Enrolled, Graduate)

Dataset Source: https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success

Dataset Size: [4,424 rows, 37 columns]

The project was developed using the following technologies:

- Python: Primary programming language.
- Pandas: Data manipulation and analysis.
- Matplotlib: Data visualisation.
- Seaborn: Statistical visualisation.
- Scikit-learn: Machine learning, preprocessing and model evaluation.
- Category Encoders: Categorical feature encoding.
- Visual Studio Code: Development and experimentation.

## Data Cleaning and Preprocessing

Several preprocessing operations were performed to improve data quality and prepare the dataset for machine learning.

The operations included:

- Checking for missing values.
- Identifying duplicate records.
- Inspecting data types and correcting inconsistencies.
- Replacing values for easy analysis
- Cleaning column names by removing unnecessary whitespace.
- Examining numerical and categorical variables.
- Separating features from the target variable.

### Categorical Encoding

Different encoding techniques were explored based on the cardinality of categorical features.
- One-Hot Encoding was applied to low-cardinality categorical variables.
- Target Encoding and Frequency Encoding was applied to high-cardinality categorical variables.
- Standard Scaler were applied to imbalanced or spread numerical variables to standardise their scales.








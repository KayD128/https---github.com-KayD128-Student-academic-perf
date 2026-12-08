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

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to understand the structure and distribution of the data. The analysis included:

- Tabular view of Statistical distributions.
- Univariate and Bivariate analysis of numerical and categorical variables.
- Distribution analysis using histograms and density plots.
- Identification of skewness in numerical features.
- Categorical frequency distributions.
- Correlation analysis using a correlation heatmap.
- Examination of relationships between student characteristics and academic outcomes.
- Analysis of target class distribution.

## Feature Engineering and Selection

Feature engineering and selection were considered to improve the predictive capabilities of the models. The process involved examining feature distributions, relationships and relevance to the target variable. No feature was included but some of the fearures were dropped; e.g. Nationality, attendance, educational special needs etc. The model was tested with and without all the features.

## Model Development

Different supervised machine learning classification algorithms were explored to predict student academic outcomes. They were tested with different hyperparameters, GridSearchCV was used.

The algorithms investigated included:

- Logistic Regression
- Random Forest Classifier

The models were evaluated using multiple classification metrics rather than relying solely on accuracy. The evaluation metrics included:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report
- Cross-validation was also considered to assess model generalisation.

## Results and Findings


## Additional Experiment: Binary Classification

An additional experiment was considered in which the Enrolled category was excluded, leaving two outcome classes:

- Dropout
- Graduate

The purpose was to investigate whether a binary classification approach could better distinguish between students who discontinued their studies and those who successfully completed their programmes. This experiment was treated separately from the original three-class classification problem. It was observed that the binary classification performed better than the three-class classification problem, with a significant increase on accuracy.

## Conclusion

This project demonstrates how machine learning can be applied to student academic data to identify patterns associated with educational outcomes and predict student academic success. By exploring different classification algorithms, preprocessing techniques and evaluation methods, the project provides an opportunity to understand the predictive value of student personal, demographic, academic and socioeconomic characteristics.

The findings may support higher education institutions in developing data-informed approaches to student retention, academic monitoring and institutional planning. However, predictive models should be treated as decision-support tools rather than definitive assessments of individual students.


## Recommendations

Potential areas for further development include:

- Exploring additional machine learning algorithms.
- Improving hyperparameter optimisation.
- Investigating feature importance.
- Addressing class imbalance where necessary.
- Evaluating model fairness across student groups.
- Testing the model on independent datasets.
- Developing a simple web application for making predictions.
- Investigating more on the Binary classification and how it can be useful.

This project was developed for educational and research purposes to explore the application of machine learning in higher education.

Diabetes Prediction Using Machine Learning
Project Overview
This project applies machine learning techniques to predict the likelihood of diabetes using the Pima Indians Diabetes Dataset.
The project explores data preprocessing, missing-value treatment, class imbalance handling, model development, performance evaluation and feature importance analysis.
Three classification algorithms were developed and compared:
•	Logistic Regression
•	Random Forest
•	Gradient Boosting
Logistic Regression was selected as the final model because it achieved the highest recall among the three models.
Disclaimer: This is an educational machine learning project and is not a clinically validated diabetes diagnostic tool.
Project Objectives
•	Explore and understand the diabetes dataset.
•	Identify and treat invalid zero values.
•	Handle missing values using median imputation.
•	Apply feature scaling and address class imbalance.
•	Train and compare three machine learning models.
•	Evaluate models using multiple classification metrics.
•	Identify influential predictive features.
•	Save and test a reusable machine learning pipeline.
Dataset Description
The project uses the Pima Indians Diabetes Dataset.
•	Total observations: 768
•	Input features: 8
•	Target variable: Outcome
•	Outcome 0: No Diabetes
•	Outcome 1: Diabetes
Features
1.	Pregnancies
2.	Glucose
3.	BloodPressure
4.	SkinThickness
5.	Insulin
6.	BMI
7.	DiabetesPedigreeFunction
8.	Age
Data Preprocessing
The following preprocessing steps were performed:
•	Identified invalid zero values in Glucose, BloodPressure, SkinThickness, Insulin and BMI.
•	Replaced invalid zeros with missing values.
•	Applied median imputation.
•	Applied StandardScaler for numerical feature scaling.
•	Split the dataset into training and testing sets using an 80:20 ratio.
•	Used stratification to preserve class proportions.
•	Applied balanced class weights or sample weights during model training.
Machine Learning Models
The following algorithms were implemented:
•	Logistic Regression
•	Random Forest Classifier
•	Gradient Boosting Classifier
Model Evaluation Results
Model	               Accuracy	     Precision	 Recall	  F1-score   ROC-AUC
Logistic Regression	73.38%	       60.32%	 70.37%	  64.96%     81.26%
Random Forest	        74.03%	       61.67%	68.52%	  64.91%     82.91%
Gradient Boosting	74.03%	       62.07%	66.67%	  64.29%     80.93%
Selected Model: Logistic Regression
Logistic Regression was selected because it achieved:
•	Accuracy: 73.38%
•	Precision: 60.32%
•	Recall: 70.37%
•	F1-score: 64.96%
•	ROC-AUC: 81.26%
It also recorded the fewest false negatives among the three models.
Random Forest achieved the highest ROC-AUC of 82.91%.
Feature Importance
Permutation importance identified the following leading features:
1.	Glucose
2.	BMI
3.	Pregnancies
4.	DiabetesPedigreeFunction
5.	Age
Glucose recorded the highest permutation importance, indicating its substantial contribution to the predictive performance of the selected model.
These results describe predictive relationships and do not establish medical causation.
Project Structure
Diabetes_Prediction_Capstone/
│
├── data/
│   └── diabetes.csv
│
├── notebooks/
│   └── Diabetes_Prediction_Capstone.ipynb
│
├── models/
│   └── diabetes_prediction_pipeline.joblib
│
├── reports/
│   └── Diabetes_Prediction_Project_Summary_Report.pdf
│
└── README.md
Technologies and Libraries
•	Python
•	Jupyter Notebook
•	Pandas
•	NumPy
•	Matplotlib
•	Seaborn
•	Scikit-learn
•	Joblib
•	Git and GitHub
How to Run the Project
1.	Clone or download this repository.
2.	Install Python and Jupyter Notebook.
3.	Install the required libraries:
pip install pandas numpy matplotlib seaborn scikit-learn joblib
4.	Place the dataset in the data folder.
5.	Open the project notebook.
6.	Run the notebook cells sequentially.
Loading the Saved Model
The trained pipeline can be loaded using Joblib:
import joblib

model = joblib.load(
    "models/diabetes_prediction_pipeline.joblib"
)
A new observation can be passed to the model using the same eight input features in the correct order.
Limitations and Ethical Considerations
•	The dataset contains only 768 observations.
•	The dataset represents a specific population and may not generalise to other populations.
•	Imputed values may differ from actual measurements.
•	The model produces false positives and false negatives.
•	The model has not undergone clinical validation.
•	Healthcare predictions require privacy protection, fairness assessment and professional human oversight.
This project is strictly for educational and research purposes. It must not be used to diagnose diabetes or replace professional medical advice, clinical assessment or laboratory testing.
Conclusion
This project demonstrates the application of machine learning to healthcare-related data.
Three classification models were developed, evaluated and compared. Logistic Regression was selected based on its stronger recall, while Random Forest achieved the highest ROC-AUC.
The complete Logistic Regression pipeline was saved and successfully tested using Joblib.
The project provided practical experience in data cleaning, preprocessing, machine learning, model evaluation, interpretation and responsible AI development.
Author
Gabriel Juwon Onemano
Data Science Learner | Machine Learning Enthusiast


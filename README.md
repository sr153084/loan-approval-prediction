# loan-approval-prediction
Machine Learning project for predicting loan approval

## Project Overview
This project aims to predict whether a loan application will be approved or rejected using Machine Learning classification algorithms.

The goal is to analyze applicant information, identify important factors affecting loan approval, and build a model that can make accurate predictions.

## Dataset
- Number of records: 4,269
- Number of features: 13
- Target variable: `loan_status`

The dataset contains information such as:
- Number of dependents
- Education
- Self-employment status
- Annual income
- Loan amount
- Loan term
- CIBIL score
- Residential and commercial assets

## Project Workflow

1. **Data Understanding**
   - Explored the dataset structure.
   - Checked missing values and duplicates.
   - Analyzed target distribution.

2. **Data Preprocessing**
   - Cleaned column names and categorical values.
   - Encoded categorical features.
   - Removed the unnecessary `loan_id` column.
   - Split the data into training, validation, and testing sets.
   - Applied MinMaxScaler where needed.

3. **Exploratory Data Analysis (EDA)**
   - Analyzed numerical feature distributions.
   - Used boxplots to explore relationships with loan status.
   - Created a correlation heatmap.

4. **Model Training**
   The following classification algorithms were implemented:
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - Support Vector Machine (SVM)
   - K-Nearest Neighbors (KNN)

5. **Hyperparameter Tuning**
   - Applied GridSearchCV to optimize the Random Forest model.
   - Used 5-fold cross-validation.

6. **Handling Class Imbalance**
   - Applied SMOTE to balance the training data.
   - Compared the results with the original model.

7. **Model Evaluation**
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix

## Results

The Original Random Forest model achieved the best overall performance.

| Metric | Test Score |
|---|---:|
| Accuracy | 98% |
| Macro F1-score | 98% |
| Approved Recall | 99% |
| Rejected Recall | 97% |

The model correctly classified 840 out of 854 test samples.

## Key Findings
- CIBIL score showed a strong relationship with loan approval status.
- Random Forest performed better than the other tested classifiers.
- Hyperparameter tuning did not improve the original Random Forest model.
- SMOTE did not provide a significant improvement in overall performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Google Colab
- Git & GitHub

## How to Run

1. Clone this repository.
2. Open the Jupyter Notebook using Google Colab.
3. Upload the dataset file `loan_approval_dataset.csv` to the root of your Google Drive.
4. Mount Google Drive when prompted.
5. Run the notebook cells in order.

## Conclusion
The project demonstrates a complete Machine Learning classification workflow, from data exploration and preprocessing to model training, evaluation, and comparison.

The Random Forest classifier achieved 98% accuracy on the unseen test data, showing strong predictive performance for loan approval prediction.

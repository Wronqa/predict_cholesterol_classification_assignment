
# Cholesterol-lowering Supplement Classification

## Project Objective
This project aims to develop a machine learning classification model to determine whether a patient requires a cholesterol-reducing supplement. The model is trained on historical patient data and then used to predict supplement needs for new patients.

## Dataset
The dataset comprises various patient attributes influencing cholesterol levels. Key features include:
*   **Age** (Numeric): Patient’s age in years. Importance: Age is a major risk factor for high cholesterol, as metabolism slows with age.
*   **Gender** (Categorical: Male/Female): Biological sex of the patient. Importance: Cholesterol levels tend to vary between men and women, especially after menopause.
*   **BMI** (Body Mass Index) (Numeric): A measure of body fat based on height and weight. Importance: Higher BMI is often linked to higher cholesterol levels.
*   **Total Cholesterol** (Numeric): The overall level of cholesterol in the blood (mg/dL). Importance: A high value (>240 mg/dL) is a strong indicator of cardiovascular risk.
*   **LDL Cholesterol** (Low-Density Lipoprotein) (Numeric): The "bad" cholesterol that contributes to artery blockage. Importance: Higher LDL (>160 mg/dL) increases the risk of heart disease.
*   **HDL Cholesterol** (High-Density Lipoprotein) (Numeric): The "good" cholesterol that helps remove excess cholesterol. Importance: Higher HDL (>60 mg/dL) is beneficial, while low levels can be a risk factor.
*   **Triglycerides** (Numeric): A type of fat in the blood that stores excess energy from food. Importance: High levels (>200 mg/dL) are associated with increased heart disease risk.
*   **Physical Activity** (Categorical: Low/Moderate/High): The level of exercise or movement the patient engages in. Importance: Regular physical activity can reduce cholesterol levels.
*   **Dietary Habits** (Categorical: Healthy/Moderate/Unhealthy): The patient’s nutrition habits. Importance: Diet plays a major role in cholesterol levels.
*   **Family History** (Categorical: Yes/No): Whether the patient has a family history of high cholesterol. Importance: Genetic predisposition can influence cholesterol levels.
*   **Need Supplement** (Target Variable) (Binary: 0 = No, 1 = Yes):
    * 1 (Yes) = The patient needs a supplement to reduce cholesterol.
    * 0 (No) = The patient does not need a supplement.

## Methodology

The following steps were performed to build and evaluate the classification model:

1.  **Data Import and Initial Preparation**:
    *   The `train_cholesterol.xlsx` dataset was loaded into a pandas DataFrame.
    *   The `id` column, identified as irrelevant for model training, was dropped from the dataset.
2.  **Feature Engineering and Preprocessing**:
    *   **Ordinal Encoding**: `Physical_Activity` (Low, Moderate, High) and `Dietary_Habits` (Healthy, Moderate, Unhealthy) were encoded using `OrdinalEncoder` to maintain their inherent order.
    *   **One-Hot Encoding**: `Gender` (Male/Female) and `Family_History` (Yes/No) were encoded using `OneHotEncoder` with `drop='first'` to avoid multicollinearity.
    *   **Column Transformation Pipeline**: A `ColumnTransformer` was used to apply these encoders efficiently, with `remainder='passthrough'` to keep numerical columns (Age, BMI, Total Cholesterol, LDL Cholesterol, HDL Cholesterol, Triglycerides).
    *   The preprocessed data was then converted into a new DataFrame, `transformed_df`.
3.  **Data Splitting**:
    *   The preprocessed features (`X`) and the target variable (`y`, `Need_Supplement`) were separated.
    *   The dataset was split into training (80%) and testing (20%) sets using `train_test_split` with `random_state=42` for reproducibility.
4.  **Data Standardisation**:
    *   Numerical features (`Age`, `BMI`, `Total_Cholesterol`, `LDL_Cholesterol`, `HDL_Cholesterol`, `Triglycerides`) in both the training and testing sets were standardized using `StandardScaler` to ensure all features contribute equally to the model.
    *   The standardized numerical features were integrated back into the respective `X_train` and `X_test` DataFrames.
5.  **Model Training**:
    *   A `RandomForestClassifier` was chosen as the classification model due to its robustness and performance.
    *   The model was initialized with `random_state=42`.
    *   The model was trained using the `X_train` and `y_train` datasets.

6.  **Prediction and Evaluation**:
    *   Predictions were made on the `X_test` dataset.
    *   The model's performance was evaluated using `accuracy_score`, `recall_score`, and `f1_score`.
    *   A confusion matrix was generated and visualized using `seaborn.heatmap` to provide a clear understanding of true positives, true negatives, false positives, and false negatives.

7.  **Final Prediction for New Patients**:
    *   The `predict_cholesterol.xlsx` dataset (20 new patients) was loaded.
    *   The same preprocessing steps (dropping 'id', applying `ColumnTransformer` and `StandardScaler`) were applied to this new dataset to ensure consistency with the training data.
    *   The trained `RandomForestClassifier` model was used to predict the `Need Supplement` for these 20 patients.
    *   The predictions were added as a new column to the `to_predict_df` DataFrame.
    *   The final results, including predictions, were saved to an Excel file named `final_predict_cholesterol.xlsx`.


## Evaluation Criteria
The project will be evaluated based on:
*   **Classification Accuracy**: The number of correct predictions out of 20 new patients.
*   **Code Quality**: Sophistication, clarity, and efficiency of the Python code in the Jupyter Notebook.


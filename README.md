The goal of this project was to analyze the German Credit dataset, understand the factors affecting credit risk, and build predictive models to classify applicants as having good or bad credit risk. The project also included model interpretation using SHAP and deployment of the best model in a Streamlit app for practical use.

1. Data Import and Initial Exploration

Libraries Used:

numpy & pandas: For numerical and tabular data manipulation.

matplotlib.pyplot & seaborn: For data visualization and exploratory data analysis.

Dataset Loading:
df = pd.read_csv("german_credit_data.csv") loaded the data.

Exploration Steps:

df.head(), df.shape(), df.info(): To understand data size, types, and basic structure.

df.describe(), df["Age"].describe(), df["Risk"].value_counts(): Provided statistical summaries and distribution of features.

df.isna().sum() & df.duplicated().sum(): Checked for missing and duplicate values.

Achievement:
We confirmed data quality, identified columns to clean (Unnamed: 0), and handled missing values. No duplicates were found.

2. Data Cleaning and Preprocessing

Dropped unnecessary columns like Unnamed: 0.

Reset index after removing missing values.

Selected numerical and categorical columns for analysis.

Categorical variables identified: "Sex", "Job", "Housing", "Saving accounts", "Checking account", "Purpose".

Achievement:
Cleaned dataset ready for exploratory analysis and modeling.

3. Exploratory Data Analysis (EDA)

Numerical Features:

Histograms and boxplots (Age, Credit amount, Duration) were used to study distributions and outliers.

Outlier analysis with Duration >= 60 revealed extreme loan durations.

Categorical Features:

Countplots for "Sex", "Job", "Housing", "Saving accounts", "Checking account", "Purpose" showed distribution of categories.

Groupby and pivot tables revealed patterns like average credit by job, sex, and housing type.

Correlation Analysis:

Heatmaps (corr()) showed relationships among numerical features, highlighting Credit amount correlation with Duration.

Visual Analysis:

Scatterplots, violin plots, and risk-based boxplots revealed patterns:

Higher credit amounts are often associated with specific job types and savings accounts.

Risk distribution varies across numerical and categorical features.

Achievement:
EDA provided insights into the data patterns, helping understand which features influence credit risk, guiding feature selection and preprocessing.

4. Feature Selection and Encoding

Selected features: "Age", "Sex", "Job", "Housing", "Saving accounts", "Checking account", "Credit amount", "Duration".

Target variable: "Risk" (Good or Bad credit).

Label Encoding:
Categorical features and target were encoded for machine learning models.

Saved encoders using joblib for later deployment.

Achievement:
Transformed dataset into a machine-learning-ready format while preserving the ability to decode inputs later.

5. Train-Test Split

Split data into training (80%) and testing (20%) sets with stratification on Risk to maintain class balance.

Achievement:
Ensured that model evaluation reflects realistic performance on unseen data.

6. Model Building and Hyperparameter Tuning

Models used:

Decision Tree

Random Forest

Extra Trees

XGBoost

GridSearchCV: Used to tune hyperparameters like max_depth, min_samples_split, n_estimators, and learning_rate.

Evaluation Metric: Accuracy on the test set.

Achievement:

Best-performing model: Extra Trees Classifier (high accuracy and robust performance).

Optimized hyperparameters ensured better generalization and reliability.

7. Model Interpretation using SHAP

SHAP (SHapley Additive exPlanations) was used to:

Understand feature importance.

Visualize how each feature influences predictions.

Create force plots to explain individual predictions.

Achievement:
Provided transparent and interpretable predictions, crucial in financial applications for compliance and trust.

8. Deployment

Built a Streamlit app to allow real-time input of applicant information.

Encoders and the trained Extra Trees model were loaded to:

Transform user input.

Predict credit risk (Good/Bad).

Users can interact with the app for instant credit risk predictions.

Achievement:
Converted analytical insights into a usable, end-to-end application demonstrating practical deployment.

9. Key Insights & Observations

Risk distribution is influenced by age, credit amount, duration, and categorical features like housing, savings, and checking account status.

Model performance improved significantly after:

Encoding categorical variables.

Handling class imbalance (class_weight and scale_pos_weight).

SHAP analysis confirmed most impactful features like Credit amount, Duration, and Savings account.

10. Final Takeaways

The project successfully:

Cleaned and explored the dataset.

Built multiple predictive models.

Tuned hyperparameters for optimal performance.

Provided model interpretability via SHAP.

Deployed a functional application for real-world predictions.

Business impact:

The bank can use this model to pre-screen loan applicants, reduce defaults, and make informed lending decisions.

Learning outcomes:

Comprehensive EDA, feature engineering, model selection, hyperparameter tuning, interpretation, and deployment.

Integration of ML pipelines into a production-ready application.

✅ Conclusion Statement:
This project demonstrates a complete data science workflow: from data cleaning, exploration, feature engineering, and modeling, to interpretation and deployment. By combining robust machine learning models with interpretability tools like SHAP and a user-friendly Streamlit interface, it offers actionable insights and practical utility for credit risk prediction, ensuring informed financial decision-making.

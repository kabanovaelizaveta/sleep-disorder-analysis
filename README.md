# Sleep Disorder Analysis & Classification

## Objective
Build machine learning models to analyze health and lifestyle factors and classify whether a person suffers from a sleep disorder (e.g., insomnia, sleep apnea, or none).

## Dataset
- **Source**: [Sleep_health_and_lifestyle_dataset (Kaggle)]([https://www.kaggle.com/competitions/aptos2019-blindness-detection](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset))
- **Format**: CSV (individual records with lifestyle and health attributes)
- **Dataset Columns**: 
  - Person ID – unique identifier for each individual
  - Gender – Male / Female
  - Age – age in years
  - Occupation – individual’s profession
  - Sleep Duration (hours) – average daily sleep hours
  - Quality of Sleep (1–10) – subjective rating
  - Physical Activity Level (minutes/day) – daily activity level
  - Stress Level (1–10) – subjective rating
  - BMI Category – Underweight, Normal, Overweight
  - Blood Pressure (systolic/diastolic) – measured in mmHg
  - Heart Rate (bpm) – resting heart rate
  - Daily Steps – step count per day
  - Sleep Disorder – target variable: None, Insomnia, Sleep Apnea
- **Classes**:
  - None – no disorder detected
  - Insomnia – difficulty falling or staying asleep
  - Sleep Apnea – breathing interruptions during sleep
  - 
## Approach
- **Exploratory Data Analysis (EDA)**: class distribution, visualizations, pattern recognition, correlations 
- **Feature Engineering**:
  - Dropped irrelevant columns
  - Handled missing values
  - Transformed columns into more useful formats (e.g., splitting blood pressure into high/low values)
  - Renamed columns for consistency and clarity
- **Class imbalance**: handled with SMOTE
- **Dataset split**: train / test
- **Modeling**:
  - RandomForestClassifier
  - K-Nearest Neighbors (KNN)
  - BaggingClassifier
  - Naive Bayes
  - XGBoost
  - MLPClassifier (Neural Network)
- **Hyperparameter tuning**: GridSearchCV, RandomizedSearchCV, VotingClassifier
- **Predictions**: two samples 
  
## Methods / Algorithms
- Supervised Classification
- Ensemble methods: Random Forest, Bagging, Voting Classifier
- Boosting: XGBoost
- Neural Networks: MLPClassifier 

## Evaluation Metrics
- **Accuracy** (primary metric)
- **Precision**
- **Recall** 
- **F1 Score**

## Results
- Random Forest and KNN performed strongly across all metrics
- MLPClassifier achieved the best accuracy (~0.91) with tuned parameters
- Feature importance highlighted Blood Pressure, BMI, and Sleep Duration as top predictors

### Summary Table (Top 5 vs Baseline CNN)

| **Model**                             | Accuracy  | Precision | Recall    | F1 Score  |
| ------------------------------------- | --------- | --------- | --------- | --------- |
| **RandomForestClassifier**            | 0.894     | 0.896     | 0.894     | 0.892     |
| **RandomForest (GridSearchCV)**       | 0.903     | 0.903     | 0.903     | 0.901     |
| **RandomForest (RandomizedSearchCV)** | 0.894     | 0.896     | 0.894     | 0.892     |
| **BaggingClassifier**                 | 0.894     | 0.896     | 0.894     | 0.892     |
| **KNeighborsClassifier**              | 0.885     | 0.889     | 0.885     | 0.884     |
| **KNN (GridSearchCV)**                | 0.903     | 0.903     | 0.903     | 0.901     |
| **GaussianNB**                        | 0.894     | 0.901     | 0.894     | 0.894     |
| **GaussianNB (GridSearchCV)**         | 0.894     | 0.901     | 0.894     | 0.894     |
| **XGBClassifier**                     | 0.894     | 0.896     | 0.894     | 0.892     |
| **XGB (GridSearchCV)**                | 0.894     | 0.896     | 0.894     | 0.892     |
| **MLPClassifier**                     | **0.912** | **0.911** | **0.912** | **0.910** |
| **MLP (GridSearchCV)**                | **0.912** | **0.911** | **0.912** | **0.910** |
| **VotingClassifier**                  | 0.903     | 0.903     | 0.903     | 0.901     |

## Tools & Libraries
- **Data Handling**: Pandas, NumPy
- **Machine Learning**: scikit-learn, xgboost
- **Deep Learning**: scikit-learn
- **Visualization**: Matplotlib, Seaborn
- **Evaluation**: scikit-learn
- **Encoders**: category_encoders

## Key Insights / Business Value
- Predictive models for sleep disorders can help identify at-risk individuals based on lifestyle and health factors.
- Can be integrated into healthcare systems for preventive screening.
- Highlights the importance of sleep duration and physical activity as key lifestyle indicators.

### Sample Visualizations
<img width="1386" height="453" alt="image" src="https://github.com/user-attachments/assets/1fedfab2-f8e9-4728-b72e-0da09a0ff476" />

<img width="1251" height="689" alt="image" src="https://github.com/user-attachments/assets/0632a229-bf72-48bf-b5de-54992ffe5506" />

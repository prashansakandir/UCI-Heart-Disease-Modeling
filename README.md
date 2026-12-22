UCI Heart Disease Modeling

Project Overview
Exploring and preprocessing clinical data to predict the presence of heart disease.

## Week 1: Data Fetching and Exploratory Data Analysis (EDA)

### 1. Dataset Overview

- **Dataset:** UCI Heart Disease Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **Dataset ID:** 45 (accessed using `ucimlrepo`)
- **Total observations:** 303 patients
- **Number of features:** 13
- **Target variable:** `num`

The original target variable (`num`) contains values from 0 to 4. It was converted into a binary classification target:

- `0`: No heart disease
- `1`: Presence of heart disease (original values 1–4)

### 2. Data Inspection

Missing values were identified in the following features:

| Feature | Missing values |
|---|---:|
| `ca` | 4 |
| `thal` | 2 |

These missing values will be handled during preprocessing using an imputation strategy fitted on the training data.

### 3. Exploratory Data Analysis

Four visualizations were created:

1. Heart disease class distribution
2. Age distribution
3. Chest-pain type distribution
4. Correlation heatmap

### 4. Key EDA Observations

**Observation 1: Class Distribution**

- No heart disease (class 0): 164 patients (54.1%).
- Heart disease (class 1): 139 patients (45.9%).

The dataset has a relatively balanced distribution of the two classes.

**Observation 2: Age Distribution**

Patients around 60 years of age form the most frequently represented age group in the dataset.

**Observation 3: Chest-Pain Distribution**

Chest-pain category 4 (asymptomatic) is the most frequently represented category.

**Observation 4: Correlation Analysis**

The strongest positive Pearson correlation among distinct feature pairs was observed between `oldpeak` and `slope`, with a correlation coefficient of approximately 0.58.

This indicates a moderate positive association between their encoded values. Interpretation requires caution because `slope` is a categorical variable.

### 5. Train-Test Split

The dataset was divided into training and testing sets using stratified sampling.

- Training set: 242 observations (80%)
- Testing set: 61 observations (20%)
- Random state: 42
- Stratification: `y`

The class proportions were maintained across the original, training, and testing datasets.

### 6. Preprocessing

To avoid data leakage, imputers and the scaler were fitted on the training data only, then applied to the test data.

- Median imputation for continuous features
- Mode imputation for categorical features, including `ca` and `thal`
- `StandardScaler` on `age`, `trestbps`, `chol`, `thalach` and `oldpeak`


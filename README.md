# 🏠 House Price Prediction using Regression Models

---

## 📌 Project Overview

This project focuses on building and evaluating **regression models** to predict residential house prices using the **Ames Housing Dataset**.

The workflow includes:

- Data Cleaning  
- Exploratory Data Analysis  
- Data Preprocessing  
- Model Building  
- Model Evaluation  
- Model Comparison  

---

## 🎯 Objective

The objectives of this exercise are:

- Handle missing values appropriately  
- Encode categorical variables  
- Apply feature scaling  
- Implement Linear Regression  
- Implement Ridge Regression  
- Implement Lasso Regression  
- Compare model performance  
- Interpret important features  

---

## 📊 Dataset Information

- **Total Records:** 2930  
- **Total Features:** 82  
- **Numerical Features:** 39  
- **Categorical Features:** 43  
- **Target Variable:** `SalePrice`

The dataset includes information about:

- Property size and lot area  
- Basement and garage features  
- Year built and renovation details  
- Neighborhood location  
- Overall quality and condition  
- Sale characteristics  

---

## 🧹 Data Cleaning & Preprocessing

### 1️⃣ Removed Irrelevant Columns

The following identifier columns were removed:

- `Order`  
- `PID`  

These columns do not contribute to prediction.

---

### 2️⃣ Handling Missing Values

The dataset contained missing values across multiple features.

#### ➤ Numerical Features
- Missing values were filled using **Median**
- Median was chosen because it is robust to skewness and outliers

#### ➤ Categorical Features
- Missing values were filled using **Mode**
- In some cases, missing values represented absence of a feature (e.g., no garage, no basement)

After preprocessing:

> ✅ All missing values were removed successfully.

---

### 3️⃣ Log Transformation of Target Variable

The `SalePrice` variable was positively skewed.

To improve regression performance:

```python
df["SalePrice"] = np.log(df["SalePrice"])
```

#### Why Log Transformation?

- Reduces skewness  
- Minimizes effect of extreme luxury house prices  
- Stabilizes variance  
- Improves model accuracy  
- Reduces heteroscedasticity  

---

### 4️⃣ Encoding Categorical Variables

Since regression models require numeric input, categorical variables were converted using:

```python
df = pd.get_dummies(df, drop_first=True)
```

This:

- Prevents dummy variable trap  
- Avoids multicollinearity  
- Converts categorical variables into numeric format  

---

### 5️⃣ Feature Scaling

Standardization was applied using `StandardScaler()`.

Feature scaling was necessary for:

- Ridge Regression  
- Lasso Regression  

---

## 📈 Exploratory Data Analysis (EDA)

### SalePrice Distribution

- The original distribution was right-skewed  
- Most houses were moderately priced  
- Few high-value houses created outliers  

After log transformation:

- Distribution became more balanced  
- Extreme values were compressed  

---

### Correlation Insights

Strong predictors of house price included:

- Overall Quality  
- Above Ground Living Area  
- Total Basement Area  
- Garage Area  
- Year Built  
- Neighborhood  

---

## 🤖 Models Implemented

### 1️⃣ Linear Regression

- Baseline regression model  
- Uses Ordinary Least Squares  
- Provides interpretable coefficients  

---

### 2️⃣ Ridge Regression

- Applies **L2 Regularization**  
- Shrinks coefficients  
- Reduces overfitting  
- Improves generalization  

---

### 3️⃣ Lasso Regression

- Applies **L1 Regularization**  
- Shrinks some coefficients to zero  
- Performs automatic feature selection  

---

## 📊 Model Evaluation Metrics

The models were evaluated using:

- MAE (Mean Absolute Error)  
- MSE (Mean Squared Error)  
- RMSE (Root Mean Squared Error)  
- R² Score  

### Interpretation

- Higher **R²** indicates better model fit  
- Lower **RMSE** indicates better predictive performance  

---

## 📉 Overfitting Analysis

Train and Test R² scores were compared:

- If Train R² >> Test R² → Overfitting  
- If both low → Underfitting  

Regularization helped improve generalization.

---

## 🏆 Results & Insights

- Log transformation significantly improved performance  
- Linear Regression provided strong baseline results  
- Ridge Regression improved model stability  
- Lasso performed feature selection  
- Data preprocessing had a major impact on accuracy  

---

## 📌 Conclusion

This project successfully demonstrated:

- Effective data preprocessing  
- Proper handling of missing values  
- Categorical encoding  
- Feature scaling  
- Regression model implementation  
- Model comparison and evaluation  

**Key Takeaway:**  
Data preprocessing plays a critical role in machine learning performance.

---

## 🚀 Future Improvements

- Hyperparameter tuning using GridSearchCV  
- Cross-validation  
- Polynomial feature engineering  
- Advanced models such as Random Forest and Gradient Boosting  

---

## 🧠 Learning Outcomes

Through this project, the following concepts were reinforced:

- Data cleaning  
- Missing value handling  
- Encoding categorical variables  
- Feature scaling  
- Linear regression  
- Regularization techniques  
- Model evaluation  
- Overfitting detection  

 

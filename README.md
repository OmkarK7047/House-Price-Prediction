# 🏠 House Price Prediction – End-to-End ML Deployment

A complete Machine Learning project that predicts house prices using a **tuned Random Forest Regressor** with a production-style preprocessing pipeline and Flask web interface.

##  Project Objective
To build an accurate regression model that estimates **median house value** based on geographical, demographic, and economic features, and deploy it as an interactive web application.

## 🚀 Key Highlights

- ✔ Train–Test split to avoid data leakage  
- ✔ Preprocessing with **Pipeline + ColumnTransformer**  
- ✔ Median imputation for missing values  
- ✔ One-Hot Encoding for `ocean_proximity`  
- ✔ Model comparison: Linear, Decision Tree, Random Forest  
- ✔ **Hyperparameter tuning using GridSearchCV**  
- ✔ Evaluation with RMSE, R², Cross-Validation  
- ✔ Deployment using **Flask + Joblib**



## 🧠 Machine Learning Pipeline

1. **Data Ingestion** – California Housing Dataset  
2. **Train–Test Split** – 80/20  
3. **Preprocessing**
   - Numerical: Median Imputer → StandardScaler  
   - Categorical: OneHotEncoder  
4. **Modeling**
   - Linear Regression  
   - Decision Tree  
   - **Random Forest (Final)**
5. **Hyperparameter Tuning**
6. **Evaluation**
   - RMSE  
   - R² Score  
   - 5-Fold CV  
7. **Model Serialization (Joblib)**
8. **Flask Deployment**

 📊 Final Model

**Random Forest Regressor**

- Lowest CV RMSE  
- Better generalization than Decision Tree  
- Handles non-linearity & feature interactions


## 🧪 Input Features

- Longitude  
- Latitude  
- Housing Median Age  
- Total Rooms  
- Total Bedrooms  
- Population  
- Households  
- Median Income  
- Ocean Proximity

## 📈 Evaluation Metrics

- **RMSE** – measures average prediction error  
- **R² Score** – goodness of fit  
- **Cross-Validation** – model stability

🛠 Tech Stack

- Python  
- Scikit-Learn  
- Pandas / NumPy  
- Flask  
- HTML / CSS  
- Joblib







---



# 🚖 Uber Price Prediction Using Machine Learning

A machine learning project focused on predicting Uber ride prices using historical ride data, feature engineering, and ensemble learning models.

---

# 📌 Overview

Uber uses **dynamic pricing**, where ride fares change based on multiple factors such as:

* Distance
* Weather conditions
* Time of day
* Traffic conditions
* Surge multiplier
* Cab type

This project builds and compares multiple machine learning models to accurately predict Uber ride fares using historical ride data.

---

# 🎯 Project Objective

The goal of this project is to:

* Predict Uber ride prices accurately
* Analyze factors affecting ride fares
* Compare multiple machine learning regression models
* Improve prediction performance using feature engineering techniques

---

# 📂 Dataset

Dataset Source: Kaggle Uber Ride Dataset

### Dataset Features

* Distance
* Cab Type
* Weather Conditions
* Surge Multiplier
* Pickup & Drop-off Locations
* Date & Time
* Temperature
* Humidity
* Visibility
* Precipitation

### Dataset Size

* Original Dataset: 600,000+ records
* Uber-only records after filtering: ~350,000

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# 🔍 Data Preprocessing

The dataset underwent multiple preprocessing steps:

## ✅ Data Cleaning

* Handling missing values using mean & median imputation
* Removing Lyft rides
* Outlier detection using boxplots

## ✅ Feature Engineering

* Label Encoding for categorical variables
* Min-Max Scaling
* Log Transformation for skewed price distribution

## ✅ Time-based Features

Timestamp was split into:

* Hour of Day
* Day of Week
* Month

---

# 🧠 Feature Selection Techniques

## Recursive Feature Elimination with Cross Validation (RFECV)

Used to identify the most important features affecting ride prices.

### Selected Important Features

* Distance
* Surge Multiplier
* Weather Conditions
* Cab Type
* Hour
* Month

## Principal Component Analysis (PCA)

Used for dimensionality reduction while retaining 95% variance.

---

# 🤖 Machine Learning Models Used

The following regression models were trained and evaluated:

1. Ridge Regression
2. Lasso Regression
3. Decision Tree Regressor
4. Random Forest Regressor
5. Gradient Boosting Regressor
6. XGBoost Regressor

---

# 📊 Model Performance

| Model             | R² Score | RMSE | MAE  |
| ----------------- | -------- | ---- | ---- |
| Ridge Regression  | 0.495    | 6.04 | 5.06 |
| Lasso Regression  | 0.471    | 6.18 | 4.96 |
| Decision Tree     | 0.910    | 2.54 | 1.52 |
| Random Forest     | 0.939    | 2.09 | 1.30 |
| Gradient Boosting | 0.947    | 1.94 | 1.20 |
| XGBoost           | 0.952    | 1.84 | 1.14 |

---

# 🏆 Best Model

## XGBoost Regressor

The XGBoost model achieved the best results:

* **R² Score:** 0.952
* **RMSE:** 1.84
* **MAE:** 1.14

### Why XGBoost Performed Best

* Handles non-linear relationships effectively
* Robust against outliers
* Supports regularization
* Efficient handling of missing values
* Parallel processing for faster training

---

# 📈 Key Insights

* Distance strongly affects ride fare
* Weather conditions impact demand and pricing
* Surge multiplier is one of the most important features
* Peak ride demand occurs during:

  * Office commute hours
  * Weekends
  * Rainy and cloudy weather

---

# 🚀 Future Improvements

* Integrate real-time traffic data
* Add deep learning models
* Deploy as a web application
* Real-time fare prediction API
* Improve prediction using live weather data

---

# 📁 Project Structure

```bash id="str9u1"
Uber-Price-Prediction/
│
├── uber_price_prediction.py
├── README.md
└── requirements.txt
```

---

# ▶️ Installation

Clone the repository:

```bash id="xw2j1c"
git clone https://github.com/your-username/uber-price-prediction.git
cd uber-price-prediction
```

Install dependencies:

```bash id="jc0e7n"
pip install -r requirements.txt
```

---

# ▶️ Run the Project

```bash id="8u2h3m"
python train.py
```

or open the Jupyter notebooks.

---

# 📊 Evaluation Metrics

The models were evaluated using:

* R² Score
* RMSE (Root Mean Squared Error)
* MAE (Mean Absolute Error)

---

# 📚 Research References

1. P. Cohen et al., *Using Big Data to Estimate Consumer Surplus: The Case of Uber*, NBER, 2016.

2. T. Chen and C. Guestrin, *XGBoost: A Scalable Tree Boosting System*, ACM SIGKDD, 2016.

3. L. Breiman, *Random Forests*, Machine Learning Journal, 2001.

---

# 🙌 Acknowledgements

Special thanks to:

* Kaggle for the dataset
* Open-source ML community
* Research contributors

---

# 👨‍💻 Authors

* Brinda Jadwani
* Ridhhi Patel

Dhirubhai Ambani University, Gandhinagar, India

---

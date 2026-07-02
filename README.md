# 🚗 AICTE OIBSIP Internship - Task 3

# Car Price Prediction with Machine Learning

## 📌 Project Overview

This project was completed as part of the **AICTE Oasis Infobyte (OIBSIP) Internship**.

The objective of this project is to build machine learning regression models that predict the selling price of a used car based on various features such as car age, fuel type, transmission, ownership, seller type, and kilometers driven.

---

## 🎯 Objective

- Analyze the factors affecting used car prices.
- Perform data cleaning and feature engineering.
- Build regression models to predict car selling prices.
- Compare model performance using different evaluation metrics.

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Dataset

**Dataset Name:** Car Details From CarDekho

The dataset contains information about used cars listed for sale.

### Features Used

- Name
- Year
- Selling Price
- Kilometers Driven
- Fuel Type
- Seller Type
- Transmission
- Owner

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Loaded the dataset
- Checked dataset shape
- Inspected data types
- Checked missing values
- Removed duplicate records
- Standardized categorical values
- Created a new **Car Age** feature
- Extracted **Brand** from the car name

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses and visualizations were performed:

- Selling Price Distribution
- Selling Price vs Fuel Type (Box Plot)
- Selling Price vs Car Age (Scatter Plot)
- Correlation Heatmap

---

## 🔧 Feature Engineering

Two new features were created:

- **Car Age**
  - Calculated using the manufacturing year.
- **Brand**
  - Extracted from the first word of the car name.

These engineered features help improve model performance.

---

## 🤖 Machine Learning Models

The following regression models were trained:

- Linear Regression
- Random Forest Regressor

---

## 📈 Model Evaluation

Both models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

The best-performing model was selected based on these metrics.

---

## 📉 Feature Importance

Feature importance was visualized for the **Random Forest Regressor** to identify which variables contributed the most to predicting car prices.

---

## 📁 Project Structure

```
OIBSIP-Task3-Car-Price-Prediction/
│
├── Task3_Car_Price_Prediction.ipynb
├── CAR DETAILS FROM CAR DEKHO.csv
├── README.md
├── requirements.txt
└── screenshots/
```

---

## ▶️ How to Run the Project

### 1. Clone this repository

```bash
git clone https://github.com/YourUsername/OIBSIP-Task3-Car-Price-Prediction.git
```

### 2. Install the required libraries

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open the notebook

```
Task3_Car_Price_Prediction.ipynb
```

### 5. Run all cells

The notebook performs data preprocessing, visualization, model training, evaluation, and feature importance analysis.

---

## 📷 Visualizations

The project includes the following visualizations:

- Selling Price Distribution
- Fuel Type vs Selling Price
- Selling Price vs Car Age
- Correlation Heatmap
- Model Performance Comparison
- Feature Importance Chart

---

## 📚 Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

---

## 📌 Results

- Successfully cleaned and preprocessed the dataset.
- Engineered new features to improve predictions.
- Built and compared multiple regression models.
- Evaluated model performance using MAE, RMSE, and R² Score.
- Identified the most influential features affecting used car prices.
- Random Forest Regressor achieved better predictive performance than Linear Regression on this dataset.

---

## 👩‍💻 Author

**Jasleen Kaur**

AICTE OIBSIP Internship

Task 3 – Car Price Prediction with Machine Learning

---

## ⭐ Acknowledgement

This project was completed as part of the **AICTE Oasis Infobyte (OIBSIP) Internship Program** using the **CarDekho** dataset for educational and machine learning purposes.

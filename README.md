# 🛒 Retail Demand Forecasting – Walmart M5 Dataset

## 📌 Project Overview
This project builds a demand forecasting system using the **Walmart M5 Forecasting Dataset**.  
The goal is to predict future product demand and compare multiple forecasting approaches to understand which performs best for real-world retail scenarios like inventory planning, stock-out control, and supply chain optimization.

---

## 🗂 Dataset
- Source: Kaggle — M5 Forecasting Accuracy
- Data contains daily sales for multiple Walmart stores and products
- Dataset Files Used:
  - calendar.csv
  - sales_train_validation.csv
  - sell_prices.csv

> Dataset not included in repo due to size.  
> Download from Kaggle and place inside `/data` folder.

---

## 🎯 Objectives
- Build forecasting pipeline on Walmart retail sales data  
- Implement & compare:
  - ✔ ARIMA (Classical Time-Series Model)
  - ✔ Prophet (Trend + Seasonality Model)
  - ✔ LSTM (Deep Learning Model)
- Evaluate using:
  - 📉 MAE
  - 📉 RMSE
- Demonstrate **business impact** via simulated inventory planning & stock-out reduction

---

## 🧠 Approach
1️⃣ Data Loading  
2️⃣ Select Store + Item Time-Series  
3️⃣ Build Forecasting Models  
4️⃣ Compare Metrics  
5️⃣ Visualize Forecast vs Actual  
6️⃣ Simulate Inventory Impact  

---

## 🧪 Models Implemented
### 🔹 ARIMA
Baseline classical statistical forecasting.

### 🔹 Prophet
Captures seasonality & long-term trend effectively.

### 🔹 LSTM
Neural network to learn sequential dependencies.

---

## 📊 Evaluation
Models compared using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Visual forecast comparison

A comparison dataframe is generated in the notebook.

---

## 🏦 Business Impact (Simulation)
To demonstrate real operational usefulness:
- Simulated inventory vs demand
- Estimated **reduction in stock-outs**
- Shows how better forecasting improves retail operations

Reflects real systems used by:
**Walmart, Amazon, Flipkart, Target**

---

## 📈 Visualizations
Notebook includes:
- Prophet forecast plot  
- ARIMA forecast visualization  
- Actual vs Forecast comparison chart  

---

## 🛠 Tech Stack
- Python  
- Pandas / NumPy  
- Prophet  
- Statsmodels  
- TensorFlow  
- Matplotlib  

---

## 📁 Project Structure
retail-demand-forecasting  
 ├─ data/  
 ├─ notebooks/  
 │   └─ walmart_forecasting.ipynb  
 ├─ plots/  
 ├─ results/  
 ├─ README.md  
 └─ requirements.txt  

---

## ▶ How to Run
1️⃣ Install dependencies  
pip install -r requirements.txt  

2️⃣ Place dataset files in /data  

3️⃣ Open notebook  
notebooks/walmart_forecasting.ipynb  

Run step-by-step.

---

## 👤 Author
**Aditya Shivhare**

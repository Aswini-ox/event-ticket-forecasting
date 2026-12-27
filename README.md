# 🎟️ Event Ticket Forecasting System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Forecasting-orange" />
  <img src="https://img.shields.io/badge/ARIMA-Time%20Series-green" />
  <img src="https://img.shields.io/badge/XGBoost-ML-red" />
  <img src="https://img.shields.io/badge/Prophet-Forecasting-purple" />
</p>

## 📌 Project Overview

The **Event Ticket Forecasting System** is a Python-based application designed to predict future event ticket sales using historical ticket booking data.

It applies machine learning and time-series forecasting techniques to identify sales patterns, understand demand trends, and estimate future ticket requirements.

The application helps event organizers make better decisions about ticket availability, event planning, and sales strategies.

## 🎯 Project Objectives

- Forecast future event ticket sales.
- Analyze historical booking patterns.
- Identify ticket demand trends.
- Compare multiple forecasting algorithms.
- Evaluate prediction accuracy.
- Visualize actual and predicted ticket sales.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Model evaluation |
| ARIMA | Time-series forecasting |
| XGBoost | Machine learning forecasting |
| Prophet | Time-series forecasting |
| Tkinter | Desktop GUI |

## ✨ Key Features

- **Sales Forecasting:** Predicts future event ticket sales.
- **Historical Data Analysis:** Examines previous ticket booking trends.
- **Multiple Algorithms:** Uses ARIMA, XGBoost, and Prophet.
- **Performance Evaluation:** Compares forecasting models.
- **Data Visualization:** Displays actual and predicted sales.
- **Interactive GUI:** Provides a user-friendly desktop interface.
- **Decision Support:** Helps organizers understand ticket demand.

## 🧠 Forecasting Workflow

1. Load historical event ticket sales data.
2. Clean and preprocess the dataset.
3. Explore sales trends and patterns.
4. Prepare features for forecasting.
5. Train forecasting models.
6. Generate future ticket sales predictions.
7. Evaluate model performance.
8. Visualize forecasting results.

## 📊 Model Evaluation Metrics

The forecasting models can be evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

## 🚀 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Aswini-ox/event-ticket-forecasting.git
cd event-ticket-forecasting
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**Windows:**

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python main.py
```

*Replace `main.py` with the actual entry-point filename if different.*

## 📈 Expected Outcomes

- Better understanding of event ticket sales trends.
- Forecast-based event planning.
- Comparison of forecasting approaches.
- Data-driven ticket demand analysis.

## 🔮 Future Enhancements

- Process datasets containing 115,000+ records.
- Add Linear Regression for comparison.
- Measure execution time and peak memory usage.
- Implement automated testing with Pytest.
- Integrate GitHub Actions for continuous integration.
- Add configuration management and input validation.
- Generate detailed performance reports.

## ⚖️ Design Considerations

| Model | Purpose |
|---|---|
| ARIMA | Time-series trend forecasting |
| XGBoost | Nonlinear sales prediction |
| Prophet | Trend and seasonality forecasting |

Each approach has different strengths depending on the dataset and sales patterns.

## 👩‍💻 Author

**Aswini R I**

- GitHub: [@Aswini-ox](https://github.com/Aswini-ox)
- Repository: [Event Ticket Forecasting](https://github.com/Aswini-ox/event-ticket-forecasting)

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
  <br>
  Built with Python & Machine Learning.
</p>

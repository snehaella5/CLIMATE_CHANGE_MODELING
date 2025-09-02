#  Climate Change Modelling using Machine Learning

##  Objective
This project aims to **model and predict climate change indicators** such as:
- Global Temperature Anomalies
- Atmospheric CO₂ Concentration
- Sea Level Rise

using **historical climate datasets** and **Machine Learning techniques**.

---

## 📊 Dataset Overview
- **Sources:** NASA (GISS), NOAA, IPCC Reports
- **Features Used:**
  - Temperature (Land, Ocean, Min, Max)
  - Atmospheric CO₂ (ppm, 1958–2025)
  - Global Mean Sea Level (1993–2024)
- **Labels:** Climate indicators (temperature anomaly, sea level rise, etc.)

---

##  Methodology / Workflow
1. **Understanding the Problem**
2. **Dataset Collection & Preparation**
3. **Data Exploration & Visualization** (Trends of Temperature, CO₂, Sea Level)
4. **Preprocessing & Feature Engineering**
5. **Model Training**
   - Linear Regression
   - Random Forest
   - XGBoost
   - SARIMA & LSTM (time-series)
6. **Model Evaluation** (MAE, MSE, R²)
7. **Future Projections** (Climate scenarios)
8. **Scenario Analysis** (High vs Low CO₂ emissions)

---

## 📈 Key Results
- **Temperature** shows a rising trend since 1850, accelerated after 1950.  
- **CO₂** rose from 312 ppm (1958) → 430 ppm (2025).  
- **Sea Level** rose >120 mm since 1993.  
- **Model Performance:**  
  - Linear Regression (R² = 0.999)  
  - Random Forest / XGBoost (R² ≈ 0.995)  
- Scenario analysis confirms: **high emissions = severe rise**, mitigation can reduce risks.

---

##  Tools & Libraries
- **Python, Jupyter Notebook**
- **Pandas, NumPy**
- **Matplotlib, Seaborn**
- **Scikit-learn, XGBoost**
- **SARIMA, LSTM**
- **NLTK / spaCy (NLP Analysis)**


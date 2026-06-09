# 🌫️ Predicting Urban Air Quality Index Using Machine Learning
### A Comparative Study on 12 Indian Cities (2015–2020)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=for-the-badge&logo=scikit-learn)
![pandas](https://img.shields.io/badge/pandas-Data-green?style=for-the-badge&logo=pandas)
<img width="911" height="552" alt="image" src="https://github.com/user-attachments/assets/f9c7882f-cc17-4ea1-a197-a57f756857f7" />

![Status](https://img.shields.io/badge/Status-Published-success?style=for-the-badge)
![Conference](https://img.shields.io/badge/ADG--2026-Best%20Paper-gold?style=for-the-badge)

</div>

---

## 🏆 Award

> **Winner — International Conference on AI in Digital Growth (ADG 2026)**
> **Technical Session 5: Data Analytics & AI Models**
> **12 April 2026 | Babu Banarasi Das University, Lucknow, UP, India**

---

## 👨‍💻 Author

**Rudraksh Tiwari**
B.Tech CSE (Artificial Intelligence) | 2nd Year
Babu Banarasi Das University (BBDU), School of Engineering
Lucknow, Uttar Pradesh, India

---

## 📌 Overview

Air pollution is one of the most critical public health crises in India, causing over **1.67 million deaths annually**. Despite this, most Indian cities lack real-time, affordable AQI forecasting systems.

This project builds and compares **four supervised machine learning models** to predict the **Air Quality Index (AQI)** of 12 major Indian cities using 6 years of daily pollutant data (2015–2020).

The best model — **Gradient Boosting** — achieves:
- ✅ **R² = 0.9690** on held-out test data
- ✅ **MAE = 9.94 AQI points** (average error less than 10!)
- ✅ **CV R² = 0.9678** across 5-fold cross-validation

---

## 🗂️ Repository Structure

```
aqi-prediction-ml/
│
├── data/
│   └── india_city_day_aqi.csv        # Dataset: 26,304 records, 12 cities
│
├── notebooks/
│   └── AQI_Prediction_Experiment.ipynb  # Full Jupyter notebook
│
├── src/
│   └── AQI_Experiment_Code.py        # Clean Python script (run in Colab)
│
├── figures/
│   ├── fig1_model_comparison.png     # R², RMSE, MAE bar charts
│   ├── fig2_feature_importance.png   # Random Forest feature importance
│   ├── fig3_actual_vs_predicted.png  # Scatter plots
│   ├── fig4_city_aqi.png             # City-wise average AQI
│   ├── fig5_seasonal.png             # Monthly seasonal AQI pattern
│   └── fig6_correlation.png          # Pearson correlation heatmap
│
├── paper/
│   └── Rudraksh_Tiwari_AQI_Paper_ADG2026.pdf   # Published research paper
│
├── requirements.txt                  # Python dependencies
└── README.md                         # You are here
```

---

## 📊 Dataset

| Property | Details |
|---|---|
| **Source** | CPCB India / data.gov.in / Kaggle India AQI |
| **Cities** | Delhi, Lucknow, Kanpur, Mumbai, Chennai, Kolkata, Hyderabad, Ahmedabad, Pune, Bengaluru, Patna, Varanasi |
| **Time Period** | January 2015 – December 2020 |
| **Records** | 26,304 daily records |
| **Features** | PM2.5, PM10, NO₂, SO₂, CO, O₃, NH₃, Month, City |
| **Target** | AQI (range: 10 – 396) |

---

## 🤖 Models Compared

| Model | R² (Test) | RMSE | MAE | CV R² | Rank |
|---|---|---|---|---|---|
| **Gradient Boosting** | **0.9690** | **12.55** | **9.94** | **0.9678** | 🏆 1st |
| Random Forest | 0.9646 | 13.41 | 10.61 | 0.9633 | 2nd |
| Linear Regression | 0.9572 | 14.74 | 11.72 | 0.9555 | 3rd |
| Decision Tree | 0.9460 | 16.55 | 13.07 | 0.9443 | 4th |

---

## 🔑 Key Findings

1. **Gradient Boosting** is the best model with R² = 0.9690 and MAE under 10 AQI points
2. **PM2.5** is the most important predictor (32% feature importance) — fine particles dominate India's AQI
3. **City identity** contributes 14% importance — northern cities (Delhi, Varanasi, Patna) are consistently worst
4. **Month** contributes 10% — seasonal patterns are critical, especially the winter pollution crisis
5. **December–January** sees AQI peak at 220+ across northern India due to crop burning + thermal inversions
6. **July–August** (monsoon) has the cleanest air (avg AQI ~90) — rain naturally cleans the atmosphere

---

## 📈 Results & Figures

### Model Performance Comparison
![Model Comparison](figures/fig1_model_comparison.png)

### Feature Importance (Random Forest)
![Feature Importance](figures/fig2_feature_importance.png)

### Actual vs Predicted AQI
![Actual vs Predicted](figures/fig3_actual_vs_predicted.png)

### City-wise Average AQI (2015–2020)
![City AQI](figures/fig4_city_aqi.png)

### Monthly Seasonal AQI Pattern
![Seasonal](figures/fig5_seasonal.png)

### Correlation Heatmap
![Correlation](figures/fig6_correlation.png)

---

## ⚙️ How to Run

### Option 1 — Google Colab (Easiest, Recommended)

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `data/india_city_day_aqi.csv` to the Colab session
3. Upload and open `notebooks/AQI_Prediction_Experiment.ipynb`
4. Click **Runtime → Run All**
5. All 6 figures will generate automatically ✅

### Option 2 — Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/aqi-prediction-ml.git
cd aqi-prediction-ml

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the experiment
python src/AQI_Experiment_Code.py
```

---

## 📦 Requirements

```
numpy
pandas
scikit-learn
matplotlib
seaborn
```

Install all at once:
```bash
pip install numpy pandas scikit-learn matplotlib seaborn
```

---

## 🧪 Experiment Configuration

| Parameter | Value |
|---|---|
| Train / Test Split | 80% / 20% |
| Random Seed | 42 |
| Cross-Validation | 5-Fold CV |
| RF Estimators | 150 trees |
| GB Estimators | 150 estimators |
| DT Max Depth | 10 |
| Evaluation Metrics | R², RMSE, MAE, CV R² |

---

## 🌍 Real-World Applications

- 🏙️ **Smart City Dashboards** — Real-time AQI forecasting for Indian municipal portals
- 🏥 **Hospital Alerts** — Early warnings for respiratory patients
- 🏫 **School Closure Decisions** — Automated trigger when AQI crosses 200+
- 🚗 **Odd-Even Policy Planning** — Proactive traffic restriction scheduling
- 🌾 **Farmer Advisories** — Alert stubble-burning regions before peak pollution

---

## 🔭 Future Work

- [ ] Add LSTM / Transformer models for time-series AQI forecasting
- [ ] Integrate SHAP explainability for per-prediction feature attribution
- [ ] Include satellite data (MODIS AOD) as input features
- [ ] Expand to 50+ Indian cities
- [ ] Deploy as a live AQI forecasting web API
- [ ] Bayesian hyperparameter optimization

---

## 📚 References

1. World Health Organization (2022). *Ambient Air Pollution: A Global Assessment.* WHO Press.
2. Gu, K. et al. (2018). Highly efficient picture-based prediction of PM2.5. *IEEE Trans. Industrial Electronics.*
3. Kumar, A. & Goyal, P. (2011). Forecasting of daily AQI in Delhi. *Science of the Total Environment.*
4. Sharma, E. et al. (2019). A hybrid air quality early-warning framework. *Science of the Total Environment.*
5. Breiman, L. (2001). Random Forests. *Machine Learning, 45(1).*
6. Friedman, J.H. (2001). Greedy function approximation: A gradient boosting machine. *Annals of Statistics.*
7. Central Pollution Control Board (2023). *National AQI Technical Document.* Govt. of India.
8. Masood, A. & Ahmad, K. (2021). AI techniques for air pollution forecasting. *Journal of Cleaner Production.*

---

## 🤝 Connect

If you found this useful, feel free to ⭐ star the repo and connect with me!

**Rudraksh Tiwari**
[LinkedIn] • [GitHub](https://github.com/RudrakshTiwari08) • BBDU, Lucknow

---

<div align="center">

Made with ❤️ by Rudraksh Tiwari | ADG 2026 Winner 🏆

*"Air pollution is not someone else's problem — it's everyone's data problem."*

</div>

# MScFE 622 — Stochastic Modeling

**WorldQuant University | Master of Science in Financial Engineering**

**Course:** 25/03 MScFE 622 Stochastic Modeling | **Cohort:** March 2025

---

## 📘 Course Overview

This repository contains all Group Work Projects (GWPs) for the **MScFE 622: Stochastic Modeling** course at WorldQuant University. The course covers stochastic models in finance: calibrating option-pricing models to market data, regime-switching time-series models, and reinforcement-learning methods for portfolio selection and trading.

> **Note:** The written report for Project 1 is not included — it is no longer available on the WQU platform.

---

## 🗂️ Repository Structure

```
MScFE-622-Stochastic-Modeling/
│
├── Project_1/
│   ├── SM_GWP1.ipynb
│   ├── MScFE_622_Stochastic_Modeling_GWP1_Assignment.pdf
│   └── README.md
│
├── Project_2/
│   ├── SM_GWP2.ipynb
│   ├── MScFE622_Stochastic_Modeling_GWP2_Report.pdf
│   ├── MScFE_622_Stochastic_Modeling_GWP2_Assignment.pdf
│   └── README.md
│
├── Project_3/
│   ├── SM_GWP3.ipynb
│   ├── MScFE622_Stochastic_Modeling_GWP3_Report.pdf
│   ├── MScFE_622_Stochastic_Modeling_GWP3_Assignment.pdf
│   ├── stocks_sep_oct_2008-2.csv
│   ├── stocks_data_2025.csv
│   └── README.md
│
└── README.md
```

---

## 📂 Projects

### [Project 1 — Model Calibration & Asian Option Pricing](./Project_1/)

**Topic:** Calibrating option-pricing models to market data for SM Energy and pricing an OTC Asian option.

**Key Topics:**
- Heston model calibration (Carr-Madan FFT)
- Calibration to calls and puts
- Monte Carlo pricing of an Asian call option
- Choice of maturity and model comparison

---

### [Project 2 — Regime-Switching Time-Series Models](./Project_2/)

**Topic:** Detecting and modelling regime changes from 2019 to 2022, through the COVID-19 period.

**Key Topics:**
- Financial time series from several asset classes
- Visualising regime changes
- Regime-switching model for the 10-year U.S. Treasury yield
- Interpretation for asset and risk management

---

### [Project 3 — Risk-Aware Multi-Armed Bandit Portfolio Selection](./Project_3/)

**Topic:** Applying reinforcement learning to stock selection, following Huo (2017).

**Key Topics:**
- Portfolio selection as a multi-armed bandit problem
- Upper Confidence Bound (UCB) algorithm
- Epsilon-greedy algorithm
- Comparison with an equal-weighted portfolio on 2008 and recent data

---

## 🛠️ Technologies Used

- **Python** (NumPy, pandas, SciPy, statsmodels, Matplotlib, seaborn)
- **ruptures** — change-point / regime detection
- **fredapi** — macroeconomic data
- **Jupyter / Google Colab** — interactive notebooks

---

## 👤 Author

**MD RASHEDUL ISLAM RASEL** | WorldQuant University MScFE Student

[![GitHub](https://img.shields.io/badge/GitHub-Rashed17a-181717?logo=github)](https://github.com/Rashed17a)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rashedul--islam--427813190-0077B5?logo=linkedin)](https://www.linkedin.com/in/rashedul-islam-427813190)

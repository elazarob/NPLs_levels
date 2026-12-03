# Predicting Non-Performing Loans (NPLs) in the EU Using Machine Learning & Deep Learning

## 📌 Project Overview (Abstract)

The why and wherefore of this study is motivated by the high impact on the economy as a consequence of financial crises when governments have to rescue a bank for not being able to meet their commitments. Managing high delinquency rates has become the number one concern for credit risk. Loans are prone to misreporting. This study is a criticism of misreporting as well as a call for banking sector regulators to have instruments to detect levels of noncompliance.

An investigation was carried out on secondary data from the fourth quarter of 2014 to the third quarter of 2022 of the main determinants of non-performing loans in the EU by studying macroeconomic and banking factors that will help create machine learning models to predict the delinquency in each country. The variables were found to have a statistically significant effect on the outcome. The evaluation of the prediction quality of a model has been measured through R-squared and MSE. The ANN branch of deep learning was the most efficient model with an R square of 0.97 and an MSE of 0.79; Random Forest and KNN were the best machine learning models for predicting NPL levels with an R square of 0.97 and 0.96 and an MSE of 2.53 and 3.05.

**Keywords:** non-performing loans, bailout, machine learning models, regression, random forest, KNN, ANN, deep learning, macroeconomics factors.

---

## 🎯 Background & Motivation

In credit risk management, a loan is generally classified as in default after 90 days of unpaid interest and principal. Rising non-performing loans (NPLs) affect bank profitability through loan-loss provisions and impact minimum capital requirements. Following the 2008 financial crisis, NPLs in the European Union (EU) rose sharply—peaking around 2014–2015 at over €1 trillion—before stabilizing near €636 billion at the end of 2019 alongside regulatory efforts such as Basel rules and the ECB's 2017 NPL guidance.

However, the COVID-19 pandemic (declared on March 11, 2020) and the war in Ukraine raised renewed concerns about rising default rates and highlighted why regulators need reliable instruments to monitor country-level delinquency independently and verify the accuracy of reported loan data.

---

## ❓ Research Question & Objectives

### Research Question
> Regarding the prediction of non-performing loan levels, are machine learning models capable of achieving good performance considering macroeconomic factors and consolidated financial information from banks in each EU country?

### Core Objectives
* Identify macroeconomic (e.g., GDP, unemployment rate) and banking characteristics associated with delinquency levels based on published literature and official secondary sources (such as the ECB) from Q4 2014 to Q3 2022.
* Analyze correlations among variables and evaluate the statistical significance of determinants on NPL levels.
* Implement and compare supervised machine learning and deep learning models—including linear regression, decision tree/ensemble models, k-Nearest Neighbors (KNN), and Artificial Neural Networks (ANN)—using hyperparameter tuning such as Grid Search.
* Present model prediction results interactively through a dashboard.

---

## 📊 Key Model Results

| Model | Paradigm | R² | MSE | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **ANN** | Deep Learning | `0.97` | `0.79` | Strongest overall efficiency and lowest MSE |
| **Random Forest** | Machine Learning | `0.97` | `2.53` | Top tree-based / ensemble ML model for NPL prediction |
| **KNN** | Machine Learning | `0.96` | `3.05` | Strong non-parametric ML baseline |

---

## 🗂️ Repository Structure

> *Update the folder and file names below to match your actual repository.*

```text
├── data/                  # Raw and processed datasets (if shareable)
├── notebooks/ or src/      # Python scripts/notebooks for cleaning, EDA, tuning, and modeling
├── dashboard/             # Dashboard files or screenshots (if included)
├── results/               # Evaluation metrics, error comparisons, and plots
├── requirements.txt       # Python dependencies
└── README.md

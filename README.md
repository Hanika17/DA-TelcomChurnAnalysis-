# Telecom Customer Churn Prediction Model

A machine learning project to predict customer churn and identify key drivers for a telecom company. This analysis combines exploratory data analysis with predictive modeling to provide actionable business insights.

## 📊 Project Overview

**Objective:** Build a predictive model to identify customers at risk of churning and understand what factors drive churn decisions.

**Dataset:** 7,043 telecom customers with 21 features including demographics, service subscriptions, billing information, and churn status.

**Key Metric:** 26.54% overall churn rate

**Final Model:** Logistic Regression with 80.7% accuracy and 0.8416 AUC-ROC score

## 🎯 Key Insights

### Top Churn Drivers
1. **Contract Type** — Month-to-month customers churn at 42.71% vs 2.83% for 2-year contracts (15x difference!)
2. **Internet Service** — Fiber optic users have 41.89% churn vs 18.96% for DSL
3. **Tenure** — Churned customers average 18 months; retained customers average 37.6 months
4. **Monthly Charges** — Higher charges without protective services increases churn risk
5. **Protective Services** — Tech support, online security, and device protection reduce churn significantly

### High-Impact Recommendations
- **Migrate month-to-month contracts:** Target with 15-20% discount to 1-year plans (potential 5-7pp churn reduction)
- **Fiber service quality:** Investigate and improve service; bundle with security packages
- **Early engagement:** Intensive touchpoints in first 6 months (highest risk period)
- **Service bundling:** Package online security + tech support + device protection at 25% discount

## 📊 Results Summary

### Model Comparison

| Metric | Logistic Regression | Decision Tree |
|--------|---------------------|---------------|
| Test Accuracy | **80.7%** | 76.2% |
| AUC-ROC | **0.8416** | 0.7810 |
| Precision (Churn) | **66%** | 55% |
| Recall (Churn) | **57%** | 54% |

**Winner:** Logistic Regression (better performance + better calibration for probability estimates)

### Feature Importance (Decision Tree)
1. **Tenure** (30.6%) — How long customer has been with company
2. **Fiber Optic Internet** (23.0%) — Service type is critical
3. **Total Charges** (13.6%) — Cumulative lifetime value
4. **Monthly Charges** (10.7%) — Monthly spend
5. **Electronic Check Payment** (2.7%) — Payment method

### Logistic Regression Coefficients
- **Negative (reduce churn):** Tenure (-1.22), 2-year contract (-0.59), Online Security (-0.12)
- **Positive (increase churn):** Fiber optic (+0.78), Month-to-month contract (+0.75), High total charges (+0.50)

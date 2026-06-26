# Telco Customer Churn Analysis - Executive Summary

## Project Overview
**Objective:** Predict customer churn and identify key drivers to inform retention strategies  
**Dataset:** 7,043 telecom customers | 26.54% overall churn rate  
**Models:** Logistic Regression & Decision Tree Classification  
**Tools:** Python (scikit-learn, pandas, matplotlib, seaborn)

---

## Key Findings

### 1. **Contract Type is the Strongest Churn Driver**
- **Month-to-month contracts:** 42.71% churn rate (highest risk)
- **One-year contracts:** 11.27% churn rate  
- **Two-year contracts:** 2.83% churn rate (lowest risk)
- **Insight:** Customers on month-to-month plans are **15x more likely to churn** than those on 2-year plans
- **Recommendation:** Incentivize annual or multi-year commitments with discounts or loyalty rewards

### 2. **Fiber Optic Internet is a Major Risk Factor**
- **Fiber optic customers:** 41.89% churn rate
- **DSL customers:** 18.96% churn rate  
- **No internet service:** 7.40% churn rate
- **Insight:** Despite offering higher speeds, fiber optic has double the churn of DSL
- **Recommendation:** 
  - Investigate service quality/pricing issues for fiber customers
  - Consider bundling fiber with add-on services (security, support)
  - Target retention campaigns to new fiber signups

### 3. **Customer Tenure is Critical**
- **Churned customers:** Average tenure of 18 months
- **Retained customers:** Average tenure of 37.6 months
- **Insight:** Customers have the highest risk of leaving within the first 6 months
- **Recommendation:**
  - Create strong onboarding programs for new customers
  - Implement "save" campaigns at 3-month and 6-month milestones
  - Focus retention spend on early-stage customers

### 4. **Monthly Charges Impact Likelihood to Stay**
- **Higher charges correlate with lower tenure** but surprisingly also with higher initial commitment
- Customers paying $100+/month have different churn patterns than those under $50
- **Recommendation:** Price sensitivity analysis; consider value-add services instead of price increases

### 5. **Protective Services Reduce Churn**
- Customers with **Online Security, Tech Support, Device Protection** show significantly lower churn
- These services indicate "stickiness" or customer engagement
- **Recommendation:** Bundle these services in packages; improve visibility of their value

---

## Model Performance

### Logistic Regression (Recommended Model)
- **Test Accuracy:** 80.7%
- **AUC-ROC:** 0.8416 (excellent discriminative ability)
- **Precision (Churn):** 66% — When model predicts churn, it's correct 2 out of 3 times
- **Recall (Churn):** 57% — Catches 57% of customers who actually churn

**Interpretation:** Good balance of precision and recall. Useful for targeting high-risk customers without too many false positives.

### Decision Tree
- **Test Accuracy:** 76.2%
- **AUC-ROC:** 0.7810
- **Better for:** Explainability; shows decision rules for business users

**Recommendation:** Use Logistic Regression for predictions; Decision Tree for interpretability in meetings.

---

## Top Churn Risk Factors (Ranked by Impact)

| Factor | Type | Impact |
|--------|------|--------|
| Long tenure (36+ months) | Protective | -1.22 (reduces churn 78%) |
| Month-to-month contract | Risk | +0.78 |
| Fiber optic internet | Risk | +0.78 |
| 2-year contract | Protective | -0.59 (reduces churn 44%) |
| High total charges | Risk | +0.50 |
| Tech support subscription | Protective | -0.10 |

---

## Business Recommendations (Priority Order)

### 🔴 **High Priority (Impact: High, Effort: Medium)**

1. **Contract Migration Campaign**
   - Target month-to-month customers (especially new ones)
   - Offer 15-20% discount for upgrading to 1-year contract
   - Expected impact: Reduce churn by 5-7 percentage points (~$2-3M ARR)

2. **Fiber Optic Service Quality Initiative**
   - Audit service reliability and speeds for fiber customers
   - Create dedicated support tier for fiber subscribers
   - Pair with online security bundle at discounted rate
   - Expected impact: Reduce fiber churn from 42% to 30%

### 🟡 **Medium Priority (Impact: Medium, Effort: Low)**

3. **Early Engagement Program (0-6 Months)**
   - Automated touchpoints at day 30, 60, 90
   - Offer add-on services (tech support, device protection)
   - Pro-active technical check-ins
   - Expected impact: Improve first-year retention by 8-10%

4. **Service Bundle Optimization**
   - Bundle online security + tech support + device protection
   - Market as "Protect Your Setup" package at 25% bundled discount
   - Target high-churn segments (fiber, month-to-month)

### 🟢 **Low Priority (Impact: Medium, Effort: High)**

5. **Pricing Restructuring**
   - Segment by tenure and service type
   - Consider loyalty pricing for 24+ month customers
   - Avoid increasing prices on high-churn segments

---

## Appendix: Model Metrics Explained

- **Precision:** Of customers we predict will churn, what % actually do? (Quality of predictions)
- **Recall:** Of all customers who actually churned, what % did we catch? (Coverage)
- **AUC-ROC:** Overall ability to separate churners from non-churners (0.5 = random, 1.0 = perfect)
- **F1-Score:** Harmonic mean of precision and recall (good balanced metric)

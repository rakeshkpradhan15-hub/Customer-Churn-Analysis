# Customer Churn Analysis Using Python

## Project Overview

This project focuses on analyzing customer churn behavior using Exploratory Data Analysis (EDA) techniques in Python. The objective of this analysis is to identify the major factors responsible for customer churn and provide business-driven recommendations to improve customer retention.

The project uses data cleaning, KPI analysis, and visual analytics to discover hidden patterns in customer behavior, contract preferences, service usage, and payment methods.

---

# Business Problem

Customer churn is one of the biggest challenges faced by subscription-based businesses such as telecom, internet service providers, SaaS companies, and banking sectors.

When customers leave:

- Revenue decreases
- Customer acquisition costs increase
- Customer lifetime value decreases
- Business growth slows down

The main objective of this project is to answer:

> Why are customers leaving and how can churn be reduced?

This analysis helps identify:

- High-risk customer groups
- Weak business areas
- Services affecting retention
- Customer behavior patterns
- Revenue impact of churn

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# Dataset Information

The dataset contains customer-related information such as:

- Demographics
- Tenure
- Contract Type
- Payment Method
- Internet Services
- Support Services
- Monthly Charges
- Churn Status

### Total Records Analyzed

```text
7043 Customers
```

---

# Data Cleaning & Preprocessing

The following preprocessing steps were performed:

## 1. Handled Missing Values

The `TotalCharges` column contained blank values which were cleaned and converted into float datatype.

## 2. Duplicate Record Validation

Duplicate customer records were checked to ensure data integrity.

## 3. Data Type Conversion

Necessary datatype conversions were performed for accurate analysis.

## 4. Improved Readability

SeniorCitizen values:

```text
0 → No
1 → Yes
```

were converted for better business understanding and visualization clarity.

---

# KPI Metrics Analysis

| KPI | Value |
|---|---|
| Total Customers | 7043 |
| Total Churned Customers | 1869 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |
| Average Monthly Charges | 64.76 |
| Average Customer Tenure | 32.37 Months |
| New Customer Churn Rate | 58.35% |
| Senior Citizen Churn Rate | 41.68% |
| Revenue Lost Due to Churn | 139130.85 |

---

# Key Business Insights

## 1. High Overall Customer Churn

The company is losing:

```text
1 out of every 4 customers
```

with an overall churn rate of:

```text
26.54%
```

This indicates a serious customer retention issue affecting long-term business growth.

---

## 2. New Customers Churn the Most

The analysis found that:

```text
58.35%
```

of new customers churn within the first 2 months.

### Business Meaning

This indicates:

- Poor onboarding experience
- Weak customer engagement
- Lack of early customer support
- Unmet service expectations

---

## 3. Month-to-Month Contracts Have Highest Churn

| Contract Type | Churn Rate |
|---|---|
| Month-to-Month | 42.70% |
| One Year | 11.26% |
| Two Year | 2.83% |

### Major Insight

Customers with long-term contracts are significantly more loyal, while month-to-month customers are the highest-risk segment.

---

## 4. Senior Citizens Show Higher Churn

Senior citizen churn rate:

```text
41.68%
```

### Possible Reasons

- Pricing sensitivity
- Difficulty adapting to services
- Poor customer support experience

---

## 5. Fiber Optic Customers Show Higher Churn

Fiber optic customers churn more despite being premium users.

### Possible Reasons

- High expectations
- Pricing dissatisfaction
- Service quality issues

---

## 6. Tech Support and Security Services Reduce Churn

Customers using:

- Tech Support
- Online Security
- Device Protection

show significantly lower churn behavior.

### Business Meaning

Support quality and value-added services strongly improve customer retention.

---

## 7. Electronic Check Users Have Higher Churn

Customers using electronic check payment methods show higher churn rates.

### Possible Reasons

- Lower customer engagement
- Payment inconvenience
- Short-term customer behavior

---

# Business Recommendations

## 1. Improve Customer Onboarding

### Problem

New customer churn rate is extremely high at:

```text
58.35%
```

### Recommended Actions

- Welcome onboarding sessions
- Early customer engagement
- Tutorial guidance
- First-month support follow-ups
- Customer satisfaction surveys

### Expected Business Improvement

| Metric | Expected Improvement |
|---|---|
| New Customer Churn Reduction | 10% – 15% |
| Customer Retention Improvement | 8% – 12% |

---

## 2. Promote Long-Term Contracts

### Problem

Month-to-month customers show:

```text
42.70% churn rate
```

### Recommended Actions

- Annual plan discounts
- Loyalty rewards
- Contract renewal benefits
- Bundle offers

### Expected Business Improvement

| Metric | Expected Improvement |
|---|---|
| Churn Reduction | 15% – 20% |
| Long-Term Customer Retention | 12% – 18% |

---

## 3. Improve Tech Support Services

### Problem

Customers without support services churn more frequently.

### Recommended Actions

- Faster issue resolution
- 24/7 support services
- Dedicated support teams
- Free support trials

### Expected Business Improvement

| Metric | Expected Improvement |
|---|---|
| Customer Satisfaction | 10% – 15% |
| Retention Improvement | 8% – 12% |

---

## 4. Create Senior Citizen Retention Programs

### Problem

Senior citizens show:

```text
41.68% churn rate
```

### Recommended Actions

- Simplified service plans
- Priority support
- Personalized assistance
- Easier user interfaces

### Expected Business Improvement

| Metric | Expected Improvement |
|---|---|
| Senior Customer Churn Reduction | 8% – 10% |
| Customer Satisfaction Improvement | 10% – 14% |

---

## 5. Improve Fiber Optic Customer Experience

### Problem

Premium fiber users still show high churn.

### Recommended Actions

- Improve internet stability
- Faster issue handling
- Better service consistency
- Premium customer support

### Expected Business Improvement

| Metric | Expected Improvement |
|---|---|
| Customer Satisfaction | 10% – 18% |
| Churn Reduction | 8% – 12% |

---

# Expected Overall Business Impact

If the company successfully implements these recommendations, the expected improvements are:

| Business Area | Expected Improvement |
|---|---|
| Overall Churn Reduction | 15% – 25% |
| Customer Retention Increase | 10% – 20% |
| Revenue Recovery | Significant Improvement |
| Customer Satisfaction | Higher Loyalty & Engagement |
| Long-Term Customer Growth | Stronger Retention Performance |

---

# Project Conclusion

This analysis successfully identified the major factors affecting customer churn.

The project revealed that churn is strongly influenced by:

- Customer tenure
- Contract type
- Support services
- Internet service quality
- Payment behavior

The analysis also discovered that:

- New customers are highly vulnerable to churn
- Month-to-month users are the highest-risk customer segment
- Customers using support and protection services are more loyal

By implementing better onboarding systems, improving customer support quality, and promoting long-term contracts, the company can significantly reduce churn and improve long-term revenue stability.

---

# Future Improvements

This project can be further enhanced by adding:

- Power BI Dashboard
- SQL Business Analysis
- Machine Learning Churn Prediction Model
- Feature Importance Analysis
- Advanced KPI Dashboard
- Interactive Visualizations

---

# Author

Rakesh Kumar

Aspiring Data Analyst | Python | SQL | Power BI | Machine Learning
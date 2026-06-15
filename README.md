# ✈️ British Airways Customer Booking Prediction

## Project Overview

Airlines invest heavily in marketing campaigns to attract potential customers to their booking platforms. However, not every visitor who begins the booking process ultimately completes a reservation.

This project analyzes customer booking behavior for British Airways to identify the factors that influence booking completion and to develop predictive models capable of estimating the likelihood that a customer will finalize a booking.

The analysis combines exploratory data analysis, statistical testing, customer segmentation, and machine learning techniques to uncover actionable insights that can improve conversion rates and support more efficient marketing strategies.

---

## Business Problem

Customer acquisition is expensive, making it critical for airlines to maximize conversion rates among prospective travelers.

British Airways seeks to understand:

* Which customer characteristics influence booking completion?
* Which markets generate the highest conversion rates?
* How does booking lead time affect customer behavior?
* Can customer behavior be used to predict booking completion?
* How can marketing resources be allocated more efficiently?

The goal is to identify the factors associated with successful bookings and develop predictive tools that support customer targeting and revenue growth.

---

## Dataset

The dataset contains historical customer booking information including:

* Booking Origin
* Purchase Lead Time
* Flight Duration
* Trip Type
* Sales Channel
* Flight Preferences
* Additional Services Purchased
* Customer Booking Outcome

Target Variable:

* Booking Completion (Yes / No)

---

## Project Objectives

This analysis aims to answer the following questions:

1. Which customer characteristics are associated with completed bookings?

2. How does booking lead time influence conversion rates?

3. Which booking channels perform best?

4. Do customer preferences affect booking behavior?

5. Can machine learning models accurately predict booking completion?

---

## Business Value 
This project demonstrates how predictive analytics can help airlines identify customers most likely to complete bookings, improve marketing efficiency, and increase conversion rates through data-driven decision making.

---

## Tools & Technologies

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Statsmodels

### Analytical Techniques

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Logistic Regression
* Decision Trees
* Classification Modeling
* Business Intelligence Reporting

---

## Data Preparation

Several preprocessing steps were performed before analysis:

* Missing value assessment
* Duplicate record validation
* Outlier detection
* Categorical variable encoding
* Feature engineering
* Data normalization where appropriate
* Train-test dataset preparation

These steps ensured the data was suitable for statistical analysis and predictive modeling.

---

## Exploratory Data Analysis

EDA focused on understanding customer behavior patterns and booking characteristics.

Areas investigated included:

* Booking completion rates
* Customer origin markets
* Purchase lead times
* Sales channels
* Trip types
* Ancillary service purchases
* Customer preference trends

Visualizations were used to identify behavioral patterns and potential predictors of booking completion.

---

## Statistical Analysis

### Logistic Regression

A logistic regression model was developed to identify variables significantly associated with booking completion.

The model provided interpretable estimates of how individual customer characteristics influence the probability of completing a booking.

### Classification Modeling

Additional machine learning models were developed to improve predictive performance and compare results against the baseline logistic regression model.

Models evaluated included:

* Logistic Regression
* Decision Tree Classifier

Performance was assessed using classification metrics including accuracy, precision, recall, and ROC-AUC where applicable.

---

## Key Findings

### Booking Lead Time Influences Conversion

Customer behavior varied significantly depending on how far in advance travel was planned.

Lead time emerged as an important predictor of booking completion.

---

### Customer Origin Matters

Booking completion rates differed across geographic markets, suggesting that customer behavior is influenced by local market characteristics.

---

### Booking Channels Perform Differently

Certain sales channels demonstrated stronger conversion performance than others.

This indicates opportunities for more targeted marketing investments.

---

### Customer Preferences Provide Predictive Value

Several booking preference variables contributed meaningful information for predicting conversion likelihood.

These features improved model performance and customer segmentation efforts.

---

### Predictive Models Can Support Marketing Decisions

Machine learning models successfully identified patterns associated with booking completion and can be used to prioritize high-probability customers.

---

## Business Recommendations

### 1. Optimize Marketing by Market

Tailor promotional strategies to geographic regions based on observed booking behavior and conversion performance.

### 2. Improve Customer Journey Timing

Adjust communication strategies based on booking lead time patterns to engage customers at the most effective moments.

### 3. Focus on High-Performing Channels

Allocate greater marketing investment toward channels with stronger conversion performance.

### 4. Personalize Customer Offers

Use customer preferences and historical behavior to create more targeted offers that increase booking likelihood.

### 5. Prioritize High-Probability Customers

Use predictive scoring models to identify customers most likely to complete bookings and focus marketing resources accordingly.

---

## Project Structure

```text
British_Airways_Booking_Prediction/
│
├── data/
│   ├── raw_data.csv
│   └── cleaned.csv
│
|
│── EDA.ipynb
│
├── images/
│   ├── booking_completion.png
│   ├── lead_time_analysis.png
│   ├── customer_origin.png
│   ├── feature_importance.png
│   └── model_performance.png
│
├── presentation/
│   └── project_summary.pdf
│
└── README.md
```

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* Classification Modeling
* Logistic Regression
* Decision Trees
* Business Intelligence
* Data Visualization
* Customer Analytics
* Insight Communication

---

## Author

**David Ogu**

Data Analyst | Statistical Modeling | Machine Learning | Business Intelligence

GitHub: [Your GitHub Profile]

LinkedIn: [Your LinkedIn Profile]

---

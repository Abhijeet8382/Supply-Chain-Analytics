# 📦 Supply Chain Analytics & Delivery Risk Prediction Using Machine Learning

# 📌 Project Overview

Efficient supply chain management is essential for reducing delivery delays, improving customer satisfaction, and maximizing profitability.

This project performs an end-to-end analysis of a global e-commerce supply chain dataset using **Python, Machine Learning, and Power BI**. The analysis identifies operational bottlenecks responsible for delayed deliveries and develops a predictive model capable of identifying high-risk orders before shipment.

The project combines data cleaning, exploratory data analysis, feature engineering, predictive modeling, and business intelligence dashboards to provide actionable insights for supply chain optimization.

---

# 🎯 Business Problem

A global e-commerce company experiences frequent delivery delays across multiple regions and shipping modes.
Actual shipping times frequently deviate from scheduled delivery windows, creating eroded customer trust, reduced order profitability, and an inability to make reliable commitments to buyers at point of purchase.

## Analytical Objectives

- Understand the current state of delivery performance across all dimensions (region, mode, time, segment)
- Quantify the financial impact of delays on order profitability
- Identify the primary operational bottlenecks driving late deliveries
- Build a predictive model to flag high-risk orders before they are shipped
- Deliver actionable recommendations to improve on-time delivery and profitability

The objective of this project is to transform raw operational data into actionable insights and build a machine learning solution capable of predicting delivery delays before they occur. This aligns with the business objectives outlined in the project report. 

---

# 📊 Dataset

The project uses a global e-commerce supply chain dataset containing:

- **172,765 Orders**
- Multiple international markets
- Customer information
- Product categories
- Shipping information
- Order status
- Delivery dates
- Profit information

The dataset spans approximately three years of operational data and was prepared for both business analytics and machine learning. 

---

# 🎯 Project Objectives

The project focuses on answering the following business questions:

- What is the current delivery performance?
- How much profit is affected by delivery delays?
- Which operational areas contribute most to delays?
- Which regions and shipping modes perform poorly?
- How do delays vary across time?
- Can machine learning identify high-risk deliveries before shipment?
- How can business teams reduce future delivery delays?

---

# 🛠️ Technologies Used

| Category | Tools |
|-----------|----------------|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Class Balancing | SMOTE |
| Dashboard | Power BI |
| Data Modeling | DAX |
| Development Environment | Jupyter Notebook |

---

# 🔄 Project Workflow

```

Raw Dataset
↓
Data Cleaning
↓
Exploratory Data Analysis
↓
Feature Engineering
↓
Machine Learning
↓
Prediction Results
↓
Power BI Dashboard
↓
Business Insights & Recommendations


---

# 🧹 Data Cleaning

Several preprocessing steps were performed before analysis.

### Data Cleaning Tasks

- Removed duplicate records
- Handled missing values
- Converted date columns into datetime format
- Corrected inconsistent data types
- Standardized categorical variables
- Removed invalid observations
- Prepared clean dataset for analysis

A high-quality dataset was essential to ensure reliable analytical insights and improve machine learning performance.

---

# 📈 Exploratory Data Analysis (EDA)

The project explores supply chain performance from multiple business perspectives.

### Analysis Performed

- Order Distribution
- Delivery Delay Analysis
- Profitability Analysis
- Delay Distribution
- Shipping Mode Performance
- Regional Performance
- Bottleneck Detection
- Root Cause Analysis
- Monthly Delay Trends
- Weekday Delay Trends
- Hourly Delay Trends

The findings from these analyses provide a comprehensive understanding of the operational challenges affecting delivery performance.


---

# ⚙️ Feature Engineering

To improve predictive performance, several business-oriented features were engineered from the original dataset.

### Engineered Features

- **Delay (Days)** – Difference between actual and scheduled delivery dates.
- **Is_Delayed** – Binary indicator identifying delayed orders.
- **Order Processing Time** – Time between order placement and shipment.
- **Order Month** – Captures seasonal delivery trends.
- **Order Day** – Used to analyze weekday delivery patterns.
- **Order Hour** – Helps identify peak operational hours.

These features provide additional business context and significantly improve the model's ability to distinguish between on-time and delayed deliveries.

---

# 🤖 Machine Learning

A supervised machine learning model was developed to predict whether an order would be delivered late before shipment.

## Objective

Predict delivery status using operational order information and classify each order as:

- ✅ On-Time Delivery
- ❌ Delayed Delivery

---

## Model Pipeline

The machine learning workflow consists of:

- Frequency Encoding for categorical variables
- Train-Test Split
- SMOTE (Synthetic Minority Oversampling Technique) to handle class imbalance
- Random Forest Classifier
- Model Evaluation
- Probability Prediction
- Risk Classification

---

## 📊 Model Performance

| Metric | Score |
|---------|------:|
| Accuracy | **74%** |
| Precision | **79%** |
| Recall | **75%** |

The Random Forest model demonstrates strong predictive capability for identifying delayed deliveries and provides a solid foundation for proactive supply chain monitoring. This is consistent with the evaluation presented in the project report. 

---

# 🚨 Delivery Risk Prediction

Instead of predicting only whether an order will be delayed, the model estimates the **probability of delay** for every order.

Based on this probability, orders are categorized into three business-friendly risk levels:

| Risk Level | Description |
|------------|-------------|
| 🟢 Low Risk | Low likelihood of delivery delay |
| 🟡 Medium Risk | Moderate likelihood of delay |
| 🔴 High Risk | High likelihood of delivery delay |

This enables operations teams to identify critical shipments before dispatch and take preventive actions.

---

# 📊 Power BI Dashboards

The analytical results were transformed into interactive Power BI dashboards for business users.

---

# 📈 Dashboard 1 – Supply Chain Analytics

This dashboard provides an overview of supply chain performance through key operational and financial metrics.

## Key Performance Indicators

- Total Orders
- Total Profit
- Late Deliveries
- On-Time Deliveries
- Late Delivery Rate
- On-Time Delivery Rate
- Average Delay (Days)
- Profit at Risk

### Visualizations

- Delay Distribution
- Profitability Analysis
- Region-wise Delay Analysis
- Shipping Mode Performance
- Monthly Delivery Trends
- Weekday Delivery Trends
- Hourly Delivery Trends

---

# 📷 Dashboard Preview

![Supply Chain Analytics Dashboard](Dashboard%20Images/Summary_Dashboard.png)

---

# 🤖 Dashboard 2 – Delivery Risk Prediction

The second dashboard focuses on machine learning predictions and delivery risk monitoring.

## Key Performance Indicators

- Predicted Delayed Orders
- Predicted On-Time Orders
- High Risk Orders
- Medium Risk Orders
- Low Risk Orders
- Average Delay Probability

### Visualizations

- Delivery Risk Distribution
- Top Regions by Predicted Delayed Orders
- Shipping Mode Risk Analysis
- Average Delay Probability by Risk Level
- High-Risk Orders Table

---

# 📷 Dashboard Preview

![Delivery Risk Prediction Dashboard](Dashboard%20Images/Delivery_Risk_Prediction.png)

---

# 💡 Key Business Insights

The analysis uncovered several important operational insights:

- More than half of all orders are delivered late, indicating a systemic supply chain challenge.
- Delayed deliveries place a significant portion of profit at risk.
- Shipping mode has the strongest influence on delivery performance.
- Delivery delays are consistently observed across multiple regions, suggesting organization-wide operational issues rather than isolated geographic problems.
- Seasonal peaks contribute to increased delivery delays, emphasizing the need for better capacity planning.
- The Random Forest model can identify high-risk deliveries before shipment, enabling proactive operational interventions.

These findings align with the business analysis and conclusions documented throughout the project report.
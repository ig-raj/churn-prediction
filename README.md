# Customer Churn Risk & Retention System

This project implements a **production-ready customer churn prediction and targeting system** built using machine learning. The system predicts churn probability at the customer level, segments customers into meaningful risk buckets, and maps each segment to clear retention actions that businesses can directly operationalize.

Built as part of the **Zerve AI Hackathon**.

---

## Business Problem

Customer churn directly impacts revenue, growth, and lifetime value. Traditional churn models often stop at prediction and fail to translate insights into action. Businesses need a system that not only predicts churn but also **prioritizes customers and recommends what to do next**.

This project addresses that gap by combining predictive modeling with **actionable customer targeting**.

---

## What This System Does

* Predicts **customer-level churn probability**
* Segments customers into risk buckets:

  * Low Risk (< 30%)
  * Moderate Risk (30–50%)
  * High Risk (50–75%)
  * Very High Risk (≥ 75%)
* Generates **customer lists** ready for CRM, API, or batch workflows
* Produces structured **JSON outputs** for deployment

---

## Dataset

* **IBM Telco Customer Churn Dataset**
* Contains customer demographics, service usage, billing details, and churn labels
* Dataset source:
  [https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

---

## Technical Approach

* Data preprocessing:

  * Missing value handling
  * One-hot encoding of categorical features
  * Feature scaling
* Model:

  * Gradient Boosting Classifier
* Validation:

  * Holdout test set
  * Accuracy and ROC-AUC evaluation
* Explainability:

  * Global feature importance for transparency
  * *Per-customer explanations can be added using SHAP in future work*

---

## Model Performance (Test Set)

* **Accuracy:** ~0.79
* **ROC-AUC:** ~0.83

The model demonstrates strong separation between low-risk and high-risk customers, enabling reliable prioritization for retention efforts.

---

## Actionable Outputs

* Complete customer lists for **each risk bucket**
* Focused actionable list for:

  * Moderate Risk
  * High Risk
  * Very High Risk
* Separate full list of **Very High Risk customers** for immediate intervention
* JSON-formatted outputs suitable for:

  * APIs
  * Scheduled batch jobs
  * CRM / retention systems

---

## Why This Project Is Unique

This is not just a churn prediction model.

* Converts predictions into **business decisions**
* Enables **targeted and cost-efficient retention strategies**
* Designed for **deployment and real-world usage**
* Produces outputs that teams can act on immediately

---

## Future Enhancements

* SHAP-based per-customer explanations
* Cost-sensitive optimization of retention actions
* Real-time API deployment with monitoring
* A/B testing of retention strategies

---

## Project Status

✅ Model trained
✅ Validated on test data
✅ Customer-level targeting implemented
✅ Production-ready outputs generated

---

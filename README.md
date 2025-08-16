# Telco Customer Churn Prediction Project

## **Overview**

This project focuses on building a machine learning model to predict customer churn for a telecommunications company. The goal is to identify customers at risk of leaving the company so that proactive measures can be taken to retain them.

## **Methodology**

The project followed a standard data science pipeline:

1. **Data Loading and Cleaning:** The raw dataset was loaded, and initial cleaning and preparation steps were performed.

2. **Data Preprocessing:** Categorical features were converted into numerical formats using one-hot encoding, and numerical features were standardized.

3. **Model Building and Training:** A Random Forest Classifier model was selected and trained on the preprocessed data.

4. **Addressing Class Imbalance:** The dataset was found to have a significant class imbalance (more "no churn" customers than "churn" customers). The **SMOTE** (Synthetic Minority Over-sampling Technique) method was used to balance the training data, which significantly improved the model's ability to identify churn cases.

5. **Model Evaluation:** Key performance metrics (Accuracy, Precision, Recall, F1-Score) were calculated, and a Confusion Matrix was used to visualize the model's performance.

6. **Feature Importance Analysis:** The trained model was analyzed to determine which features were most influential in predicting customer churn.

## **Key Findings**

### **Model Performance**

The use of SMOTE successfully improved the model's ability to detect churn customers.

| Metric | Before SMOTE | After SMOTE | 
 | ----- | ----- | ----- | 
| Accuracy | 78.54% | 77.47% | 
| Precision | 61.92% | 57.25% | 
| **Recall** | **50.00%** | **60.16%** | 
| **F1-Score** | **55.33%** | **58.67%** | 

The **Recall** score, which is critical for this business problem, increased from **50% to 60.16%**. This indicates the model is now better at capturing customers who are actually at risk of churning.

### **Top 5 Most Important Features**

The feature importance analysis revealed the following as the most influential factors for predicting customer churn:

1. **TotalCharges:** The total amount paid by the customer.

2. **tenure:** The duration a customer has been with the company.

3. **MonthlyCharges:** The amount billed to the customer monthly.

4. **PaymentMethod_Electronic check:** Customers using electronic checks as their payment method.

5. **InternetService_Fiber optic:** Customers with fiber optic internet service.

## **Business Insights & Recommendations**

Based on the analysis, a business could focus on the following strategies to reduce churn:

* **Offer incentives to long-term customers with high total charges** to reinforce their loyalty.

* **Investigate and improve the experience for customers using electronic checks**, as they are a high-risk group.

* **Enhance the quality of fiber optic services** to meet the expectations of these customers, who are also at a higher risk of churning.

* **Promote long-term contracts** (e.g., two-year plans) to increase customer retention.

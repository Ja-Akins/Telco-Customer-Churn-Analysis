# 📞 Telco Customer Churn Analysis
### reducing revenue loss through data-driven retention strategies

![Dashboard Preview](dashboard/dashboard_screenshot_full.png)

## 📄 Executive Summary
* **Goal:** Identify key drivers of customer churn and recommend strategies to reduce the current **26.5% churn rate**.
* **Impact:** The analysis identified **~$139,000 in monthly recurring revenue (MRR)** currently at risk.
* **Key Result:** Discovered that **Month-to-Month contracts** and **New Customers (< 5 months tenure)** are the primary risk groups. Proposed a "90-Day Onboarding" strategy estimated to save significantly on acquisition costs.

---

## 💼 Business Problem
"Global Telecom" (fictional) is facing high customer attrition. The specific business questions addressed in this analysis were:
1.  **Magnitude:** How much revenue is being lost to churn monthly?
2.  **Segmentation:** Which customer demographics or behaviors are most risky?
3.  **Product:** Are specific internet services (Fiber vs. DSL) causing dissatisfaction?

## 🛠️ Methodology
**Tools Used:** Python (Pandas), Power BI, DAX.

### 1. Data Cleaning (Python)
* **Handling Nulls:** Identified and imputed 11 missing values in the `TotalCharges` column (caused by new customers with 0 tenure).
* **Data Types:** Converted `TotalCharges` to numeric and `SeniorCitizen` to descriptive text ("Yes"/"No").
* **Validation:** Verified unique customer IDs to ensure data integrity.
    * *[Link to Python Cleaning Script](scripts/cleaning.ipynb)*

### 2. Data Modeling (Power BI)
* Created a Star Schema with a dedicated Measures table.
* **Key DAX Measures:**
    * `Churn Rate % = DIVIDE([Churn Count], [Total Customers])`
    * `Revenue Lost = CALCULATE(SUM(MonthlyCharges), Churn="Yes")`
* **Binning:** Grouped `MonthlyCharges` into $20 bins to analyze price sensitivity.

---

## 📊 Key Findings & Insights

### 1. The "Month 1" Cliff
![Tenure Chart](dashboard/tenure_chart_screenshot.png)
* **Insight:** about 40% of customers who churned left within their first 6 months. Churn rate falls gradually as tenure increases. 
* **Takeaway:** If a customer survives the first half-year, they become loyal.

### 2. The Contract Trap
* **Insight:** Customers on **Month-to-Month** contracts have a **42.7%** churn rate, compared to **11%** for One-Year and **3%** for Two-Year contracts.
* **Takeaway:** Contract length is the #1 predictor of retention.

### 3. Pricing Sensitivity
* **Insight:** Churn spikes in the **$80–$100** monthly charge bracket.
* **Insight:** Fiber Optic users (premium service) churn more than DSL users, suggesting a gap between price and perceived value.

---

## 💡 Strategic Recommendations
Based on the analysis, I propose the following actions:

1.  **Launch a "90-Day Onboarding" Program:**
    * **Action:** Target new sign-ups with automated check-ins and support during the critical first 3 months.
    * **Goal:** Smooth out the "Tenure Cliff" and reduce early-stage churn.

2.  **Convert Month-to-Month Users:**
    * **Action:** Offer a "13th Month Free" incentive for users who switch to a 1-Year contract.
    * **Goal:** Move high-risk monthly users to low-risk yearly tiers.

3.  **Reposition Fiber Optic Value:**
    * **Action:** Bundle Fiber services with value-added features (e.g., premium tech support or security) rather than lowering prices.
    * **Goal:** Justify the $80+ price point to reduce premium churn.

---

## 📂 Project Structure
* `data/`: Raw and cleaned datasets (CSV).
* `scripts/`: Python scripts for ETL and cleaning.
* `dashboard/`: Power BI file (.pbix) and assets.

---
* Author: Benjamin Akingbade 
* www.linkedin.com/in/benjamin-akingbade-306022251 

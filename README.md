# End-to-End Customer Churn & Retention Analysis (Excel, Python & Power BI)

![Power BI Dashboard Preview](Powerbi_Dashboard.png)

## 📌 Project Overview
Customer retention is a critical revenue driver across telecom, digital networking, and subscription-based FinTech services. This end-to-end data analytics project investigates customer churn behavior across **7,043 customer records**, identifying high-risk segments across payment methods, internet/network tiers, contract structures, and customer tenure using **Microsoft Excel**, **Python**, and **Power BI**.

---

## 🛠️ Tools & Tech Stack
* **Microsoft Excel:** Data cleaning (`TotalCharges` whitespace handling), data validation, interactive Pivot Tables (`% of Row Total`), and Pivot Charts (`Telco-Customer-Churn.xlsx`).
* **Python (Google Colab):** Data preprocessing, statistical Exploratory Data Analysis (EDA), and correlation modeling using `Pandas`, `NumPy`, `Matplotlib`, and `Seaborn` (`Telecom_customer_Churn_analysis.ipynb`).
* **Microsoft Power BI:** Interactive executive dashboard built with custom `DAX` measures, KPI cards, and dynamic slicers (`Teleco_Churn_Dashboard.pbix`).

---

## 📊 Key Metrics & Business Findings
* **Overall Churn Rate:** **26.54%** (1,869 churned out of 7,043 total customers) with an **Average Monthly Charge of $64.76**.
* **Digital Payment Vulnerability:** Customers paying via **Electronic Check** exhibit the highest churn rate (**45.29%**), more than double that of automatic bank transfers (**16.71%**) or credit cards (**15.24%**).
* **Network & Internet Tier Impact:** **Fiber Optic** users experience a significantly higher churn rate (**41.89%**) compared to DSL (**18.96%**) and non-internet subscribers (**7.40%**), signaling potential pricing friction or service stability issues.
* **Contract Lock-In Effect:** **Month-to-Month** subscribers churn at **42.71%**, whereas **One-Year (11.27%)** and **Two-Year (2.83%)** contracts drastically improve retention.
* **Early-Tenure Risk:** Correlation analysis confirms a strong negative relationship between tenure and churn (`r = -0.35`), with the highest attrition occurring within the first **1 to 6 months** of onboarding.

---

## 📈 Python Exploratory Data Analysis (EDA)
Statistical visualizations and correlation matrices were generated in Python to validate the primary drivers of customer attrition:

![Python EDA Charts](churn_analysis_charts.png)

![Correlation Heatmap](Correlation_Heatmap.png)

---

## 💡 Actionable Business Recommendations
1. **Incentivize Auto-Pay Migration:** Offer small bill credits or loyalty discounts to migrate **Electronic Check** users toward automated Credit Card or Bank Transfer billing.
2. **Fiber Optic Service & Pricing Audit:** Investigate network reliability and competitive pricing for **Fiber Optic** plans to reduce the 41.89% churn rate in this high-ARPU segment.
3. **Early-Lifecycle Onboarding & Contract Upgrades:** Target Month-to-Month customers during their first 90 days with discounted annual contract upgrade offers and proactive customer support.

---

## 📂 Repository Structure
* `Telco-Customer-Churn.xlsx` — Cleaned dataset featuring interactive Excel Pivot Tables and Pivot Charts across Payment Method, Internet Service, and Contract Type.
* `Telecom_customer_Churn_analysis.ipynb` — Python Jupyter/Colab notebook for data cleaning, EDA, and statistical visualization.
* `Teleco_Churn_Dashboard.pbix` — Interactive Power BI report file containing custom DAX measures, KPI cards, and slicers.
* `powerbi_dashboard.png` — High-resolution preview of the Power BI executive dashboard.
* `churn_analysis_charts.png` — Multi-panel EDA visual comparing churn rates by payment method, network tier, and customer tenure.
* `Correlation_Heatmap.png` — Correlation matrix heatmap highlighting key numerical drivers of customer churn.

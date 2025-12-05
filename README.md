# Marketing-AB-Test-Optimization
# 🚀 Marketing Campaign Optimization: Bayesian A/B Testing

### **Project Overview**
This project evaluates the performance of a marketing campaign ("Ad") against a control group ("PSA") to determine statistical significance and financial impact. Moving beyond simple P-values, this analysis uses **Bayesian Inference** to quantify the probability of success and **Posterior Sampling** to estimate the true lift in conversion rates.

### **Business Problem**
The marketing team needs to know if the new ad campaign is driving true incremental lift or if the results are due to random chance. Additionally, they need optimization strategies to reduce Cost Per Acquisition (CPA).

### **Key Findings**
* **Conversion Lift:** The Ad campaign drove a **42.84% lift** in conversion rates compared to the PSA baseline.
* **Statistical Certainty:** Bayesian analysis confirmed a **100% probability** that the Ad group outperforms the Control group.
* **Frequency Capping:** Analysis of user volume vs. conversion rates pinpointed a saturation point at **25 impressions**. Capping ad frequency at this level is projected to save significant budget without sacrificing conversions. Beyond this threshold, user volume declines to levels that are statistically insignificant, rendering further analysis unreliable and cost-inefficient.
* **Temporal Targeting:** Discovered that **Mondays** generate the highest user engagement, suggesting a need for day-parting bid adjustments.

### **Tech Stack**
* **Python:** Pandas, NumPy
* **Statistics:** SciPy (Beta Distributions), Statsmodels (Z-Test)
* **Visualization:** Matplotlib, Seaborn

### Data Source
* **Dataset:** [Marketing A/B Testing Dataset](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) (Sourced from Kaggle / Public Domain)

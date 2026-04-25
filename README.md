# Bank Marketing Strategy Optimization: Target Customer Prediction Model

**Author:** Linling Wang (Student ID: 2471135)  
**Module:** ACC102 - Mini Assignment: Python Data Product  
**Track:** Track 2 - GitHub Data Analysis Project

---

## 1. Introduction
This project focuses on improving the efficiency of bank telemarketing campaigns. Analysis of the historical dataset reveals that only **11.7%** of contacted customers subscribe to term deposits, indicating that 90% of dialing resources are wasted on uninterested leads. This product provides a predictive model to help marketing managers identify high-potential customers, reducing operational costs and maximizing campaign ROI.

## 2. Files
* **`ACC102.ipynb`**: The primary Python notebook containing the full analytical workflow (data cleaning, feature engineering, modeling, and hyperparameter tuning).
* **`bank.csv`**: The dataset used for analysis.
* **`README.md`**: This project documentation.
* * **`bank.xlsx`**: The dataset used for analysis.
    
## 3. Outcomes
### Model Performance
* **Recall Optimization:** By utilizing `GridSearchCV` with a `'balanced'` class weight, the model's ability to identify potential subscribers (Recall) was improved from **42% to 83%**.
* **Business Value:** The model significantly reduces the bank's "missed opportunities" by prioritizing leads that are most likely to convert.

### Key Insights
* **Call Duration is Key:** Data analysis confirms that 'Call Duration' is the strongest predictor of subscription success, suggesting that communication quality is paramount.
* **Target Segments:** Contrary to common practice, 'Students' and 'Retired' individuals show higher relative subscription potential, representing an untapped marketing opportunity.

## 4. How to run
step1: open notebooks
step2: click run all and get the result

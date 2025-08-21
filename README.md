# 📊 Advanced Data Mining for Data-Driven Insights and Predictive Modeling

## Project Overview  
This project is part of **Advanced Big Data and Data Mining (MSCS-634-B01)** and focuses on analyzing **World Bank economic indicators** to extract insights using data preprocessing, regression modeling, classification, clustering, feature engineering and association rule mining techniques.  

The analysis involved **data cleaning, preprocessing, exploratory analysis, feature modeling, clustering, assocation mining and knowledge discovery** with the goal of understanding key global economic trends and relationships.  

---

## Dataset  
- **Source:** World Bank dataset (`world_bank_data_2025.csv`)  
- **Scope:** Multi-country, multi-year data  
- **Key Indicators:**  
  - GDP (Current USD)  
  - GDP per Capita (Current USD)  
  - Inflation (CPI %)  
  - Unemployment Rate (%)  
  - Interest Rate (Real, %)  
  - GDP Growth (% Annual)  
  - Current Account Balance (% GDP)  
  - Government Expense (% of GDP)  

**Cleaning Steps Applied:**  
- Handled missing values (median for numeric, mode for categorical)  
- Dropped columns with >50% missing values  
- Removed duplicates (including by `country_name` and `year`)  
- Detected & capped outliers (1st–99th percentile)  
- Converted data types for consistency  

---

## Project Steps  

1. **Exploratory Data Analysis (EDA):**  
   - Inspected distributions and trends in GDP, inflation, unemployment, etc.  
   - Visualized outliers and country-level differences.  

2. **Regression Analysis:**  
   - Implemented **Linear, Ridge, and Lasso Regression** models.  
   - Predicted **GDP per Capita** using macroeconomic features.  
   - Assessed performance with **R²** and **RMSE**.  

3. **Classification Models:**  
   - Applied **Random Forest, Gradient Boosting, and SVM** classifiers.  
   - Classified countries into economic categories.  
   - Evaluated using **confusion matrix, classification report, and ROC-AUC**.  

4. **Clustering & Dimensionality Reduction:**  
   - Used **K-Means** clustering to group countries by economic profiles.  
   - Applied **PCA** for dimensionality reduction and visualization.  

5. **Association Rule Mining:**  
   - Implemented **Apriori** algorithm.  
   - Discovered patterns among economic indicators (e.g., high inflation associated with low GDP growth).  

---

## Major Findings  

- **Economic Performance Drivers:**  
  - Inflation and unemployment strongly influenced GDP per Capita trends.  
  - Interest rate variations were significant predictors of growth stability.  

- **Regression Results:**  
  - Ridge and Lasso improved over simple linear regression by reducing overfitting.  
  - Model captured long-term trends but struggled with extreme outlier economies.  

- **Classification Insights:**  
  - Random Forest outperformed SVM and Gradient Boosting in classifying economic categories.  
  - Higher accuracy achieved with standardized features.  

- **Clustering:**  
  - Countries naturally grouped into **developed, emerging, and struggling economies**.  
  - PCA visualization showed clear regional-economic separations.  

- **Association Rules:**  
  - Revealed **co-occurrence patterns** such as:  
    - High inflation → often linked with lower GDP growth.  
    - High government expenses → correlated with stronger GDP performance in certain clusters.  

---

## Conclusion  
This project demonstrates how **data mining techniques can provide actionable economic insights**. The combination of regression, classification, clustering, and rule mining allows for both **predictive modeling** and **knowledge discovery**.  

The findings have real-world relevance in **policy-making, investment strategy, and economic forecasting**, though limitations exist due to data gaps, outliers, and evolving global conditions.  

Project Overview
This project focuses on exploratory data analysis (EDA) and data cleaning of a credit card fraud dataset. The goal is to understand data structure, detect missing values and outliers, analyze distributions and correlations, and export a clean dataset ready for modeling or BI tools.
🗂 Dataset Description
Contains credit card transaction data
Includes numerical features related to transactions
Used for fraud detection and analytical insights
🔧 Tools & Libraries Used
Python
Pandas
Matplotlib
🛠 Step-by-Step Workflow
Loaded dataset and inspected shape, data types, and sample rows
Generated descriptive statistics
Calculated missing value percentages
Visualized data using histograms and boxplots
Detected outliers using the IQR method
Created an outlier flag column
Handled outliers using capping/removal logic
Built and analyzed correlation matrix
Exported the cleaned dataset
📈 Key Outcomes
Identified skewed distributions and extreme values
Handled outliers without losing important transaction data
Highlighted strong and weak correlations between variables
Produced a clean dataset for further analysis or modeling
📁 Output Files
cleaned_credit_card_fraud.csv – cleaned dataset ready for use

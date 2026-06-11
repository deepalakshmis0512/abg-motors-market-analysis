# ABG Motors Market Entry Analysis

##  Project Overview
This project evaluates the business feasibility for ABG Motors, a Japanese car manufacturer, to enter the Indian automotive market with an initial annual sales target of 10,000 vehicles. By leveraging historical customer sales data from representative major cities in Japan and India, a predictive machine learning workflow was built to determine market potential and guide strategic expansion decisions.

##  Data Pre-processing & Feature Engineering
Data Cleaning:Handled missing values, duplicates, and inconsistencies across both regional datasets, utilizing the Interquartile Range (IQR) method to isolate and address statistical outliers.
Currency & Scaling Standardization: Standardized customer financial metrics by converting annual income records in the Japanese dataset from Japanese Yen (JPY) to Indian Rupees (INR). 
Feature Categorization: Segmented raw consumer data—such as customer age groups and localized vehicle maintenance periods—into distinct categorical bins to optimize classification training.
Encoding:Transformed categorical demographic features like gender into standardized numerical attributes (`M` = 0, `F` = 1) for computational feature selection.

##  Predictive Modeling Framework
Data Partitioning: Split the cleaned Japanese market baseline data into a 70:30 training and testing ratio to isolate target evaluation variables.
Algorithm Evaluation: Trained a Logistic Regression classification model, evaluating operational metrics across multiple decision boundaries.
Optimal Boundary Selection: Selected a model classification cut-off of 0.6, yielding a peak classification accuracy of 68.45% and a balanced ROC-AUC metric.

##  Key Findings & Market Insights
Target Validation: Applying the trained predictive model to the Indian consumer demographic yielded an estimated base of 34,003 potential buyers. This volume represents 3.4 times the manufacturer's target annual entry goal of 10,000 cars.
Regional Purchase Propensity: The baseline purchase rate in the analyzed Japanese market stood at 57.57%, while the projected Indian market conversion rate reached 48.58%. 
Market Scale Advantage: Despite a slightly lower conversion percentage relative to Japan, the massive localized consumer volume in India confirms strong, highly viable market depth.

##  Strategic Recommendations
1. Authorize Market Entry: Proceed with market deployment given that the validated consumer pipeline significantly outpaces the baseline target entry threshold.
2. Targeted Financial Incentives: Deploy tailored retail frameworks, competitive localized pricing strategies, and structured EMI financing options to capture hesitant or price-sensitive consumer segments.
3. Localized Positioning: Align brand outreach and regional dealership networks with distinct Indian customer preferences and regional affordability profiles.

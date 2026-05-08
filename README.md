# Health_Risk_Predictor
Heart Disease Risk Predictor: Real-World Health AI 🏥
Project Overview
This repository contains an end-to-end Machine Learning pipeline designed for the healthcare domain. The project analyzes clinical patient data to identify heart disease risk factors and employs a Random Forest Classifier to predict high-risk cases based on physiological metrics.

This project addresses the requirement for domain-specific "Real-world Data" application (Finance, Health, or Retail).

📂 Repository Structure
Plaintext
Health_Risk_Predictor/
├── clinical_data/      # Patient records and clinical CSV data
├── dev_notebooks/      # Jupyter Notebooks for model development
├── diagnostic_plots/   # Visualizations of health risk factors
├── deployed_models/    # Serialized ML models (.pkl)
├── final_report/       # Clinical conclusions and insights
└── README.md           # Project documentation
🛠️ Technical Implementation
Domain: Healthcare / Clinical Analytics.

Features Used: Age, Cholesterol levels, Systolic Blood Pressure, and Daily Exercise Minutes.

Model: Random Forest Classifier (Scikit-Learn).

Visualization: Seaborn distribution and scatter plots to present findings.

🔍 Analytical Goals
End-to-End Prediction: From raw CSV ingestion to saved model deployment.

Feature Correlation: Identifying how lifestyle factors (exercise) impact clinical markers (BP/Cholesterol).

Structured Reporting: Translating model performance into actionable health conclusions.

💡 Key Clinical Insights
Primary Drivers: Age and Systolic Blood Pressure were identified as the leading indicators for elevated heart disease risk in the sample set.

Mitigation Factor: Data visualizations indicate a strong correlation between 30+ minutes of daily exercise and reduced risk metrics.

🚀 Execution Guide
Ensure scikit-learn, pandas, and seaborn are installed.

Run dev_notebooks/health_model.ipynb to retrain the model.

View diagnostic_plots/ for visual analysis of the patient data.


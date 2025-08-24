# Churn_Predective_Modelling

Churn Predictive Modelling
A machine learning project to predict customer churn using supervised learning algorithms. This repo includes end-to-end steps from data ingest, exploration, preprocessing, feature engineering, model training, evaluation, and storing high-risk churn predictions for business action.

📈 Project Overview
Customer churn prediction is crucial for proactively identifying customers likely to discontinue service, allowing targeted retention strategies. This project utilizes the Churn.csv dataset to build, tune, and interpret classification models (Logistic Regression, Random Forest) and to store actionable predictions in a PostgreSQL database.

🔨 Main Features
Data Cleaning & Exploration: Automated data wrangling, visualization, outlier detection, and class balance checks.

Feature Engineering: Id removal, encoding categoricals, and scaling.

Modeling: Training Logistic Regression and Random Forest with hyperparameter tuning.

Interpretability: Feature importances and coefficients to identify churn drivers.

Deployment: Writing batch predictions (and high-risk segments) to PostgreSQL database for downstream use.

Reproducibility: Results, predictions, and key decision points saved at each step.

💾 Data
Dataset: Churn.csv

Columns include demographic, account, and transactional features for supervised learning.

🛠️ Code Structure
data/ – Raw dataset(s)

notebooks/ – EDA and modeling notebooks

scripts/ – Python scripts for data processing, modeling, and evaluation

outputs/ – Saved models, figures, predictions

README.md – Project documentation

📊 Results
Key evaluation metrics and visualizations (class balance, ROC, feature importances) are saved to the outputs folder.

High-probability churners exported in /outputs/high_risk_churners_*.csv and written to the high_risk_churners table in your connected PostgreSQL instance.

🤝 Contributing
Have suggestions or insights? Please open issues or submit pull requests!

📜 License
MIT — feel free to use and adapt, with attribution.

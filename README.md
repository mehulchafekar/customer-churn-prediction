# Customer Churn Prediction

**Goal:** Predict which telecom customers are likely to stop using the service.
**Internship:** 3-Month Data Analytics Internship, Codec Technologies
**Author:** Mehul Chafekar

## Project files
| File | Description |
|------|-------------|
| `Customer_Churn_Prediction.ipynb` | Full project: cleaning, EDA, models, evaluation, tuning, insights |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Dataset (Telco Customer Churn) |
| `requirements.txt` | Python libraries used |

## Dataset
Telco Customer Churn dataset (7,043 customers, 21 columns), 26.5% of whom churned:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Methodology
1. Data cleaning: `TotalCharges` converted to numeric, ID column dropped
2. EDA: churn rate by category, tenure and charges, plus correlations
3. Preprocessing: StandardScaler and OneHotEncoder inside a Pipeline, stratified 80/20 split
4. Models: Logistic Regression, Random Forest and XGBoost, with class imbalance handled
5. Evaluation: Accuracy, Precision, Recall, F1, ROC-AUC, confusion matrices, ROC curves, 5-fold cross-validation
6. Tuning: RandomizedSearchCV on Random Forest
7. Interpretation: feature importance, coefficients, threshold tuning

## Results
All three models reach a ROC-AUC of about 0.84 and catch about 78% of churning customers (recall).

| Model | Accuracy | Recall | ROC-AUC |
|-------|----------|--------|---------|
| Logistic Regression | 0.738 | 0.783 | 0.842 |
| Random Forest | 0.757 | 0.783 | 0.845 |
| XGBoost | 0.754 | 0.789 | 0.841 |

Accuracy is close to the 73.5% a "nobody churns" guess would get, so Recall and ROC-AUC are the main measures. Lowering the decision threshold to 0.3 raises recall to about 0.90, at the cost of precision.

## Key findings
- Month-to-month contracts churn about 43%, against 3% on two-year contracts
- 47% of customers in their first 12 months churn
- Fiber optic customers and electronic-check payers churn far more than average
- Customers without Online Security or Tech Support churn more

## How to run
```
pip install -r requirements.txt
jupyter notebook Customer_Churn_Prediction.ipynb
```
Place the dataset CSV in the same folder as the notebook.
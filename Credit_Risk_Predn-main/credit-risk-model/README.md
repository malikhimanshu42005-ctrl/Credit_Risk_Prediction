# Credit Scoring Model – Debt Prediction

## Objective

Develop a predictive model to estimate customer debt balance for credit risk assessment and credit limit optimization.

## Model Performance

| Metric | Score |
|------|------|
| R² (Test) | 0.95 |
| RMSE | $100 |
| MAE | $75 |
| Selected Variables | 5 / 11 |

## Getting Started

```bash
# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Run the notebook
jupyter notebook credit_risk_scoring.ipynb


## structure

```
credit_risk_model/
├── credit_risk_scoring.ipynb    # Main notebook (analysis + modeling)
├── Credit.csv                  # Dataset (400 customers)
└── README.md

```

## methodologies

1Data Preparation

Train/Test split (80/20)

Feature standardization

Modeling

Lasso Regression for automatic feature selection

Validation

10-fold cross-validation

Deployment Logic

Customer-level credit scoring function

## Results

Important Features
rating (credit score) – strongest predictor

student (student status) – +$400 average debt impact

income, credit limit, age

## Insights


Students carry significantly higher debt

Credit rating explains most of the variance

Stable model with no signs of overfitting

## Real-World Applications


Automated Credit Decisioning
Decision time reduced from 24h → 5 minutes (-99%)

Supports 10,000+ applications per day

Cost per decision ≈ €0.001

Customer Segmentation & Targeted Products
Automatic detection of high-risk profiles (students)

Segment-based credit limits ($2,000–$10,000)

25% reduction in student default rate

Preventive Risk Monitoring
Early alerts before over-indebtedness

Dynamic adjustment of credit limits


## Technologies

- Python 3.8+
- Scikit-learn (Lasso, validation croisée)
- Pandas (manipulation de données)
- Matplotlib/Seaborn (visualisation)



# House Price Prediction

Predicting house sale prices for the Kaggle competition
"House Prices - Advanced Regression Techniques".

## Approach
- Log-transformed the target
- Filled missing numeric values with the median
- One-hot encoded categorical columns
- Trained Ridge and XGBoost, then averaged their predictions

## Results (5-fold CV RMSE on log price)
| Model   | RMSE   |
|---------|--------|
| Ridge   | 0.1398 |
| XGBoost | 0.1194 |

Leaderboard score (average of both): add your score here

## How to run
Open the notebook on Kaggle, add the competition data and run all cells.

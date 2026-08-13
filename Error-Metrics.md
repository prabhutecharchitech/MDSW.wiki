
Metric | Units | Interpretable as average error? | Comparable across series?
-- | -- | -- | --
MAE | Same as y | Yes — directly | Only if same scale
RMSE | Same as y | Approximately — inflated by outliers | Only if same scale
MAPE | Percentage (%) | Yes — as % of actual | Yes (scale-free)
MSE | Squared units | No — hard to interpret | No


<H3>Mean Absolute Error (MAE)</H3>
<img width="585" height="138" alt="image" src="https://github.com/user-attachments/assets/58e5cd49-863f-4b49-9205-e44820912f06" />

MAE is the average of the absolute deviations between predictions and actuals. Each error contributes linearly to the total — a prediction that is off by 20 units contributes exactly twice as much as one off by 10 units. MAE is measured in the same units as the target variable, making it directly interpretable. 

<H2> Relationship Between RMSE and MAE </H2>

RMSE ≥ MAE always. The ratio RMSE / MAE reveals how much outliers are driving the error:

- RMSE / MAE ≈ 1: Errors are uniformly distributed — no single large outlier dominates.
- RMSE / MAE ≫ 1: One or a few large errors dominate RMSE. MAE is the more representative metric for typical performance.

This ratio is a quick diagnostic. If you report both RMSE and MAE, the ratio tells your audience whether the model has a systematic accuracy problem (high MAE) or an outlier problem (high RMSE / MAE). 

Metric | Units | Interpretable as average error? | Comparable across series?
-- | -- | -- | --
MAE | Same as y | Yes — directly | Only if same scale
RMSE | Same as y | Approximately — inflated by outliers | Only if same scale
MAPE | Percentage (%) | Yes — as % of actual | Yes (scale-free)
MSE | Squared units | No — hard to interpret | No


<H2> Relationship Between RMSE and MAE </H@>

RMSE ≥ MAE always. The ratio RMSE / MAE reveals how much outliers are driving the error:

    RMSE / MAE ≈ 1: Errors are uniformly distributed — no single large outlier dominates.
    RMSE / MAE ≫ 1: One or a few large errors dominate RMSE. MAE is the more representative metric for typical performance.

This ratio is a quick diagnostic. If you report both RMSE and MAE, the ratio tells your audience whether the model has a systematic accuracy problem (high MAE) or an outlier problem (high RMSE / MAE). 
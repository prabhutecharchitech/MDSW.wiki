
Metric | Units | Interpretable as average error? | Comparable across series?
-- | -- | -- | --
MAE | Same as y | Yes — directly | Only if same scale
RMSE | Same as y | Approximately — inflated by outliers | Only if same scale
MAPE | Percentage (%) | Yes — as % of actual | Yes (scale-free)
MSE | Squared units | No — hard to interpret | No


<H3>Mean Absolute Error (MAE)</H3>
<img width="516" height="87" alt="image" src="https://github.com/user-attachments/assets/5b6d6ca3-e0d3-4026-a21e-d65c32fb1a05" />

MAE is the average of the absolute deviations between predictions and actuals. Each error contributes linearly to the total — a prediction that is off by 20 units contributes exactly twice as much as one off by 10 units. MAE is measured in the same units as the target variable, making it directly interpretable. 

<H3>Root Mean Square Error (RMSE)</H3>
<img width="620" height="100" alt="image" src="https://github.com/user-attachments/assets/6fddf6f3-de95-4321-8e5f-0dfe7b3070cc" />

RMSE first squares each error, averages the squares, then takes the square root. The squaring step means large errors are penalized quadratically rather than linearly. A prediction off by 20 units contributes four times as much to RMSE as one off by 10 units. RMSE is also in the same units as the target variable, but it is always ≥ MAE for the same dataset.
RMSE vs MSE: Mean Square Error (MSE) is simply RMSE without the square root: MSE=1n∑i=1n(yi−y^i)2MSE=n1​∑i=1n​(yi​−y^​i​)2. MSE is mathematically convenient for optimization and gradient computation, but is in squared units, making it hard to interpret directly. RMSE is MSE brought back to the original scale. 

<H3>Mean Absolute Percentage Error (MAPE)</H3>
<img width="581" height="110" alt="image" src="https://github.com/user-attachments/assets/4f9093df-7df0-48ed-8b3b-61f74919862e" />

MAPE divides each absolute error by the actual value before averaging. This makes MAPE scale-independent — a percentage that can be compared across series with different magnitudes. A MAPE of 5% means predictions are, on average, within 5% of the actual values.

- "MAPE is the most commonly reported forecast accuracy metric in business settings because it is immediately understandable as a percentage error. But it has serious statistical flaws that are often overlooked." 

<H3> Relationship Between RMSE and MAE </H3>

RMSE ≥ MAE always. The ratio RMSE / MAE reveals how much outliers are driving the error:

- RMSE / MAE ≈ 1: Errors are uniformly distributed — no single large outlier dominates.
- RMSE / MAE ≫ 1: One or a few large errors dominate RMSE. MAE is the more representative metric for typical performance.

This ratio is a quick diagnostic. If you report both RMSE and MAE, the ratio tells your audience whether the model has a systematic accuracy problem (high MAE) or an outlier problem (high RMSE / MAE). 

<H3> MAPE: Powerful but Fragile </H3>

MAPE's appeal is its interpretability as a percentage. But it has three critical failure modes:

- Near-zero actuals. When y₁ ≈ 0, the denominator explodes and MAPE becomes numerically unstable or infinite. A prediction of 0.1 vs an actual of 0.01 gives 900% MAPE from a single observation.
- Asymmetric penalization. MAPE penalizes over-predictions and under-predictions unequally. If the actual is 100, a prediction of 150 gives 50% error, but a prediction of 50 gives 50% error too — yet the practical difference (you are off by 50 in both cases) is the same. The denominator is always the actual, so over-forecasting cannot give MAPE > 100% per observation, but under-forecasting can.
- Not symmetric. Symmetric MAPE (sMAPE) was introduced to fix asymmetry, but introduces its own interpretation problems. Explore both in our [forecast error metrics calculator](https://metricgate.com/calculator/forecast-error-metrics/).

When to avoid MAPE: Any time the target series contains zeros or near-zeros (count data, inventory levels with stockouts, proportions close to 0 or 1). Use MAE or RMSE instead, or consider the Mean Absolute Scaled Error (MASE) which does not divide by actuals.

<H3>Decision Guide: Which Metric to Use</H3>
1. - Large errors are especially costly (engineering tolerances, financial risk, safety-critical systems): use RMSE. It automatically penalizes large deviations more.
1. - Outliers are expected and not disproportionately harmful (demand forecasting, general regression): use MAE. It gives a robust, directly interpretable average error.
1. - Comparing across products or series of different scales (retail sales across SKUs, forecast accuracy across geographies): use MAPE — but only when no actuals are near zero.
1. - Actuals can be zero (count data, sparse demand): avoid MAPE. Use MAE or MASE instead.
1. - Training a model: MSE (RMSE without the root) is preferred as a loss function because it is differentiable everywhere and its gradient is smooth. MAE's gradient is constant (not smooth at 0), making it harder to optimize.


<H3>Common Mistakes to Avoid</H3>

- Reporting only RMSE. RMSE is sensitive to outliers. If your test set has a few extreme observations, RMSE overstates typical model error. Always report MAE alongside RMSE. For guidance on assessing model fit more broadly, read our blog on [how to interpret regression output](https://github.com/prabhutecharchitech/MDSW/wiki/Interpret-Regression-Outcome).
- Using MAPE with near-zero actuals. Even a handful of near-zero observations can render MAPE meaningless or infinite. Check the distribution of actuals before computing MAPE.
- Comparing models trained on different error functions. A model trained on MAE loss and one trained on MSE loss optimize for different things. Evaluate both on the same holdout metric.
- Ignoring scale when comparing models across datasets. An RMSE of 10 is excellent if the target ranges from 0 to 10,000, but terrible if it ranges from 0 to 20. Normalize or use MAPE for cross-dataset comparisons.
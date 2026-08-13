
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/e5aa3548-3375-4ea5-932a-41bc50ba78a7" />

Running a linear regression in R is straightforward. Type `lm()`, hit enter, and you get a wall of numbers. But what do those numbers actually *mean*? Whether you are fitting a [simple linear regression](/docs/simple-linear-regression/) with one predictor or a model with several variables, understanding the output is where the real analysis begins.

In this guide we will walk through every line of R's `summary(lm())` output: the coefficient estimates, standard errors, t-values, p-values, R-squared, adjusted R-squared, the F-statistic, and the residual standard error. By the end you will be able to read any regression table with confidence and explain the results to a non-technical audience.

## The Coefficients Table

The heart of any regression output is the **coefficients table**. Each row represents a predictor, and you get four columns: *Estimate*, *Std. Error*, *t value*, and *Pr(&gt;|t|)*. For a deeper dive into the mathematics, see the [simple linear regression documentation](/docs/simple-linear-regression/).

1. **Estimate** -- the predicted change in the response variable for a one-unit increase in the predictor, holding all other predictors constant. The intercept estimate gives the predicted response when every predictor equals zero.
2. **Std. Error** -- the standard deviation of the coefficient estimate. Smaller standard errors mean the estimate is more precise. When two models give similar coefficient estimates but one has much smaller standard errors, that model's data provide stronger evidence.
3. **t value** -- the ratio of the estimate to its standard error. It tests whether the coefficient is significantly different from zero.
4. **Pr(&gt;|t|)** -- the p-value associated with the t-test. A small p-value (commonly below 0.05) indicates that the coefficient is unlikely to be zero given the data.

### The t-Value Formula

Each coefficient's t-value is calculated as:

<span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>MAE</mtext><mo>=</mo><mfrac><mn>1</mn><mi>n</mi></mfrac><msubsup><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>n</mi></msubsup><mi mathvariant="normal">∣</mi><msub><mi>y</mi><mi>i</mi></msub><mo>−</mo><msub><mover accent="true"><mi>y</mi><mo>^</mo></mover><mi>i</mi></msub><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">\text{MAE} = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.6833em;"></span><span class="mord text"><span class="mord">MAE</span></span><span class="mspace" style="margin-right: 0.2778em;"></span><span class="mrel">=</span><span class="mspace" style="margin-right: 0.2778em;"></span></span><span class="base"><span class="strut" style="height: 1.1901em; vertical-align: -0.345em;"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist" style="height: 0.8451em;"><span class="" style="top: -2.655em;"><span class="pstrut" style="height: 3em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">n</span></span></span></span><span class="" style="top: -3.23em;"><span class="pstrut" style="height: 3em;"></span><span class="frac-line" style="border-bottom-width: 0.04em;"></span></span><span class="" style="top: -3.394em;"><span class="pstrut" style="height: 3em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mtight">1</span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist" style="height: 0.345em;"><span class=""></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace" style="margin-right: 0.1667em;"></span><span class="mop"><span class="mop op-symbol small-op" style="position: relative; top: 0em;">∑</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist" style="height: 0.8043em;"><span class="" style="top: -2.4003em; margin-left: 0em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">i</span><span class="mrel mtight">=</span><span class="mord mtight">1</span></span></span></span><span class="" style="top: -3.2029em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">n</span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist" style="height: 0.2997em;"><span class=""></span></span></span></span></span></span><span class="mspace" style="margin-right: 0.1667em;"></span><span class="mord">∣</span><span class="mord"><span style="margin-right: 0.0359em;" class="mord mathnormal">y</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist" style="height: 0.3117em;"><span class="" style="top: -2.55em; margin-left: -0.0359em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mathnormal mtight">i</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist" style="height: 0.15em;"><span class=""></span></span></span></span></span></span><span class="mspace" style="margin-right: 0.2222em;"></span><span class="mbin">−</span><span class="mspace" style="margin-right: 0.2222em;"></span></span><span class="base"><span class="strut" style="height: 1em; vertical-align: -0.25em;"></span><span class="mord"><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist" style="height: 0.6944em;"><span class="" style="top: -3em;"><span class="pstrut" style="height: 3em;"></span><span style="margin-right: 0.0359em;" class="mord mathnormal">y</span></span><span class="" style="top: -3em;"><span class="pstrut" style="height: 3em;"></span><span class="accent-body" style="left: -0.1944em;"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist" style="height: 0.1944em;"><span class=""></span></span></span></span></span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist" style="height: 0.3117em;"><span class="" style="top: -2.55em; margin-left: -0.0359em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mathnormal mtight">i</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist" style="height: 0.15em;"><span class=""></span></span></span></span></span></span><span class="mord">∣</span></span></span></span>

A large absolute t-value pushes the p-value toward zero, strengthening evidence against the null hypothesis that the coefficient equals zero. If you are comparing coefficients between models, the [adjusted R-squared documentation](/docs/adjusted-r-squared/) explains how penalizing for extra predictors keeps model comparison fair.

## Understanding R-Squared and Adjusted R-Squared

**R-squared** tells you the proportion of variance in the dependent variable explained by the model. It ranges from 0 to 1. The formula is:

R2=1−SSresSStotR^2 = 1 - \\frac{\\text{SS}\_{\\text{res}}}{\\text{SS}\_{\\text{tot}}}R2=1−SStot​SSres​​

An R-squared of 0.85 means the model explains 85% of the variance in the outcome. However, R-squared always increases when you add predictors -- even noise variables. That is why R reports **Adjusted R-squared**, which penalizes model complexity. You can compute this metric instantly with the [adjusted R-squared calculator](/calculator/adjusted-r-squared/). For a visual comparison between the two metrics, read our blog post on [adjusted R-squared vs R-squared](/blogs/adjusted-r-squared-vs-r-squared/).

| Metric              | Increases with useless predictors? | Best for                                              |
|---------------------|------------------------------------|-------------------------------------------------------|
| R-squared           | Yes, always                        | Describing model fit on the training data             |
| Adjusted R-squared  | No, it can decrease                | Comparing models with different numbers of predictors |
| Residual Std. Error | Can increase or decrease           | Understanding prediction error in original units      |

## The F-Statistic: Testing Overall Significance

While individual t-tests examine one coefficient at a time, the **F-statistic** tests whether the model as a whole explains a statistically significant amount of variance. The formula is:

F=MSmodelMSresidual=SSmodel/pSSres/(n−p−1)F = \\frac{\\text{MS}\_{\\text{model}}}{\\text{MS}\_{\\text{residual}}} = \\frac{\\text{SS}\_{\\text{model}} / p}{\\text{SS}\_{\\text{res}} / (n - p - 1)}F=MSresidual​MSmodel​​=SSres​/(n−p−1)SSmodel​/p​

A large F-value with a small p-value means at least one predictor has a nonzero relationship with the outcome. A non-significant F-statistic suggests that none of the predictors contribute meaningfully, and the model is no better than simply using the mean. For more on how the F-test relates to ANOVA decomposition, see the [F-test ANOVA documentation](/docs/f-test-anova/).

> A significant F-statistic tells you the model is useful overall, but it does not tell you *which* predictors matter. You still need to inspect individual t-tests and confidence intervals to determine which variables drive the result.

## Residual Standard Error

The **residual standard error** (RSE) measures the average distance between the observed values and the fitted values. It is expressed in the same units as the response variable, which makes it directly interpretable. An RSE of 3.2 for a model predicting miles per gallon means the typical prediction is off by about 3.2 mpg.

Tracking RSE alongside R-squared gives you both a proportion-based and an absolute measure of model quality. A model might have a high R-squared but still produce predictions that are too imprecise for your practical needs.

## Confidence Intervals for Coefficients

P-values answer a binary question. Confidence intervals tell you more: the plausible range for each coefficient. The 95% confidence interval for a coefficient is:

β^j±tα/2, n−p−1⋅SE(β^j)\\hat{\\beta}\_j \\pm t\_{\\alpha/2, \\, n-p-1} \\cdot \\text{SE}(\\hat{\\beta}\_j)β^​j​±tα/2,n−p−1​⋅SE(β^​j​)

If the interval does not contain zero, the coefficient is significant at the 5% level. More importantly, the width of the interval shows how precisely the effect is estimated. Narrow intervals indicate high precision; wide intervals suggest you may need more data or that the predictor has a weak signal.

**Practical tip:** Always report confidence intervals alongside p-values. A coefficient can be statistically significant (small p-value) but practically meaningless if the estimated effect is tiny. Conversely, a wide interval may include both negligible and large effects, signalling that more data is needed before drawing conclusions. For guidance on checking assumptions before trusting these intervals, see our post on [model assumptions in regression](/blogs/model-assumptions-regression/).

## Step-by-Step Interpretation Checklist

Use this checklist every time you run a regression:

1. **Check the F-statistic and its p-value.** If the overall model is not significant, the individual coefficients are unreliable.
2. **Look at R-squared and Adjusted R-squared.** How much variance does the model explain? Is Adjusted R-squared close to R-squared, or does it drop substantially?
3. **Examine each coefficient's sign and magnitude.** Does the direction of each effect make substantive sense?
4. **Check p-values and confidence intervals.** Which predictors are statistically significant? How precise are the estimates?
5. **Inspect the residual standard error.** Is the typical prediction error acceptable for your use case?
6. **Run diagnostic plots.** Look for non-linearity, heteroscedasticity, and influential outliers in residual plots.

## Common Pitfalls

- **Ignoring multicollinearity:** When predictors are highly correlated, standard errors inflate and individual p-values become unreliable. Check variance inflation factors (VIF) as part of your diagnostics. Our blog on [confounders in regression](/blogs/confounders-in-regression/) explains how correlated variables distort results.
- **Over-relying on R-squared:** A high R-squared does not guarantee the model is correct. It only measures in-sample fit. Cross-validation is a better gauge of predictive performance.
- **Confusing statistical significance with practical importance:** With enough data, even trivially small effects become significant. Always consider effect size.
- **Forgetting to check residual plots:** Summary statistics can look fine while the residuals reveal serious violations of linearity or constant variance.
- **Ignoring the intercept:** The intercept is the predicted value of the response when all predictors equal zero. If zero is outside the range of your data, the intercept has no meaningful interpretation, but it is still needed for correct predictions.

## Regression Output in Context

A regression summary is only the starting point of your analysis. Before trusting the numbers, verify that the model assumptions hold: linearity, independence of errors, constant variance (homoscedasticity), and normality of residuals. The [R-squared documentation](/docs/r-squared/) explains how the coefficient of determination behaves under different assumption violations. If you are comparing regression to group-comparison methods, our blog on [ANOVA vs regression](/blogs/anova-vs-regression/) clarifies when each approach is appropriate.


## Key Takeaways

- The coefficients table gives you the direction, size, precision, and significance of each predictor's effect.
- R-squared measures overall explained variance; Adjusted R-squared adjusts for model complexity.
- The F-statistic tests whether the model as a whole is useful; individual t-tests evaluate each predictor.
- Always pair summary statistics with diagnostic plots and confidence intervals for a complete picture.
- Use the [R-squared calculator](/calculator/r-squared/) and [multiple linear regression documentation](/docs/multiple-linear-regression/) for further exploration.
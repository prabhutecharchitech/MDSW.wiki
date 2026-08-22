Baseline of Null Hypothesis:
Null Hypothesis in any case is status-quo or sometimes believed to have random chance to exist or happen.
For something to come under random category/null hypothesis, its probability must be equal to or above p-value

## 1. The Intuition: Legal Trial Analogy
To understand hypothesis testing and p-values intuitively, think of a criminal court trial.

* The Setup: A person is accused of a crime.
* The Baseline (Innocent): The court must assume the person is innocent until proven guilty.
* The Goal: The prosecutor wants to prove guilt by showing evidence that is highly unlikely to happen by pure coincidence.

------------------------------
## 2. What is Hypothesis Testing?
Hypothesis testing is the formal statistical framework for this trial. It forces you to set up two competing statements before looking at your data.
## The Null Hypothesis ($H_0$) — "The Status Quo"
This is the assumption that nothing special is happening.

* There is no effect, no relationship, no difference, or (in our earlier topic) the series is just a random walk.
* Analogy: "The defendant is innocent."

## The Alternative Hypothesis ($H_1$ or $A$) — "The Claim"
This is the statement you actually want to prove. It states that there is a real effect or difference.

* Analogy: "The defendant is guilty."

       [ Start with Null Hypothesis (H₀) ]
                 |
         [ Gather Evidence ]
                 |
       [ Calculate the p-value ]
                / \
               /   \
  (p < 0.05)  /     \  (p ≥ 0.05)
             /       \
            v         v
   [ Reject H₀ ]     [ Fail to Reject H₀ ]
   (Guilty! Real)    (Innocent! Not enough proof)

------------------------------
## 3. What is a p-value?
The p-value (probability value) is the metric used to weigh the evidence.
It answers this specific question: "If the null hypothesis is completely true, what is the probability that we would see data this extreme just by pure luck?"

* It is NOT the probability that the null hypothesis is true.
* It IS a measure of how surprising your data is under the assumption that nothing is happening.

## The Metaphor: The Loaded Die
Imagine a friend claims a die is perfectly fair ($H_0$). They roll it 10 times, and it lands on the number 6 all 10 times.

* If the die is truly fair ($H_0$), the chance of rolling ten 6s in a row by pure luck is roughly $0.000000016$.
* That tiny probability is your p-value.
* Because that p-value is so incredibly small, you say: "This is too ridiculous to be a coincidence. I reject your claim that the die is fair."

------------------------------
## 4. How to Interpret the Numbers
To make a decision, scientists compare the p-value to a pre-chosen threshold called the significance level ($\alpha$, usually set at 0.05 or 5%).
## Low p-value ($\le 0.05$): Reject the Null

* Meaning: The data is highly unusual if $H_0$ is true.
* Conclusion: You reject the status quo. The result is "statistically significant." You have found a real effect.
* Analogy: The evidence against the defendant is overwhelming. Verdict: Guilty.

## High p-value ($> 0.05$): Fail to Reject the Null

* Meaning: The data looks completely normal and consistent with pure chance.
* Conclusion: You do not have enough evidence to change your mind. The status quo stands. (Note: This does not prove $H_0$ is true; it just means you couldn't disprove it).
* Analogy: There isn't enough evidence to prove guilt. Verdict: Not guilty (which is different from proven innocent).

------------------------------
## Connecting This Back to the Dickey-Fuller Test
In the Dickey-Fuller test, we use this exact logic:

* $H_0$ (Null): The time series has a unit root (it is a messy, non-stationary random walk).
* If your test yields a p-value of 0.02: If the data were truly a random walk, there is only a 2% chance you would see a pattern this stable. Because 0.02 is less than 0.05, you reject $H_0$ and conclude your data is stationary.

------------------------------
If you want, tell me:

* Would you like to look at a Type I vs. Type II error (false positives vs. false negatives)?
* Are you designing an experiment or test right now where you need to choose a significance level?



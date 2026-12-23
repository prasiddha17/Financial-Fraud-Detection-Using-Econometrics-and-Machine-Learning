# Card payment fraud detection | Espresso Bank

Espresso Bank is a fictional bank. This individual project uses synthetic card payments adapted from [IBM TabFormer](https://github.com/IBM/TabFormer).

When should a bank ask a customer to verify a payment? Espresso Bank’s existing rule uses a single cut-off of $150. This project compares that rule with two models that weigh the expected cost of fraud against the cost of interrupting a customer.

**Recommendation:** Replace the $150 rule with logistic regression and pilot Random Forest before committing to its annual fee. On 3,402 unseen payments, logistic regression flagged **290 more fraudulent payments** and interrupted **150 fewer genuine payments** than the existing rule.

## What changed on the test set?

The July–September 2025 test set contained 587 fraudulent payments and 2,815 genuine ones. A challenge means asking the customer for extra verification.

| Policy | Fraud flagged | Fraud missed | Genuine payments challenged | Projected annual cost |
|---|---:|---:|---:|---:|
| $150 rule | 87 | 500 | 399 | $1,585,878 |
| Logistic regression | 377 | 210 | 249 | $711,135 |
| Random Forest | 367 | 220 | 216 | $675,600 |

Annual costs assume 200,000 payments with the same mix as the test period. They include the $90,000 annual platform fee for Random Forest. These figures are projections from historical data.

### Why pilot the cheaper model?

Random Forest flagged ten fewer frauds than logistic regression, yet the payments it flagged accounted for **$1,859 more in fraudulent spending**. It also spared 33 genuine payments from extra checks.

After the platform fee, the estimated annual saving over logistic regression was **$35,535**. Resampling the 344 test customers 2,000 times gave a 95% bootstrap interval from a **$40,471 loss to a $127,868 saving**. The bank could lose money on the upgrade. A pilot would help establish whether the savings persist as spending patterns change.

## How a payment decision works

The model estimates the probability of fraud. The bank then compares the expected loss from approval with the expected cost of verification.

For example, consider a $100 chip payment with a 30% estimated fraud probability.

| Action | Calculation | Expected cost |
|---|---|---:|
| Approve | 30% × $100 | $30 |
| Challenge | $4 processing + 70% × $20 customer cost | $18 |

The model would challenge this payment even though it falls below $150. For a swipe payment with the same amount and probability, the assumed 80% recovery rate cuts the expected approval loss to $6. The decision switches to approval.

The calculation assumes verification stops fraud, chip losses cannot be recovered and only genuine customers incur the additional $20 cost.

## Research design

The analysis covers **21,857 cross-border card payments** in chronological order.

| Period | Payments | Purpose |
|---|---:|---|
| Jan 2024 – Mar 2025 | 14,547 | Build merchant histories and fit models |
| Apr – Jun 2025 | 3,908 | Compare specifications and choose forest settings |
| Jul – Sep 2025 | 3,402 | Evaluate the selected models without refitting |

The first 926 payments supplied historical information, leaving 13,621 observations for fitting the final models. Both used the same 16 predictors. The selected forest had 50 trees with a maximum depth of 10.

### How much did merchant history help?

The ten merchants with the most fraud cases in training accounted for 16.89% of validation payments and 46.64% of validation fraud. To avoid treating a single fraud at a small shop as a reliable estimate, the analysis pulled each merchant’s rate towards the overall fraud rate, giving the overall rate the weight of ten payments.

Merchant histories allowed 30 days for fraud confirmation and were frozen on 1 April 2025. On the same training sample, adding merchant risk and a missing-history indicator raised logistic regression’s validation ROC-AUC from **0.8498 to 0.9322**. The regression analysis used customer-clustered standard errors to account for repeated payments.

| Final model | Validation ROC-AUC | Test ROC-AUC |
|---|---:|---:|
| Logistic regression | 0.9322 | 0.9203 |
| Random Forest | 0.9477 | 0.9357 |

ROC-AUC measures how well a model ranks fraud above genuine payments. The cost comparison also depends on the amounts at risk and how closely predicted probabilities match observed fraud rates.

## Limitations

The test covers one quarter. Resampling customers captures uncertainty within that quarter but cannot predict a change in fraud tactics. The 30-day delay applied to merchant history only. Both models used March fraud outcomes for fitting, so a live rollout would need to check when those labels become available.

## Project background and reproducibility

This case study comes from individual coursework in Applied Econometrics for Finance at Queen Mary University of London. My contribution included planning the analysis, selecting the models and evaluating the financial trade-offs. I used ChatGPT to help develop Python code, interpret results and revise the report.

### Run the cost analysis

Open [fraud_policy_analysis.ipynb](fraud_policy_analysis.ipynb) in Jupyter or Colab. Run all cells with Python 3 and Matplotlib. Change the annual volume and fee to explore when the forest pays for itself. The notebook uses aggregate results from the submitted analysis. It does not require customer records or retrain the models.

### Reproduction check

The tables above use the submitted run. A separate run of the full pipeline with Python 3.12 and scikit-learn 1.8.0 reproduced the regression savings to the cent. Forest results differed slightly.

| Forest result | Submitted | Rerun |
|---|---:|---:|
| Test ROC-AUC | 0.935671 | 0.935316 |
| Fraud flagged | 367 | 368 |
| Genuine payments challenged | 216 | 217 |
| Annual savings over regression after fees (USD) | 35,535 | 34,848 |

The cause of the difference is unresolved. Both 95% intervals include zero, so the recommendation to pilot the forest remains unchanged. The course data and full assessment solution are omitted.

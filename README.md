# AML Alert Triage on Real Bitcoin Transactions

**If a compliance team can only review a small share of transactions, which ones should it look at first, and how does it know when the model stops working?**

This project scores 203,769 real Bitcoin transactions for money laundering risk, checks the data feed before trusting it, and opens an incident when detection drops.

## Results

| | |
|---|---|
| Illicit transactions caught | **72%** while flagging only 5% of transactions |
| Alerts that were correct | **94.5%** (783 of 829) |
| Data controls | 10 of 10 passed; 5 of 5 injected faults caught |
| Incident | Opened in period 43, when detection fell from 85% to about 2% |
| Best response | Retraining plus a fixed 5% review queue: detection back up to **47%** |

Detection figures are for periods 35 to 49, which the model never saw in training. The comparison below covers periods 43 to 49.

### What happened in period 43
![Illicit transactions caught by period: most are caught through period 42, almost none from period 43 on](images/monitoring.png)

Detection collapsed in a single two-week period. Illicit transactions that used to score 0.82 on average now scored 0.08, so the model was treating them as safe. The [authors of the data set](https://arxiv.org/abs/1908.02591) link this to a dark market shutting down. I compared four responses on the periods after it:

| Response | Transactions reviewed | Illicit caught |
|---|---|---|
| Do nothing | 29 | 1.8% |
| Review the riskiest 5% | 335 | 2.4% |
| Retrain every period | 22 | 10.7% |
| **Retrain + review the riskiest 5%** | 335 | **46.7%** |

Neither fix works well alone. Retraining teaches the model the new pattern, but its scores stay too low to cross the old alert threshold, so the fixed queue is what brings those cases to a reviewer.

### Models compared

| Model | Precision | Recall | F1 |
|---|---|---|---|
| **Random forest** | 0.945 | 0.723 | 0.819 |
| Logistic regression | 0.387 | 0.328 | 0.355 |
| Isolation Forest (no labels) | 0.065 | 1.000 | 0.122 |

Isolation Forest failed here: at its best validation threshold it flagged everything. Illicit transactions in this data don't look unusual, so looking for outliers doesn't find them.

## How it works
1. **Load** the raw files into DuckDB and leave them unedited.
2. **Check the feed** with 10 SQL controls (completeness, duplicates, broken links, missing values), then break a copy on purpose to prove the controls notice.
3. **Score risk**, training on periods 1 to 34 and testing on 35 to 49. The alert threshold is set before the test periods are touched.
4. **Monitor** each period and open an incident when detection or alert volume falls below half its running average.
5. **Find the cause and test fixes.**
6. **Draft alert notes** with a language model (optional, off by default). A check rejects any draft that contains a number not in the evidence or that states guilt.

## Limits
- The monitoring also raised two medium warnings, in periods 36 and 37, when alert volume fell because there was less illicit activity to find. Alert volume alone is a noisy signal, so only a drop in detection *and* volume counts as a high incident.
- Only 23% of the transactions are labelled. Precision and recall cover labelled cases only.
- Retraining assumes the previous period's cases were confirmed in time. In practice that can take longer.
- The inputs are anonymized, so the project can show *which* inputs shifted but not what they mean.
- This is cryptocurrency data. Bank transactions would need different features and controls.

## Run it
Open `AML_Alert_Triage.ipynb` in Google Colab and choose **Runtime > Run all**. It takes about 5 to 15 minutes and downloads the data from Kaggle.

## Data and credits
[Elliptic Data Set](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set) by Elliptic. The data is not included in this repo.
Weber et al., *Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics*, 2019.

Built by Soham Ambekar with help from Claude (AI).

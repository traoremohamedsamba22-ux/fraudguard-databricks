# FraudGuard | Card fraud detection on Databricks

FraudGuard ranks unusual card payments for review. The project uses 1,852,394 synthetic Sparkov transactions, of which 9,651 (0.52%) are labeled as fraud. With such a low base rate, a system that clears every transaction would be 99.48% accurate and miss every fraud. We therefore evaluate detection coverage alongside the workload created by alerts.

## Results

| Scope | Metric | Result |
| --- | --- | ---: |
| Isolation Forest evaluation | Recall | 50.6% |
| Isolation Forest evaluation | Transactions flagged | 1.10% |
| Full scoring pipeline | Alerts | 16,869 (0.91%) |
| Full scoring pipeline | Critical alerts | 3,583 |
| Daily reporting | Days covered | 730 |

The model identified roughly half of labeled fraud cases in the evaluation. The dashboard counts alerts across the full transaction history. These two alert rates describe different populations. An alert is a request for investigation, not a confirmed case of fraud.

## Medallion architecture

| Layer | Processing | Output |
| --- | --- | --- |
| Bronze | Load Sparkov Parquet data from a Databricks volume into Delta Lake, preserving source records. | `transactions_bronze` |
| Silver | Validate transaction IDs, amounts and timestamps. Remove six empty columns and standardize types and text. | 1,852,394 rows with 17 columns |
| Features and scoring | Compute account activity over rolling time windows, then compare statistical and machine learning signals. | `transactions_scorees` with a 0–100 risk score, risk level and reason |
| Gold | Select alerts for investigation and aggregate daily indicators. | `alertes_fraude_gold` and `kpi_fraude_quotidien` |

## From transactions to risk signals

### PySpark DataFrames and rolling windows

The Silver notebook uses `drop`, `withColumn`, `cast` and `dropDuplicates` to prepare the data. Quality checks found no duplicate transaction IDs. The feature notebook partitions rows by account, orders them by transaction time and uses `rangeBetween` to compute counts and spending over 1 hour, 24 hours and 7 days. A short burst of purchases can stand out even when each individual amount looks ordinary.

### Z-score and Isolation Forest

The Z-score measures how far a payment amount is from the account's seven-day mean in units of its standard deviation. The project compared thresholds from 1.5 to 5. This gives investigators a simple explanation for unusual amounts.

Isolation Forest considers 13 features together. The model was fitted on a sample of 222,116 training transactions. The selected anomaly threshold was 0.61. MLflow tracks experiments so model settings and evaluation metrics can be compared across runs.

## Dashboard workflow

1. **Overview** — monitor alert volume, alert rate and critical cases.
2. **Investigation** — filter by risk level, category and reason, then review the highest scores first.
3. **Performance** — assess detection coverage alongside alert volume.

## Limitations

These results come from synthetic transactions. Before using the model on live payments, validate it against recent labeled data, measure false positives and confirm that investigators can handle the expected daily queue.

## Contributors

- Traoré Mohamed Samba
- Alassane Yeo

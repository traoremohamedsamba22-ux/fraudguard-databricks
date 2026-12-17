# FraudGuard | Card fraud detection on Databricks

FraudGuard ranks unusual card payments for review. The project uses 1,852,394 synthetic Sparkov transactions, of which 9,651 (0.52%) are labeled as fraud. With such a low base rate, a system that clears every transaction would be 99.48% accurate and miss every fraud. We therefore evaluate detection coverage alongside the workload created by alerts.

[Final presentation (French, PowerPoint)](docs/FraudGuard.pptx) · [Notebooks](notebooks/) · [Dashboard captures](images/)

## Results

| Scope | Metric | Result |
| --- | --- | ---: |
| Isolation Forest test set | Recall | 50.56% |
| Isolation Forest test set | Precision | 16.81% |
| Isolation Forest test set | F1 score | 25.23% |
| Isolation Forest test set | Transactions flagged | 1.10% |
| Full scoring pipeline | Alerts | 16,869 (0.91%) |
| Full scoring pipeline | Critical alerts | 3,583 |
| Daily reporting | Days covered | 730 |

On the test set, the model detected **682 of 1,349 fraud cases** and missed 667. It also flagged 3,376 legitimate payments. That amounts to about five false alarms for every fraud detected. The dashboard counts alerts across the full transaction history. These two alert rates describe different populations. An alert is a request for investigation, not a confirmed case of fraud.

![Test metrics and confusion matrix](images/performance.jpg)

## Medallion architecture

![Six dependent tasks in the FraudGuard Databricks job](images/pipeline.jpg)

| Layer | Processing | Output |
| --- | --- | --- |
| Bronze | Load Sparkov Parquet data from a Databricks volume into Delta Lake, preserving source records. | `transactions_bronze` |
| Silver | Validate transaction IDs, amounts and timestamps. Remove six empty columns and standardize types and text. | 1,852,394 rows with 17 columns |
| Features and scoring | Compute account activity over rolling time windows, then compare statistical and machine learning signals. | `transactions_scorees` with a 0–100 risk score, risk level and reason |
| Gold | Select alerts for investigation and aggregate daily indicators. | `alertes_fraude_gold` and `kpi_fraude_quotidien` |

## From transactions to risk signals

### PySpark DataFrames and rolling windows

The Silver notebook uses `drop`, `withColumn`, `cast` and `dropDuplicates` to prepare the data. Quality checks found no duplicate transaction IDs. The feature notebook partitions rows by account, orders them by transaction time and uses `rangeBetween` to compute counts and spending over 1 hour, 24 hours and 7 days. Each window ends one second before the transaction. The notebook then adds the current payment to the count and amount. A short burst of purchases can stand out even when each individual amount looks ordinary.

### Z-score and Isolation Forest

The Z-score measures how far a payment amount is from the account's seven-day mean in units of its standard deviation. The project compared thresholds from 1.5 to 5 on the validation set and selected a Z-score of 3. This gives investigators a simple explanation for unusual amounts.

Isolation Forest considers 13 features together. The model was fitted on a sample of 222,116 training transactions. The selected anomaly threshold was 0.61. The Gold layer flags payments using the Isolation Forest score and uses the Z-score to help explain the alert. The `FraudGuard_IsolationForest` MLflow run records model parameters, the feature list, the alert threshold, evaluation metrics and the fitted model.

## Dashboard workflow

1. **Overview** — monitor alert volume, alert rate and critical cases.
2. **Investigation** — filter by risk level, category and reason, then review the highest scores first.
3. **Performance** — assess detection coverage alongside alert volume.

![Executive overview of the full history](images/overview.jpg)

![Alert investigation filters and risk indicators](images/investigation.jpg)

## Reproducing the workflow

Use an isolated Databricks workspace with PySpark, Delta Lake, pandas, scikit-learn and MLflow. Set up the schema `workspace.projet3_fraude` and the volume `raw_transactions`, or adjust the configuration in each notebook. The ingestion notebook downloads the public [Sparkov dataset](https://huggingface.co/datasets/tripathyShaswata/ledgerfm-demo-sparkov). No source data or execution outputs are bundled here.

**Existing output tables can be overwritten.** Check the destination before running the notebooks in order.

1. [Bronze Ingestion](notebooks/01_Bronze_Ingestion.ipynb)
2. [Silver Data Quality](notebooks/02_Silver_Data_Quality.ipynb)
3. [Feature Engineering](notebooks/03_Feature_Engineering.ipynb)
4. [Statistical Detection](notebooks/04_Statistical_Detection.ipynb)
5. [Machine Learning](notebooks/05_Machine_Learning.ipynb)
6. [Gold Analytics](notebooks/06_Gold_Analytics.ipynb)

## Limitations

These results come from synthetic transactions. Before using the model on live payments, validate it against recent labeled data, measure false positives and confirm that investigators can handle the expected daily queue.

## Contributor

Traoré Mohamed Samba

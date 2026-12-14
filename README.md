# 📈 Stock Market Intelligence & Anomaly Detection Using AWS

## Overview

This project combines an AWS-based serverless ETL pipeline with a comparative stock market anomaly detection experiment.

The ETL pipeline automatically fetches stock market data from Yahoo Finance, processes and transforms the data using AWS Lambda, stores raw and processed records in Amazon S3, and loads the final data into Amazon RDS MySQL for analysis and visualization.

Additionally, the project evaluates statistical and machine learning techniques to identify potential anomalies in stock market data using Python.

## Architecture

### AWS Serverless ETL Architecture

```text
Yahoo Finance API
       |
       v
AWS Lambda (Extract)
       |
       v
Amazon S3 (Raw Data)
       |
       v
AWS Lambda (Transform)
       |
       v
Amazon S3 (Processed Data)
       |
       v
AWS Lambda (Load)
       |
       v
Amazon RDS (MySQL)
       |
       v
AWS Step Functions
       |
       v
Power BI Dashboard
```

## Tech Stack

- **Cloud:** AWS Lambda, Amazon S3, Amazon RDS, AWS Step Functions
- **Programming:** Python
- **AWS Integration:** Boto3
- **Database:** MySQL, PyMySQL
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, Isolation Forest
- **Statistical Analysis:** Z-Score, Interquartile Range (IQR)
- **Visualization:** Matplotlib, Power BI
- **Version Control:** Git & GitHub

## Features

### AWS ETL Pipeline

- Fetches stock market data using Yahoo Finance API.
- Stores raw JSON data in Amazon S3.
- Cleans and transforms stock market records.
- Stores processed data in Amazon S3.
- Loads processed records into Amazon RDS MySQL.
- Uses AWS Step Functions for workflow orchestration.
- Provides an interactive Power BI dashboard.

### Stock Market Anomaly Detection

The project includes a comparative experiment using three anomaly detection techniques.

**1. Z-Score (Statistical Method)**

- Identifies unusual stock price percentage changes.
- Uses an absolute Z-score threshold of 2.
- Detected 7 potential anomalies.

**2. Interquartile Range (IQR)**

- Uses quartiles and interquartile range to identify potential outliers.
- Q1: -0.71
- Q3: 0.70
- IQR: 1.41
- Lower boundary: -2.825
- Upper boundary: 2.815
- Detected 19 potential anomalies.

**3. Isolation Forest (Machine Learning Method)**

- Uses an unsupervised machine learning approach.
- Analyzes percentage change, price change and trading volume.
- Applies StandardScaler before model training.
- Uses 100 estimators and a contamination parameter of 0.05.
- Detected 8 potential anomalies.

## Experimental Results

The anomaly detection experiment used a dataset containing 145 stock records across 29 stock symbols.

| Detection Technique | Potential Anomalies |
|---|---:|
| Z-Score | 7 |
| IQR | 19 |
| Isolation Forest | 8 |

**Key Findings:**

- Z-Score identified 7 potential anomalies.
- Isolation Forest identified 8 potential anomalies.
- Both methods identified 6 common records.
- IQR identified 19 potential outliers.

These results represent potential anomalies, not confirmed unusual market events. The dataset has no labelled ground truth, so accuracy, precision and recall cannot currently be established.

**Implementation Note:** Z-Score and Isolation Forest are implemented in the Python script `anomaly_detection/detect_anomalies.py`. The IQR results were calculated separately for the comparative research experiment. The anomaly detection scripts run locally in Python and are not deployed as AWS Lambda functions.

## Anomaly Detection Visualizations

The experiment includes the following visualizations:

1. **Method Comparison:** Compares anomaly counts across detection techniques.
2. **Percentage Change vs Volume:** Visualizes potential anomalies against trading volume.
3. **Z-Score Distribution:** Displays the distribution of Z-scores with threshold boundaries.

Visualizations are stored in:

```text
anomaly_detection/visualizations/
```

## Project Structure

```text
Serverless-Stock-Market-Intelligence/
│
├── anomaly_detection/
│   ├── stock_data.csv
│   ├── stock_data_clean.csv
│   ├── detect_anomalies.py
│   ├── visualize_anomalies.py
│   ├── anomaly_results.csv
│   ├── evaluation_summary.txt
│   └── visualizations/
│
├── lambda/
│   ├── extract/
│   ├── transform/
│   ├── load/
│   └── validate/
│
├── sql/
│   └── create_table.sql
│
├── state_machine/
├── docs/
├── screenshots/
├── powerbi/
├── README.md
└── requirements.txt
```

## Running the Anomaly Detection Experiment

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the detection script:

```bash
python anomaly_detection/detect_anomalies.py
```

Generate visualizations:

```bash
python anomaly_detection/visualize_anomalies.py
```

The detection script generates:

```text
anomaly_detection/anomaly_results.csv
```

The visualization script saves charts in:

```text
anomaly_detection/visualizations/
```

## Power BI Dashboard

The project includes an interactive Power BI dashboard connected to Amazon RDS MySQL for stock market analysis and visualization.

![Stock Market Dashboard](screenshots/Dashboard.png)

## Limitations

- The anomaly detection dataset contains only five processing timestamps per stock.
- No labelled ground truth is available for model validation.
- Detected anomalies are potential outliers and require further investigation.
- Repeated observations may affect interpretation.
- The anomaly detection scripts currently execute locally rather than through AWS Lambda.
- IQR was evaluated separately and is not yet included in the main detection script.

## Future Improvements

- Implement IQR as an executable Python detection module.
- Expand the historical stock market dataset.
- Introduce labelled datasets for better model evaluation.
- Automate ETL execution using Amazon EventBridge.
- Implement monitoring using Amazon CloudWatch.
- Add anomaly notifications using Amazon SNS.
- Explore Infrastructure as Code using Terraform.

## Author

**Yashashwani Singh**

B.Tech – Artificial Intelligence & Data Science

GitHub: [yashashwanisingh](https://github.com/yashashwanisingh)

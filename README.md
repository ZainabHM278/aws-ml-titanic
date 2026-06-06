# Titanic Survival Prediction — AWS ML Pipeline

A complete end-to-end machine learning project built on AWS, predicting Titanic passenger survival using XGBoost. Built as part of AWS ML Engineer Associate (MLA-C01) exam preparation.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Store raw data, processed data, model artifacts |
| Amazon SageMaker Studio | JupyterLab environment for ML development |
| Amazon SageMaker Endpoint | Real-time inference endpoint |
| AWS Lambda | Serverless function to invoke endpoint |
| Amazon API Gateway | Public REST API |
| Amazon CloudWatch | Endpoint monitoring and alarms |
| AWS IAM | Roles and permissions |

## Model Performance

- **Algorithm**: XGBoost (binary:logistic)
- **Validation Accuracy**: 82.1%
- **Validation AUC**: 0.8477

## API Usage

POST https://dnsms0tdi2.execute-api.eu-north-1.amazonaws.com/prod/predict

## Key Learnings

- SageMaker Training Jobs require target column first, no header row for built-in XGBoost
- SageMaker endpoints expect model artifacts as model.tar.gz
- Lambda needs AmazonSageMakerFullAccess permission to call endpoints
- CloudWatch automatically collects SageMaker endpoint metrics
- Always delete endpoints after use to stop billing

## Author
Zainab — AWS ML Engineer Associate candidate

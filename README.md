# About the Dataset

## 1. Context

This dataset is designed for predicting server response time using regression techniques. It contains information about server configurations, workload conditions, resource utilization, and request characteristics.

The dataset is used to investigate how different server-related factors influence response time and to compare regression approaches, including Ordinary Least Squares (OLS), Batch Gradient Descent, and Polynomial Regression.

## 2. Dataset Description

- **Number of rows:** 2,400
- **Number of columns:** 15
- **Target variable:** `avg_response_time_ms`
- **Problem type:** Regression

## 3. Column Descriptions

| Column | Description |
|---|---|
| `sample_id` | Unique sample identifier; not used as a predictive feature. |
| `server_type` | Virtual machine size: small, medium, or large. |
| `cpu_cores` | Number of CPU cores allocated to the server. |
| `ram_gb` | Amount of RAM allocated to the server, in GB. |
| `hour_of_day` | Hour when the measurement was taken (0–23). |
| `is_weekend` | Indicates whether the measurement was taken on a weekend (1 = Saturday or Sunday, 0 = weekday). |
| `requests_per_sec` | Number of incoming HTTP requests per second. |
| `active_users` | Number of active logged-in users. |
| `concurrent_connections` | Number of simultaneous open connections. |
| `cache_hit_rate` | Fraction of requests served from cache (0–1). |
| `db_queries_per_request` | Average number of database queries executed per request. |
| `avg_payload_kb` | Average response payload size in kilobytes (KB). |
| `cpu_utilization_pct` | CPU utilization percentage. |
| `memory_utilization_pct` | Memory utilization percentage. |
| `avg_response_time_ms` | **Target variable:** Average server response time in milliseconds (ms). |

## 4. Target Variable

The prediction target is `avg_response_time_ms`, which represents the average time taken by the server to respond to incoming requests.

The regression models use the available server configuration, workload, and resource utilization features to estimate this response time.

## 5. Dataset Usage

The dataset is used for the following tasks:

- Exploring relationships between server characteristics and response time.
- Implementing Linear Regression using the Normal Equation and Batch Gradient Descent.
- Investigating the effects of feature scaling and learning rates on gradient descent convergence.
- Comparing Linear Regression, Polynomial Regression, and Log-Transformed Target Regression.
- Evaluating model performance using RMSE, R², and Adjusted R².
- Analyzing residuals to assess regression assumptions.

# AAVAIL revenue forecasting (AI workflow capstone)

Business goal: predict the revenue of the next 30 days, for one country or all countries,
so managers can stop estimating it by hand.

Testable hypotheses: (1) a trained model has a lower MAE than repeating the last 30 days;
(2) accuracy differs by country.

## Run
    pip install -r requirements.txt
    python run_tests.py      # all unit tests, one script
    python train.py          # ingest, compare models, save prod-*.joblib
    python eda.py            # plots in reports/
    python app.py            # http://localhost:8080

## Docker
    docker build -t aavail .
    docker run -p 8080:8080 aavail

## API
    curl localhost:8080/health
    curl -X POST localhost:8080/predict -H "Content-Type: application/json" -d '{"country":"all","date":"2019-08-01"}'
    curl -X POST localhost:8080/predict -H "Content-Type: application/json" -d '{"country":"united_kingdom","date":"2019-08-01"}'
    curl -X POST localhost:8080/predict -H "Content-Type: application/json" -d '{"country":"each","date":"2019-08-01"}'
    curl -X POST localhost:8080/train -H "Content-Type: application/json" -d '{"test":true}'
    curl localhost:8080/logs/predict
    curl localhost:8080/monitor?country=all

`all` means the combined total; `each` returns every country model.

## Peer review checklist
| Question | Where |
|---|---|
| API unit tests | tests/test_api.py |
| Model unit tests | tests/test_model.py |
| Logging unit tests | tests/test_logger.py |
| Single test script | run_tests.py |
| Performance monitoring | cslib/monitor.py, GET /monitor |
| Tests isolated from production | tests/helpers.py (temporary data, models, logs; test- prefix) |
| API, one and all countries | app.py, POST /predict |
| Data ingestion function | cslib/ingest.py |
| Multiple models compared | cslib/model.py, reports/model_comparison.csv |
| EDA visualisations | eda.py, reports/eda_*.png (shown below) |
| Docker | Dockerfile |
| Model vs baseline plot | reports/model_vs_baseline.png, reports/production_model_vs_baseline.png |

## Method
Four regressors (ridge, random forest, extra trees, gradient boosting) and a baseline are compared
with a time-ordered train/validation/test split and 30-day gaps. The lowest validation MAE wins,
per country; the baseline is kept if nothing beats it. The winner is then refitted on all training data.

## Findings and limits
For all countries combined, ridge beats the baseline on the test period and on unseen production data.
It does not win everywhere: for some countries (for example Hong Kong, Norway, Spain) the model chosen
on validation does worse than the baseline on test. Those series need more data or other features.

## Results
![](reports/model_vs_baseline.png)
![](reports/production_model_vs_baseline.png)

## EDA
![](reports/eda_daily_revenue.png)
![](reports/eda_top_countries.png)
![](reports/eda_weekday.png)
![](reports/eda_correlation.png)

Data: course files from the AAVAIL capstone repository.

# Hi, I'm Osher
Junior Data Engineer · B.Sc. Computer Science & Statistics/Data Science, HUJI (2026)

**Stack:** Python · SQL · pandas · Airflow · dbt · Docker · FastAPI · GCP · GitHub Actions

## Projects
| Project | What it shows | Stack |
|---|---|---|
| [discord-ingest](https://github.com/Ohhh-Sure/discord-ingest) | Incremental, duplicate-free ingestion pipeline + REST API, deployed on GCP with CI/CD | Python, FastAPI, BigQuery, Cloud Run, GitHub Actions |
| [Plant Transpiration Forecasting](https://github.com/Ohhh-Sure/Projects/blob/main/Plant_Forecasting.pdf) | Research project with the HUJI Faculty of Agriculture: forecast tomato-plant transpiration from 6 years of 3-minute greenhouse sensor data (275 plants). Built a cleaning pipeline (outlier removal, gap imputation, downsampling), used experiment-level splits to prevent data leakage, and compared 5 model families. A CGRU + XGBoost residual-boosting ensemble reached MAE 0.12 vs 0.19 for Prophet, and prediction errors separated healthy from unhealthy plants. | Python, XGBoost, Prophet, LSTM/CGRU ([framework]), SHAP |
| [Anime Clusters & Recommendations](https://github.com/Ohhh-Sure/Projects/blob/main/Anime%20Cluster%20Analysis.pdf) | Team of 3: processed a 15 GB MyAnimeList dataset (>95% sparse) into 13 spectral clusters, validated by a survey of 29 fans (43% accuracy vs 20% chance, p < 0.000001). Built a user-based collaborative-filtering recommender with a web demo. | Python, [libraries], spectral clustering, k-means, collaborative filtering, [web framework] |

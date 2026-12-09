# Kirill Masaev

**Data engineering · Analytics infrastructure · Data quality**

I’m a data engineer at Kontur. I build and migrate the pipelines behind analytical data marts, and check that downstream calculations stay accurate after a change.

[![Kontur](https://raster.shields.io/badge/Kontur-Data%20Engineer-0066FF.png?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHJ4PSI0IiBmaWxsPSIjMjIyMjIyIi8%2BPHBhdGggZD0iTTQuMjMxNSA0Ljg4NTcxSDIuNTc1NzhMMy44NzU2NiAzTDYuMDE0MTMgMy4wMDAwOVY2Ljk4Nkg3LjU5MDk2TDEwLjU4OTggMy4wMDAwOUgxMi42OTI5TDkuMDk3ODggNy43MzIzMUwxMi44NDk3IDEzSDEwLjc0NjZMNy41NzY5NyA4LjUzNTAzSDYuMDE0MTNWMTNINC4yMzE1VjQuODg1NzFaIiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D)](https://kontur.ru/)
[![Telegram](https://img.shields.io/badge/Telegram-%40kirill__masaev-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/kirill_masaev)
[![Habr](https://img.shields.io/badge/Habr-KirillMasaev-65A3BE?style=flat-square&logo=habr&logoColor=white)](https://habr.com/ru/users/KirillMasaev/)
[![Kaggle](https://img.shields.io/badge/Kaggle-kirillmasaev-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/kirillmasaev)
![Yekaterinburg](https://img.shields.io/badge/Yekaterinburg-RU-263238?style=flat-square)

## What I work on

- **Warehouse pipelines and data marts.** I build and test dbt models, orchestrate them with Airflow, and work with PostgreSQL and Greenplum.
- **Production migrations.** I break migrations into stages and write utilities to backfill historical data into the warehouse.
- **Data quality.** I investigate discrepancies across sources and transformations, then validate calculations in downstream marts.
- **Data for AI services.** I help prepare data marts and caches for a service that summarizes customer interactions into reports for account managers.

## Toolbox

**ML & modeling**

![Python](https://img.shields.io/badge/Python-2f363d?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2f363d?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2f363d?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-2f363d?style=flat-square&logo=scikitlearn&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-2f363d?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-2f363d?style=flat-square)

**Data platform**

![SQL](https://img.shields.io/badge/SQL-2f363d?style=flat-square)
![Trino](https://img.shields.io/badge/Trino-2f363d?style=flat-square&logo=trino&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-2f363d?style=flat-square)
![Airflow](https://img.shields.io/badge/Airflow-2f363d?style=flat-square&logo=apacheairflow&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2f363d?style=flat-square&logo=postgresql&logoColor=white)
![Greenplum](https://img.shields.io/badge/Greenplum-2f363d?style=flat-square)
![ClickHouse](https://img.shields.io/badge/ClickHouse-2f363d?style=flat-square&logo=clickhouse&logoColor=white)
![S3](https://img.shields.io/badge/S3-2f363d?style=flat-square)

**Engineering and analytics**

![Git](https://img.shields.io/badge/Git-2f363d?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2f363d?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2f363d?style=flat-square&logo=githubactions&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-2f363d?style=flat-square&logo=gitlab&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-2f363d?style=flat-square&logo=fastapi&logoColor=white)
![Poetry](https://img.shields.io/badge/Poetry-2f363d?style=flat-square&logo=poetry&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-2f363d?style=flat-square&logo=pytest&logoColor=white)
![mypy](https://img.shields.io/badge/mypy-2f363d?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude%20Code-2f363d?style=flat-square&logo=claudecode&logoColor=white)
![Superset](https://img.shields.io/badge/Superset-2f363d?style=flat-square&logo=apachesuperset&logoColor=white)

## How I work

- **Start with a baseline.** I record warehouse load before a change so I can measure its impact after rollout.
- **Treat reconciliation as part of the rollout.** I check that loaded data matches its sources and use execution logs to trace any differences.
- **Document the steps other teams will repeat.** I write migration guides so colleagues can move their own pipelines independently.

I’m developing my skills in Spark performance tuning and in designing pipelines with data freshness checks and clear recovery procedures.

Happy to talk about data warehouse architecture, migrations, and data quality. [Telegram](https://t.me/kirill_masaev)

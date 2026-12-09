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

- **Languages** — SQL, Python
- **Transformations and orchestration** — dbt, Apache Airflow
- **Databases** — PostgreSQL, Greenplum, ClickHouse
- **Engineering and analytics** — GitLab, Apache Superset

## How I work

- **Start with a baseline.** I record warehouse load before a change so I can measure its impact after rollout.
- **Treat reconciliation as part of the rollout.** I check that loaded data matches its sources and use execution logs to trace any differences.
- **Document the steps other teams will repeat.** I write migration guides so colleagues can move their own pipelines independently.

I’m developing my skills in Spark performance tuning and in designing pipelines with data freshness checks and clear recovery procedures.

Happy to talk about data warehouse architecture, migrations, and data quality. [Telegram](https://t.me/kirill_masaev)

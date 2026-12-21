# dbt_pipelines

이 저장소의 단일 dbt 프로젝트다. 엔진은 k8s Trino(`profiles.yml`의 `dev` 타깃)이고,
데이터셋별 모델은 `models/<dataset>/`에 둔다.

- 규칙·타깃·주의사항: [dbt 컨벤션](../../../../docs/conventions/dbt.md)
- 실행: Airflow가 빌드하는 모델은 Cosmos dbt DAG가 맡는다([Airflow 컨벤션](../../../../docs/conventions/airflow.md)).
  Dagster가 빌드하던 모델(철거 — #337)은 호스트 venv에서 수동으로 돌린다([setup](../../../../docs/setup.md) §5).

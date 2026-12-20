# dbt 프로젝트와 호스트 도구 환경

이 디렉터리에는 dbt 프로젝트(`dbt_pipelines/`)와 호스트에서 dbt CLI·노트북·린트를 돌리는 Python 환경
(`pyproject.toml`)이 있다.

- Dagster 코드 로케이션은 #337에서 철거했다. 경로 이름(`dagster/`)은 Airflow 이미지 빌드와 CI가
  dbt 프로젝트를 이 경로로 가리켜 그대로 두었다.
- dbt는 Airflow(Cosmos)가 k8s Trino에서 돌린다. 규칙은 [dbt 컨벤션](../../../docs/conventions/dbt.md),
  실행 전제는 [환경 세팅](../../../docs/setup.md)이다.
- 노트북 실행은 [노트북 안내](../../../notebooks/README.md)다.

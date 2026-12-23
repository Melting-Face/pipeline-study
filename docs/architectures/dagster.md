# Dagster (아키텍처 · 프로젝트 관점) — 철거 기록

## 이 프로젝트에서의 역할

철거됨(#337) — 마지막 판본은 커밋 `ea3aee9`

호스트에서 돌던 오케스트레이터였다. 동결 데이터셋(PhysioNet·USGS·Polygon 뉴스·FRED·주식예측)의 적재·dbt 자산,
Iceberg 유지보수 잡, Spark·Flink 트리거 자산을 정의했다. 클러스터 안 오케스트레이션과 새 데이터셋은
[Airflow](airflow.md)가 맡는다.

## 철거로 바뀐 것

| 무엇 | 철거 뒤 |
| --- | --- |
| 정의(`dagster_project`)·테스트·`dagster.yaml`·`workspace.yaml`·Dockerfile·`compose.yml` | 삭제. CI `defs`(mypy) 잡도 삭제 |
| dbt 프로젝트(`dagster/dockerfile.d/src/dbt_pipelines`) | 경로 유지. Dagster가 빌드하던 모델은 남고 실행은 수동이다 |
| Iceberg 유지보수 잡 | 수동 절차 — [operations.md](../operations.md) §2-2 |
| 적재된 테이블·S3 `raw/` | 보존(DROP·삭제 없음). 상태는 [데이터셋 허브](../dataset_schema.md) |
| 호스트 메타 Postgres 데이터(`./postgres/data`) | 저장소 밖 로컬 데이터 — 정리는 소유자가 정한다 |

## 마지막 판본

본문(어떻게 도나 · 왜 호스트 실행인가 · 대안 비교 · 원격 컴퓨트 트리거 · 운영 메모의 run 고아·두 DB 두 계정 ·
`.dockerignore`)은 철거 직전 커밋에 남아 있다.

- [docs/architectures/dagster.md @ ea3aee9](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/docs/architectures/dagster.md)
- 코딩 규칙: [docs/conventions/dagster.md @ ea3aee9](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/docs/conventions/dagster.md)

## 교훈

- [Dagster 오케스트레이션 — 에러 없이 사라진 에셋들](../../wiki/dagster-orchestration.md)
- [Dagster 파티션 — 날짜를 키로 삼을 때 어긋나는 것들](../../wiki/dagster-partitions.md)

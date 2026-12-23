# Dagster 코딩 규칙 — 철거 기록

Dagster는 철거됐다(#337). 이 문서의 규칙은 집행 대상이 아니다.
새 적재·DAG 규칙은 [airflow.md](airflow.md), dbt 규칙은 [dbt.md](dbt.md)가 정본이다.

## Dagster보다 오래 사는 규칙의 자리

| 규칙 | 지금의 정본 |
| --- | --- |
| raw 멱등 — 사이드카 `<key>.sha256`, 쓰기 순서는 데이터 → 사이드카 | `images/airflow/dags/lakehouse/s3raw.py`(`put_gzip_with_sidecar`) · [airflow.md](airflow.md) §3 |
| 원천 접속은 켜기 전에 프로브로 확인(PhysioNet `scripts/physionet_access_probe.py`) | [security.md](../security.md) §0-2 |
| dbt가 만들지 않는 테이블은 `source()`로 참조 | [dbt.md](dbt.md) |
| 카탈로그 이름 `iceberg` · S3 체크섬 `when_required` | [k8s.md](k8s.md) §11 · [k8s/checksum.md](k8s/checksum.md) |
| 저장 UTC · 표시 KST | [timezone.md](timezone.md) |
| DUA 데이터셋의 재식별 금지·소규모 셀 마스킹 | [security.md](../security.md) · [analysis.md](analysis.md) |

## 마지막 판본

함수+데코레이터 에셋, `deps` 함수 객체, 머티리얼라이즈 메타데이터, 프로젝트 구조, `@dbt_assets` 셀렉터, 잡·스케줄,
파티션, K8s in-cluster 배포 기록은 철거 직전 커밋에 남아 있다.

- [docs/conventions/dagster.md @ ea3aee9](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/docs/conventions/dagster.md)
- 아키텍처 기록: [architectures/dagster.md](../architectures/dagster.md)

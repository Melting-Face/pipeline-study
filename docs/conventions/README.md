# 코딩·운영 컨벤션 (conventions)

이 프로젝트의 **규칙 정본**이 모여 있는 디렉터리다. 규칙은 두 축으로 나뉜다 —
**파이프라인**(적재·변환 정의: `airflow.md`·`dbt.md`, 동결 경로 `dagster.md`)과 **분석**(해석·결론: `analysis.md`).
각 규칙의 정본은 **여기 한 곳**이며,
[`AGENTS.md`](../../AGENTS.md)와 [`CLAUDE.md`](../../CLAUDE.md)는 런타임별 요약/인덱스,
[`docs/README.md`](../README.md)는 전체 문서 목차다.
규칙을 바꿀 때의 동기화 체인은 [`doc-sync.md`](../doc-sync.md)를 따른다.

## 목차

| 문서 | 다루는 것 | 대표 규칙 |
| --- | --- | --- |
| [`general.md`](general.md) | 공통 코딩·커밋·비밀정보 | Conventional Commits · pre-commit · 비밀정보 취급 |
| [`python.md`](python.md) | Python 스타일 | ruff(4칸·88자) · `scripts/`는 **절차형**(단일 `main`) · PEP 723 |
| [`git.md`](git.md) | git 워크플로 | 브랜치 전략 · **논리적 커밋 단위** · 커밋 대상/금지 · **머지 후 브랜치 자동 삭제 3층** |
| [`git/worktree.md`](git/worktree.md) | 병렬 세션 | **세션별 worktree**(가드 집행 범위) · 생성 절차 · 링크 자산 · `.venv` 반쪽 격리 · 정리 |
| [`dagster.md`](dagster.md) | Dagster 정의 | **함수+데코레이터**(클래스 지양) · 에셋 명시 분리 · 머티리얼라이즈 메타데이터 |
| [`dbt.md`](dbt.md) | dbt 모델 | `source()` 매핑 · 메달리온은 kind/tag로 · `fqn:` 셀렉터 |
| [`data-quality.md`](data-quality.md) | 데이터 품질 | 품질 **6차원**과 강제 지점 · 실패 시 **차단/경고/관측** 3등급 · **보증하지 않는 것**을 함께 선언 |
| [`analysis.md`](analysis.md) | 분석(gold·노트북·리포트) | **3층 분리**(gold/노트북/리포트) · 결론 수치는 모델 경유 · 셀 출력 커밋 금지 |
| [`publishing.md`](publishing.md) | 외부 공개(블로그·공유자료) | **공개는 커밋보다 강한 기준** · 소규모 셀(<5) 마스킹 · **발행은 사람이** · `reviewer` 보안 점검(E) 게이트 |
| [`airflow.md`](airflow.md) | Airflow DAG(새 데이터셋 · Dagster 이관분) | **새 데이터셋은 Airflow 전용** · 로직은 `lakehouse`·DAG는 배선 · 이관분의 두 벌 공존은 패리티 테스트 · Cosmos `fqn:` 완전 일치 |
| [`docker.md`](docker.md) | Compose·Dockerfile | YAML 앵커 · `latest` 금지 · healthcheck + `depends_on` · `profiles` |
| [`k8s.md`](k8s.md) | Kubernetes | kind on Podman · requests/probe · 로컬 레지스트리 · Dagster는 클러스터에 두지 않는다 |
| [`k8s/cnpg.md`](k8s/cnpg.md) | CNPG Postgres | 카탈로그·메타 DB · 선언 롤 · 백업 · PVC 제약 |
| [`monitoring.md`](monitoring.md) | 관측·모니터링 | **관측 수단 등록 의무**("안 둔다"도 선언) · 계측 대상 없는 수집기 금지 · **관측 경로 생존 확인**(원칙 7 운영판) · 수치는 시각·분모·도구·**단위** 병기 |
| [`terraform.md`](terraform.md) | IaC(도입) | 스택 단위 · 버전 고정 + lock 커밋 · `terraform fmt`(2-space 예외) |
| [`timezone.md`](timezone.md) | 타임존 | **저장 UTC · 표시/스케줄 KST** · tz-aware 강제(ruff `DTZ`) |
| [`agents.md`](agents.md) | 에이전트 오케스트레이션 | **2계층**(supervisor → worker) · 워커 5종 · 게이트 2단 · 저널 · 남은 강제 수단 |
| [`codex.md`](codex.md) | Codex 런타임 구성 | Claude와 분리된 `AGENTS.md` · subagents · sandbox · rules · hooks · skills |

## 읽는 순서

1. 처음이면 [`general.md`](general.md) → 작업할 영역 문서 1개.
2. **AI 세션으로 작업한다면** [`agents.md`](agents.md)를 먼저 읽는다 — 계층·게이트·기록 의무가 거기 있다.
3. 규칙을 **바꾸려면** [`doc-sync.md`](../doc-sync.md)의 동기화 체인을 먼저 확인한다.

## 원칙

- **정본은 한 곳.** 다른 문서는 요약하고 이 디렉터리를 링크한다.
- **도구로 강제 가능한 규칙의 정본은 도구 설정 파일**이다(`pyproject.toml`의 `[tool.ruff.*]` 등).
  문서는 그 설정의 **의도**를 설명할 뿐 값을 중복 정의하지 않는다.
- **코드·설정과 문서가 어긋나면 코드/설정이 사실**이다. 문서를 코드에 맞춘다(반대 아님).

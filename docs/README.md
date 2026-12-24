# pipeline-study 문서

이 저장소는 **같은 레이크하우스를 여러 스택으로 구현·교체하며 비교하는 학습 대상**이고,
보안·DB 데이터셋의 분석 질문은 **그 소재**다. 교체 이력은 루트 [`README.md`](../README.md), 질문과
데이터셋 상태는 [데이터셋 허브](dataset_schema.md), 답을 내는 규칙은 [분석 컨벤션](conventions/analysis.md)에 있다.

> **누가 읽는가 — 검토자와 학습자**
> `README.md`·`docs/`의 독자는 둘이다 — **위층은 검토자**(무엇을 왜 만들었나를 몇 분에),
> **아래층·`docs/`는 학습자**(클론해 자기 환경에서 돌리고 고친다).
> 그래서 여기 있는 문장은 **남의 환경에서도 참**이어야 한다 — 호스트 절대경로·개인 머신
> 스펙·계정명은 담지 않는다. 저장소를 **모르는 사람**이 읽는 [`posts/`](posts/README.md)와
> `wiki/`는 독자도 반출 통제도 다르다([publishing](conventions/publishing.md)).

이 허브는 독자별 4칸이다 — **① 둘러보기 → ② 따라 하기 → ③ 기여자·에이전트용 규칙 → ④ 결정 기록**.

## 처음 왔다면

1. 검토자라면 [**① 둘러보기**](#1-둘러보기) — [전체 아키텍처 / 데이터 흐름](architectures/overview.md)에서
   무엇이 어디서 도는가를 본다
2. 학습자라면 [**② 따라 하기**](#2-따라-하기) — [**환경 세팅**](setup.md)이 사전 요구 도구부터
   검증·회수까지의 절차 정본이다
3. 왜 이렇게 결정했는가는 [코딩 철학](philosophy.md)과 [**④ 결정 기록**](#4-결정-기록)

## 1. 둘러보기

기술별 **역할 + 결정 관점**(채택 이유·대안 비교). 인덱스는 [architectures/](architectures/README.md).

| 문서 | 역할 | 다루는 결정 |
| --- | --- | --- |
| [전체 아키텍처](architectures/overview.md) | 현행 배치와 데이터 흐름 | Airflow · dbt · Trino · Iceberg · SeaweedFS 스택, gold → Discord 발신 |
| [Airflow](architectures/airflow.md) | 클러스터 안 오케스트레이터 — 보안 데이터셋의 적재·dbt 변환·알림 발신을 실행한다 | 클러스터 안 정기 실행 주체 · executor · 메타 DB 위치 |
| [Dagster](architectures/dagster.md) | 철거됨(#337) — 마지막 판본은 커밋 `ea3aee9` | 배치 결정 기록(in-cluster 철거 → 호스트 → 전체 철거) |
| [Trino](architectures/trino.md) | silver/gold 변환 — dbt가 k8s Trino에서 SQL을 실행하고, Trino는 Iceberg 유지보수도 맡는다 | 채택(재설계의 제거 결정 번복) |
| [Spark](architectures/spark.md) | 대용량 배치 엔진 — Spark Operator가 `SparkApplication`을 실행한다 | 재설계 컴퓨트 |
| [Flink](architectures/flink.md) | 스트림 엔진 PoC — Iceberg 스트리밍 읽기, 세션 클러스터는 쓸 때만 띄운다 | 재설계 컴퓨트 |
| [Kubernetes](architectures/k8s.md) | 로컬 단일 노드 플랫폼 — kind on Podman | 로컬 K8s 플랫폼 |
| [ArgoCD](architectures/argocd.md) | `gitops/`의 선언으로 클러스터 앱을 수렴시킨다 | GitOps 채택 근거와 기각한 대안(Headlamp 대체 포함) |
| [오브젝트 스토리지](architectures/storage.md) | S3 호환 오브젝트 스토리지 — 클러스터 밖 컨테이너(Terraform 스택 A) | 교체 검토의 동기는 **정확성 축 하나**, 판정 수단은 실측 프로브 |
| [Terraform](architectures/terraform.md) | 스택 A(클러스터·S3) · 스택 B(ingress·ArgoCD) | 폭발반경 기준 스택 분할 |
| [오퍼레이터 3종](architectures/operators.md) | Spark·Flink·CNPG 오퍼레이터 — CR 한 장으로 엔진과 카탈로그 DB를 선언한다 | **왜 셋 중 둘만 전용 이미지를 굽는가**(판단축은 런타임의 확장 적재 방식) |
| [모니터링·관측](architectures/monitoring.md) | 클러스터 안 메트릭 수집 | Grafana·Loki 등을 **지금 쓰지 않는 이유**, Robusta의 **채택 선행조건** |
| [Docker](architectures/docker.md) | 컨테이너 이미지 빌드 — Airflow·Spark·Flink·Kafka Connect 러너 이미지를 굽는다(compose는 철거) | 이미지 빌드 채택, compose 철거(#337) |
| [OCI + Terraform + k3s](architectures/oci.md) | 쓰지 않는다(보류) — 대신 로컬 kind on Podman | 클라우드 이행 경로 |
| [Kafka](architectures/kafka.md) | 쓰지 않는다 — 대신 Iceberg bronze 스트리밍 읽기가 스트림 소스다 | 미도입 유지. 근거 인덱스와 재검토 트리거 |
| [DuckDB](architectures/duckdb.md) | 쓰지 않는다 — 대신 조회 엔진은 k8s Trino | 인프로세스 OLAP 미채택 |

## 데이터셋 · 분석

- [**데이터셋 허브**](dataset_schema.md) — 데이터셋 축 결정(보안·DB, 분석 질문 3개), 유지·동결·판정만 범주,
  데이터셋별 용도·오케스트레이터·도달 계층 표. 원천 스키마 하위 문서의 색인도 여기 있다
- ↳ 유지: [NVD 취약점](dataset_schema/nvd.md) · [GeekNews](dataset_schema/geeknews.md) ·
  [Discord 발신 기록](dataset_schema/alerts.md) · [GitHub 트렌드](dataset_schema/github-trending.md)
- ↳ 동결: [PhysioNet(SOFA→Sepsis-3)](dataset_schema/physionet.md) · [USGS 수문](dataset_schema/usgs-water.md) ·
  [주식예측 실버](dataset_schema/stock-forecast.md) 외 — 전체는 허브 색인
- [분석 컨벤션](conventions/analysis.md) — 규칙 정본
- [`notebooks/README.md`](../notebooks/README.md) — Jupyter Lab 실행·Trino 접속·셀 출력 통제
- 리포트는 `docs/analyses/<NN>-<slug>.md`에 쌓는다

## 외부 공개

같은 결론이라도 **독자가 다르면 기준이 다르다.** `analyses/`는 저장소를 **아는 사람**이,
`posts/`는 **모르는 사람**이 읽는다. 공개는 커밋보다 강한 기준이고, **발행은 사람이 한다.**

- [외부 공개 컨벤션](conventions/publishing.md) — 규칙 정본
- [`docs/posts/README.md`](posts/README.md) — 공개 산출물 디렉터리 규약

## 2. 따라 하기

| 문서 | 내용 |
| --- | --- |
| [환경 세팅](setup.md) | 절차 정본 — 사전 요구·기동·검증·회수·함정 |
| ↳ [로컬 Kubernetes 손으로 올리기](setup/local-k8s.md) | 층별 podman·terraform·kubectl 명령, 생기는 것·확인·단축, 내리기 |
| ↳ [시장 데이터 키 발급](setup/market-data-keys.md) | 외부 API 키 절차·무료 플랜 한계·**재배포 금지**·뉴스 축 폴백 |
| [노트북](../notebooks/README.md) | Jupyter Lab 실행·Trino 접속·셀 출력 통제 |
| [환경변수·운영 정책](operations.md) | `.env` 소비처와 전파 체인, 보존 정책·Iceberg 유지보수, 토큰 비용 계측, 클러스터 재생성 |
| [리소스 산정](resource-sizing.md) | 호스트 자원에 따른 서비스 옵션 조정 |

## 3. 기여자·에이전트용 규칙

### 코딩 규칙 (conventions)

인덱스와 읽는 순서는 [conventions/README.md](conventions/README.md).

| 문서 | 내용 |
| --- | --- |
| [공통](conventions/general.md) | 언어·들여쓰기·커밋 메시지·릴리스·pre-commit·**문서 작성 규약** |
| [Git 워크플로](conventions/git.md) | 브랜치·커밋 단위·**worktree 의무화**(루트는 읽기 전용) |
| [Python](conventions/python.md) | ruff·타입 힌트·예외·의존성·스크립트 절차형 |
| [Airflow](conventions/airflow.md) | **새 데이터셋은 Airflow 전용** · 로직은 `lakehouse` 순수 패키지, DAG는 배선 · 무변경 스킵 마커 |
| [Dagster](conventions/dagster.md) | 철거 기록(#337) — 살아남은 규칙이 옮겨 간 위치 |
| [dbt](conventions/dbt.md) | 레이어링·네이밍·테스트·sqlfluff·**방언 흡수** |
| [데이터 품질](conventions/data-quality.md) | 품질 6차원·실패 시 **차단/경고/관측** 3등급·보증 범위 |
| [분석](conventions/analysis.md) | gold / 노트북 / 리포트 **3층 분리**와 배치 기준 |
| [외부 공개](conventions/publishing.md) | 공개는 커밋보다 강한 기준. 소규모 셀 마스킹·DUA·출처 등급 |
| [타임존](conventions/timezone.md) | 저장 UTC / 표시·스케줄 KST |
| [테스트](test.md) | 테스트 계층과 우선순위 |
| [수동 관문](test/manual-gates.md) | 실인프라·외부 서비스에 붙는 관문 5절 · **관문마다 다른 종료 코드** |
| [Docker](conventions/docker.md) | 앵커·태그 고정·healthcheck·`deploy.resources`·profiles |
| [관측·모니터링](conventions/monitoring.md) | 서비스 추가 시 **관측 수단 등록 의무** |
| [Kubernetes](conventions/k8s.md) | 워크로드·requests/limits·probe·RBAC·Operator·Ingress |
| [CNPG Postgres](conventions/k8s/cnpg.md) | 카탈로그·메타 DB · 선언 롤 · 백업 · PVC 제약 |
| [aws-chunked 체크섬](conventions/k8s/checksum.md) | SeaweedFS 호환 env · **SDK 버전 경계** · 오진 갈래 |
| [컨테이너 PID 상한](conventions/k8s/pids.md) | kind on podman 노드의 PID 상한 · 값의 단일 출처 |
| [Issue 규약](conventions/issue.md) | 공개 판정 먼저 · 라벨 2축(`area:*`·`prio:*`) |
| [Terraform/IaC](conventions/terraform.md) | 스택 구조·버전 고정·state 커밋 금지 |
| [에이전트 오케스트레이션](conventions/agents.md) | AI 세션 2계층·권한·게이트·저널 |
| [Codex 에이전트 구성](conventions/codex.md) | Claude와 분리된 Codex 지침·워커·권한·hook·스킬 운영 |

### 보안 · 리스크 · 도구

| 문서 | 내용 |
| --- | --- |
| [리스크 관리 규약](risk.md) | 분류 4축·등급의 **가역성 축**·비가역 작업 한 벌·**사후 인시던트 대응** |
| [보안·데이터 거버넌스 **정책**](security.md) | ISMS-P·의료데이터 규제 매핑, 통제 방침과 보증 범위 |
| ↳ [그 밖의 데이터셋 판정](security/datasets.md) | §0-1 — 데이터셋별 개인정보·재배포 판정과 재검토 트리거 |
| [Agent Skills](skills.md) | 설치된 스킬별 **용도 안내**(카테고리별 표) |
| ↳ [스킬 통제 규칙](skills/governance.md) | 출처 등급·설치 절차·워커 배선·C등급 단서 |
| ↳ 인벤토리 실측 | **볼트로 이관** — `$OBSIDIAN_VAULT/status/skills-inventory.md`(스냅샷·비공개) |

> **보안 실태는 이 저장소에 없다.** 저장소가 공개이고 이 경로가 GitHub Security Policy 페이지의
> 탐색 대상(`.github/` → 루트 → `docs/`)이라, 미비점 목록이 첫 화면이 될 수 있다.
> 현행 실태는 `$OBSIDIAN_VAULT/security/posture.md`에 둔다.

### 핵심 원칙 요약

> 가치(왜)는 [코딩 철학](philosophy.md), 아래는 빠른 규칙 참조(어떻게).

1. **주석은 한국어, 식별자는 영어**
2. **들여쓰기 스페이스 4칸** — `.tf`는 `terraform fmt`의 2-space 예외
3. **포매터/린터 고정** — Python `ruff` · SQL `sqlfluff` · Terraform `terraform fmt` · 문서 `doc_lint.py`
4. **커밋 메시지는 한국어 `type: 설명`**
5. 🔴 **성공 신호를 의심한다** — "통과"가 *검사했다*인지 *실행됐다*뿐인지 구분한다

### 문서 작성·유지 규칙

- 규칙·결정·작업 패턴은 최대한 문서로 남긴다. 문서는 한국어로 쓰고 식별자·명령어·경로는 원문 그대로.
- 공통 규칙을 바꿀 때는 `AGENTS.md`·`CLAUDE.md`·`docs/`·`README.md`를 **함께 갱신**해 단일 출처를 유지한다.
- 정량 상한과 시제 축은 [공통 규칙](conventions/general.md) §문서 작성 규약이 정본이다.

상세 인덱스:

- [문서 동기화(doc-sync)](doc-sync.md) — 단일 출처 원칙, 변경 유형별 동기화 체인
- [참고 문서(references)](references.md) — 규칙·설계가 근거로 삼는 외부 표준 인덱스

## 4. 결정 기록

| 문서 | 내용 |
| --- | --- |
| [재설계 로드맵](redesign.md) | K8s로의 이행. 목표 토폴로지·급소·PDCA |
| [ArgoCD GitOps 전환](argocd-gitops.md) | 설계·구현됨. Terraform A·B + ApplicationSet, 오퍼레이터→데이터→Airflow 단계 |
| [설계 문서](superpowers/specs/) · [구현 계획](superpowers/plans/) | 미션별 설계(spec)와 그 실행 계획(plan) |

# 아키텍처 / 데이터 흐름

`pipeline-study`는 **클러스터 안 Airflow로 보안 데이터셋을 오케스트레이션하고, Iceberg 테이블 포맷을 SeaweedFS(S3 호환)
위에 적재하는** 로컬 레이크하우스 학습 프로젝트다. 호스트 Dagster는 #337로 철거했다([데이터셋 허브](../dataset_schema.md)).

이 문서는 **현행 배치**(어디서 무엇이 도는가)와 **데이터 흐름**(원천이 리포트까지 가는 길)을 갖는다.
기술별 역할·결정은 [아키텍처 목차](README.md), 기동 절차는 [`../setup.md`](../setup.md)가 정본이다.

## 한눈에

```text
호스트 (macOS)
├─ dbt CLI · Jupyter Lab :8889  수동 dbt 실행·Iceberg 유지보수 SQL·노트북 탐색
│
├─ 클러스터 밖 (podman 컨테이너)
│   ├─ SeaweedFS               S3 — Terraform 스택 A 소유, 데이터는 호스트 바인드
│   └─ 로컬 레지스트리         localhost:5001 — 러너 이미지 push 대상
│
└─ 클러스터 안 (kind 클러스터 lakehouse, *.localtest.me:8080)
    ├─ ingress-nginx · ArgoCD  Terraform 스택 B
    └─ ArgoCD가 gitops/에서 수렴
        ├─ Spark Operator · Flink Operator · CNPG 오퍼레이터
        ├─ 카탈로그 Postgres(CNPG) · Trino
        ├─ Airflow             보안 데이터셋 적재·dbt(Cosmos)·Discord 알림 발신
        └─ Prometheus
```

## 구성 요소

역할 열은 [아키텍처 목차](README.md)·루트 `README.md` 스택 표와 같은 문장이다.

### 클러스터 안

| 구성 | 역할 | 선언 |
| --- | --- | --- |
| ArgoCD | `gitops/`의 선언으로 클러스터 앱을 수렴시킨다 | 스택 B `terraform/platform/` |
| ingress-nginx | `*.localtest.me:8080` 진입점 — 클러스터 UI·REST를 낸다 | 스택 B `terraform/platform/ingress.tf` |
| Spark Operator | 대용량 배치 엔진 — Spark Operator가 `SparkApplication`을 실행한다 | `gitops/charts/spark-operator/` |
| Flink Operator | 스트림 엔진 PoC — Iceberg 스트리밍 읽기, 세션 클러스터는 쓸 때만 띄운다 | `gitops/charts/flink-operator/` |
| 카탈로그 Postgres(CNPG) | 테이블 포맷과 JDBC 카탈로그 — 모든 엔진이 카탈로그 `iceberg` 하나를 공유한다 | `gitops/charts/cnpg-operator/` · `gitops/charts/catalog-postgres/` |
| Trino | silver/gold 변환 — dbt가 k8s Trino에서 SQL을 실행하고, Trino는 Iceberg 유지보수도 맡는다 | `gitops/apps/trino/` |
| Airflow | 클러스터 안 오케스트레이터 — 보안 데이터셋의 적재·dbt 변환·알림 발신을 실행한다 | `gitops/charts/airflow/` |
| Prometheus | 클러스터 안 메트릭 수집 | `gitops/charts/prometheus/` |

> **Flink Operator는 설치돼 상주한다** — ArgoCD 앱(`gitops/charts/flink-operator/`)이 소유하며 부트스트랩에
> 항상 포함된다. 상주하는 것은 **오퍼레이터까지**이고, 자원을 먹는 **세션 클러스터(JM/TM)는 띄우지
> 않는다** — 잡을 돌릴 때 따로 세우고 끝나면 내린다([flink.md](flink.md)).
> 철거된 compose `trino`가 쓰던 **"중단"과 "삭제"의 분리**가 여기서는 오퍼레이터/워크로드 경계로 나타났다.
> 클러스터 UI는 `*.localtest.me:8080` 고정 URL, 데이터 접속은 `port-forward`
> ([../conventions/k8s.md](../conventions/k8s.md) §10).
> 목표 토폴로지는 [../redesign.md](../redesign.md), 클러스터 규칙은 [../conventions/k8s.md](../conventions/k8s.md),
> Dagster 배치·철거 기록은 [dagster.md](dagster.md).

### 클러스터 밖

| 구성 | 역할 | 선언 |
| --- | --- | --- |
| SeaweedFS | S3 호환 오브젝트 스토리지 — 클러스터 밖 컨테이너(Terraform 스택 A) | `terraform/cluster/kind/main.tf`(`docker_container.seaweedfs`) |
| 로컬 레지스트리 | 러너 이미지 push 대상 `localhost:5001` | `scripts/k8s-up.sh` |

파드는 `Service seaweedfs`(ExternalName)로 SeaweedFS에 닿는다 — [storage.md](storage.md).

### 호스트

| 구성 | 역할 | 선언 |
| --- | --- | --- |
| Dagster | 철거됨(#337) — 마지막 판본은 커밋 `ea3aee9` | — |
| dbt CLI | 수동 dbt 실행·컴파일(정기 실행은 Airflow Cosmos) | `dagster/dockerfile.d/src/`(`pyproject.toml`·`dbt_pipelines/`) |
| Jupyter Lab | 탐색 전용 노트북(:8889) | [`notebooks/README.md`](../../notebooks/README.md) |

## 데이터 흐름

| 단계 | 담당 엔진 | 경로 |
| --- | --- | --- |
| 원천 → `raw/` | Airflow 수집 태스크(NVD·KEV·GeekNews·GitHub 트렌드) · PhysioNet(동결)은 수동 업로드 | `images/airflow/dags/nvd_*.py`·`geeknews_items.py`·`github_trending.py` · `scripts/upload_raw_to_seaweedfs.py` → `s3://warehouse/raw/` |
| `raw/`·API → bronze | Airflow 적재 태스크(NVD·KEV·GeekNews, 동결: 환율·시세) | `images/airflow/dags/` · 로직 `images/airflow/dags/lakehouse/` |
| bronze → silver/gold | dbt on k8s Trino(Airflow Cosmos `*_dbt.py`, 동결 모델은 수동 `dbt build`) | `dagster/dockerfile.d/src/dbt_pipelines/models/<dataset>/` |
| gold → Discord | Airflow `alerts_digest`(매일)·`alerts_kev`(gold 갱신 시) — 발신 통제는 [`../risk.md`](../risk.md) §4 | `images/airflow/dags/alerts_*.py` · 기록 `alerts.discord_sends` |
| bronze → 스트림 파생 | Flink 세션 클러스터(Iceberg 스트리밍 읽기, 수동 제출) | `k8s/flink/` |
| 대용량 배치 | Spark `SparkApplication`(수동 제출) | `k8s/spark/` |
| silver/gold → 노트북 | k8s Trino(ad-hoc 조회) | `notebooks/` |
| 노트북 → 리포트 | 결론 수치는 gold/dbt 모델 경유 | `docs/analyses/<NN>-<slug>.md` |

모든 엔진이 같은 카탈로그 `iceberg`를 본다. Dagster 자산이 맡던 칸은 #337로 지웠다(동결 데이터는 보존).

### dbt 변환 경로

```mermaid
flowchart LR
    subgraph orchestration[오케스트레이션]
        DG[Airflow Cosmos<br/>DbtTaskGroup]
    end

    subgraph transform[변환]
        DBT[dbt-trino<br/>models]
    end

    subgraph query[쿼리 엔진]
        TR[Trino<br/>k8s coordinator]
    end

    subgraph lakehouse[레이크하우스]
        ICE[Iceberg<br/>table format]
        CAT[(Postgres<br/>JDBC catalog)]
        S3[(SeaweedFS<br/>s3://warehouse)]
    end

    DG -->|cosmos| DBT
    DBT -->|SQL| TR
    TR -->|메타데이터| CAT
    TR -->|데이터 파일| S3
    ICE -.-> CAT
    ICE -.-> S3
    DG -->|메타데이터| CAT
```

### dbt 실행 시퀀스

스케줄이 아니라 **Asset 갱신**이 트리거한다 — NVD 예(`nvd_cves`·`nvd_cve_history` → `nvd_dbt` → `alerts_dbt`).

```mermaid
sequenceDiagram
    participant SRC as bronze 적재 DAG
    participant DAG as nvd_dbt (Cosmos)
    participant DBT as dbt-trino
    participant TR as Trino
    participant PG as Postgres (Iceberg catalog)
    participant S3 as SeaweedFS (s3://warehouse)

    SRC->>DAG: outlet Asset 갱신 (CVE & History 둘 다)
    DAG->>DBT: DbtTaskGroup 실행 (models/nvd, tag:alerts 제외)
    DBT->>TR: 컴파일된 SQL 전송 (profile: dev)
    TR->>PG: 테이블 메타데이터 read/write
    TR->>S3: Iceberg 데이터 파일 read/write
    TR-->>DBT: 실행 결과
    DBT-->>DAG: 모델별 태스크 결과
    DAG->>DAG: silver Asset 갱신 → alerts_dbt(gold) 트리거
```

### 소비 계층 (분석) — 흐름의 종착지

위 흐름은 **저장까지**다. 이 저장소는 파이프라인이 목적이 아니라 **데이터셋별 질문에 답하기 위한 수단**이므로,
lineage는 소비에서 끝난다. 규칙 정본은 [`../conventions/analysis.md`](../conventions/analysis.md).

```mermaid
flowchart LR
    ICE[(Iceberg<br/>bronze · silver)]
    GOLD[["gold 마트<br/>dbt tags=['gold']"]]
    SC[Trino k8s<br/>trino.localtest.me:8080]
    NB[노트북<br/>notebooks/*.ipynb]
    RPT[리포트<br/>docs/analyses/*.md]

    ICE --> GOLD
    ICE -.탐색.-> SC
    GOLD --> SC
    SC --> NB
    GOLD --> RPT
    NB -.반복되면 승격.-> GOLD

    classDef ruleFirst stroke-dasharray: 4 3
    class RPT ruleFirst
```

| 계층 | 위치 | 검증 |
| --- | --- | --- |
| **gold 마트** | `models/<dataset>/`(`tags=['gold']`) | dbt 스키마 테스트([`../test.md`](../test.md) §1) |
| **노트북** | `notebooks/` — 호스트 Jupyter Lab(:8889) | 실행 가능성([`../test.md`](../test.md) §6) |
| **리포트** | `docs/analyses/<NN>-<slug>.md` | 인용 수치의 재현 경로 |

- **SQL 엔진은 k8s Trino**다 — dbt와 ad-hoc 조회(노트북)가 같은 엔진을 쓴다([trino.md](trino.md)).
- **노트북 → gold 승격이 정방향**이다. 같은 조회가 3회 이상 반복되거나 리포트가 인용하면
  노트북에 두지 않고 모델로 올린다(Rule of Three).
- 점선 노드(리포트)는 **규칙이 먼저 선 층**이다 — 산출물 목록은 [`../analyses/`](../analyses/README.md)가 갖는다.

### 레이크하우스 상세

#### Iceberg 카탈로그 (Trino)

k8s Trino의 `gitops/apps/trino/values.yaml`(`catalogs.iceberg`)에서 정의한다.

- **카탈로그 타입**: JDBC (`iceberg.catalog.type=jdbc`, `catalog-name=iceberg`)
- **카탈로그 저장소**: CNPG `catalog-postgres-rw`의 `iceberg` DB
- **데이터 웨어하우스 경로**: `s3://warehouse` (SeaweedFS, `Service seaweedfs` 경유), path-style 접근

> 비밀정보(액세스 키 등)는 값에 직접 쓰지 않고 Secret 참조 env를 `${ENV:...}`로 치환한다.

#### dbt → Trino 접속 (profiles)

`dbt_pipelines/profiles.yml` (`type: trino`):

| target       | schema | threads | 비고                      |
| ------------ | ------ | ------- | ------------------------- |
| `dev` (기본) | `dev`  | 4       | 인증 없음(`method: none`) |
| `prod`       | `prod` | 8       | 인증 없음                 |

- `database: iceberg` → Trino 카탈로그명(= `values.yaml` 카탈로그의 `catalog-name`)과 일치해야 한다.
- `schema` → Trino 스키마. 없으면 dbt가 생성한다.

## bronze 적재 — 철거된 Dagster 템플릿(기록)

새 데이터셋의 적재 템플릿은 Airflow `lakehouse/` 패키지가 정본이다([`airflow.md`](airflow.md)).
동결 데이터셋(PhysioNet·USGS·시장 원천)을 적재하던 Dagster 템플릿은 #337로 지웠다. 그 설명 전문
(공통 모듈·서브프로젝트·네 가지 적재 경로 A~D·`deps` 함수 객체 규칙)은
[커밋 `ea3aee9`의 이 문서](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/docs/architectures/overview.md)에 있다.
철거 뒤에도 남는 사실만 적는다.

- 적재된 동결 테이블은 지우지 않았다 — Iceberg 테이블·S3 `raw/`는 그대로 있다(DROP·삭제 없음).
- PhysioNet 원천은 수동 업로드(`scripts/upload_raw_to_seaweedfs.py`)로만 `raw/`에 놓는다. 착수 전 관문은
  `scripts/physionet_access_probe.py`이고 핵심은 **음성 대조**다(인증 없이 받아지면 200은 아무것도 증명하지 않는다).
- 🔴 **가장 비싼 실패 모드는 401이 아니라 「200 + 로그인 HTML」이다** — 그 HTML이 `csv.gz` 이름으로 S3에 올라가면
  실패는 몇 시간 뒤 파싱에서 터진다. 사이드카(`<key>.sha256`) 쓰기 순서는 **데이터 → 사이드카**다.
- 공개 API 원천(NVD)도 raw 스냅샷을 먼저 남긴다 — [`../dataset_schema/nvd.md`](../dataset_schema/nvd.md).

## 실행 방법

🔴 **절차의 정본은 [`../setup.md`](../setup.md)** 다. 여기서는 순서만 요약하고
명령을 중복 정의하지 않는다(단일 출처 — [`../doc-sync.md`](../doc-sync.md)).

재설계 이후 기동은 **여러 단계**이며 compose는 쓰지 않는다(#337로 `compose.yml` 철거).
Terraform(스택 A·B)과 ArgoCD가 **선언을 나눠 소유**한다.

1. **`.env` 작성** — `.env.example` 복사([`../operations.md`](../operations.md) §1-2)
2. **클러스터·선행 조건** — `scripts/k8s-up.sh`(podman 머신·레지스트리) →
   `terraform -chdir=terraform/cluster/kind apply`
3. **플랫폼 스택** — `terraform -chdir=terraform/platform apply`(ingress-nginx·ArgoCD) → 오퍼레이터는 ArgoCD가 수렴
4. **스토리지·카탈로그·Airflow** — S3는 2의 스택 A가 함께 만든다(클러스터 밖 컨테이너), 카탈로그·Airflow는
   ArgoCD 차트이고 Secret은 앱보다 먼저 `scripts/k8s-secrets.sh`로 만든다
> 단계 순서와 이유의 정본은 `../setup.md` §3, 설계는 [../argocd-gitops.md](../argocd-gitops.md).

dbt 모델 추가는 스캐폴딩이 필요 없다 — `models/<dataset>/`에 `.sql`을 넣고, 정기 실행이 필요하면
Airflow Cosmos DAG(`images/airflow/dags/*_dbt.py`)의 셀렉터에 넣는다([../conventions/airflow.md](../conventions/airflow.md)).

## 호스트 포트

compose와 호스트 Dagster(:3000)는 철거했다(#337). 아래 표는 스택 A 컨테이너와 노트북의 호스트 포트다.
kind 인그레스 HTTP·HTTPS와 로컬 레지스트리 `localhost:5001`도 스택 A(`terraform/cluster/kind`)가 연다.

| 포트 | 서비스 | 소유 |
| ---- | ------ | ---- |
| 8333 | SeaweedFS S3 API | 스택 A |
| 8888 | SeaweedFS filer UI | 스택 A |
| 9333 | SeaweedFS master UI | 스택 A |
| 9324 | SeaweedFS 메트릭 | 스택 A · 소비자는 in-cluster Prometheus(별칭 `seaweedfs-ext`) |
| 8889 | Jupyter Lab | 호스트 — [`notebooks/README.md`](../../notebooks/README.md) |

> 🔴 **호스트 8080은 kind ingress-nginx가 점유**한다(스택 A `terraform/cluster/kind`의 호스트 포트 매핑).
> k8s Trino도 그 Ingress(`trino.localtest.me:8080`)로 닿는다([trino.md](trino.md)).
> 파드는 SeaweedFS에 `Service seaweedfs`(ExternalName)로 닿는다 — [storage.md](storage.md).

## 참고

- dbt-trino: https://github.com/starburstdata/dbt-trino
- Trino — Iceberg connector: https://trino.io/docs/current/connector/iceberg.html
- Apache Iceberg: https://iceberg.apache.org/docs/latest/
- PyIceberg: https://py.iceberg.apache.org/
- SeaweedFS: https://github.com/seaweedfs/seaweedfs

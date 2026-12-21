# 아키텍처 / 데이터 흐름

`pipeline-study`는 **클러스터 안 Airflow로 보안 데이터셋을 오케스트레이션하고, Iceberg 테이블 포맷을 SeaweedFS(S3 호환)
위에 적재하는** 로컬 레이크하우스 학습 프로젝트다(동결 데이터셋은 호스트 Dagster — [데이터셋 허브](../dataset_schema.md)).

이 문서는 **현행 배치**(어디서 무엇이 도는가)와 **데이터 흐름**(원천이 리포트까지 가는 길)을 갖는다.
기술별 역할·결정은 [아키텍처 목차](README.md), 기동 절차는 [`../setup.md`](../setup.md)가 정본이다.

## 한눈에

```text
호스트 (macOS)
├─ Dagster                    호스트 프로세스 — 동결 데이터셋의 적재·dbt 자산, Iceberg 유지보수
├─ Jupyter Lab :8889          노트북 탐색
├─ compose (옵션)             profile opt-in 전용 — 기본 up은 아무것도 띄우지 않는다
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
> 철거된 compose `trino`가 쓰던 **"중단"과 "삭제"의 분리**가 여기서는 오퍼레이터/워크로드 경계로 나타난다.
> 클러스터 UI는 `*.localtest.me:8080` 고정 URL, 데이터 접속은 `port-forward`
> ([../conventions/k8s.md](../conventions/k8s.md) §10).
> 목표 토폴로지는 [../redesign.md](../redesign.md), 클러스터 규칙은 [../conventions/k8s.md](../conventions/k8s.md),
> Dagster 배치 결정은 [dagster.md](dagster.md).

### 클러스터 밖

| 구성 | 역할 | 선언 |
| --- | --- | --- |
| SeaweedFS | S3 호환 오브젝트 스토리지 — 클러스터 밖 컨테이너(Terraform 스택 A) | `terraform/cluster/kind/main.tf`(`docker_container.seaweedfs`) |
| 로컬 레지스트리 | 러너 이미지 push 대상 `localhost:5001` | `scripts/k8s-up.sh` |

파드는 `Service seaweedfs`(ExternalName)로 SeaweedFS에 닿는다 — [storage.md](storage.md).

### 호스트

| 구성 | 역할 | 선언 |
| --- | --- | --- |
| Dagster | 호스트에서 도는 오케스트레이터 — 동결 데이터셋의 적재·dbt 자산과 Iceberg 유지보수 잡을 정의한다 | `dagster/dockerfile.d/src/` |
| Jupyter Lab | 탐색 전용 노트북(:8889) | [`notebooks/README.md`](../../notebooks/README.md) |
| compose(옵션) | 호스트 보조 서비스 — `compose.yml`의 `profiles`로 전부 opt-in 기동한다 | `compose.yml` — 아래 §로컬 compose |

## 데이터 흐름

| 단계 | 담당 엔진 | 경로 |
| --- | --- | --- |
| 원천 → `raw/` | Airflow 수집 태스크(NVD·KEV·GeekNews·GitHub 트렌드) · Dagster 수집 자산(PhysioNet, 동결) | `images/airflow/dags/nvd_*.py`·`geeknews_items.py`·`github_trending.py` · `defs/<dataset>/raw_assets.py` → `s3://warehouse/raw/` |
| `raw/`·API → bronze | Airflow 적재 태스크(NVD·KEV·GeekNews, 동결: 환율·시세) · Dagster 적재 자산(동결) | `images/airflow/dags/` · 로직 `images/airflow/dags/lakehouse/` · `defs/<dataset>/assets.py` |
| bronze → silver/gold | dbt on k8s Trino(Airflow Cosmos `*_dbt.py` · Dagster `dbt_assets.py`) | `dagster/dockerfile.d/src/dbt_pipelines/models/<dataset>/` |
| gold → Discord | Airflow `alerts_digest`(매일)·`alerts_kev`(gold 갱신 시) — 발신 통제는 [`../risk.md`](../risk.md) §4 | `images/airflow/dags/alerts_*.py` · 기록 `alerts.discord_sends` |
| bronze → 스트림 파생 | Flink 세션 클러스터(Iceberg 스트리밍 읽기) | `k8s/flink/` · `defs/flink/` |
| 대용량 배치 | Spark `SparkApplication` | `k8s/spark/` · `defs/poc/` |
| silver/gold → 노트북 | k8s Trino(ad-hoc 조회) | `notebooks/` |
| 노트북 → 리포트 | 결론 수치는 gold/dbt 모델 경유 | `docs/analyses/<NN>-<slug>.md` |

`defs/`는 `dagster/dockerfile.d/src/src/dagster_project/defs/` 기준이다. 모든 엔진이 같은 카탈로그 `iceberg`를 본다.

### dbt 변환 경로

```mermaid
flowchart LR
    subgraph orchestration[오케스트레이션]
        DG[Airflow Cosmos · Dagster<br/>DbtTaskGroup · dbt_assets]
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

    DG -->|cosmos · dagster-dbt| DBT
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

## bronze 적재 (S3 csv.gz → Iceberg) — 철거 대상(Dagster)

**동결 데이터셋의 템플릿**이다 — 새 데이터셋은 Airflow `lakehouse/` 패키지가 정본([`airflow.md`](airflow.md)).
S3 `raw/`의 `csv.gz`를 **메타스토어 없이** Iceberg(JDBC 카탈로그) 테이블로 올리고, 원천 획득은 아래 §원천 획득이 맡는다.
**공통 로직은 `dagster_project/common/`** 에 두고, **에셋은 데이터셋별 서브프로젝트**
(`defs/mimic_iv/`, `defs/eicu/` 등)에서 **각각 명시적으로 정의**한다(팩토리 미사용).

S3/Iceberg 연결은 **Dagster 리소스**(`dagster-aws`·`dagster-iceberg`)로 관리한다.

### 공통 모듈 (`dagster_project/common/`) — 데이터셋 무관, 재사용

| 파일            | 역할                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------- |
| `constants.py`  | 카탈로그명·warehouse·S3 엔드포인트·기본값(chunk/namespace/group)                              |
| `helper.py`     | `read_csv_gz_table()`(일반: 통째 읽어 pa.Table) · `load_heavy_csv_gz_to_iceberg()`(대용량: 청크 append) |
| `dbt.py`        | 공유 `DbtProject`·`build_dbt_resource` (단일 dbt 프로젝트를 데이터셋 subproject가 공유) |
| `trino.py`      | `TrinoResource` — k8s Trino 접속, Iceberg 유지보수 프로시저 실행 |
| `fetch.py`      | 외부 원천 파일 → S3 `raw/` 수집 헬퍼(원천 획득 단계) · 사이드카 규약(`read_sidecar`·`write_sidecar`) |
| `physionet.py` · `polygon.py` · `fred.py` | 원천 접속 리소스(인증·URL 조립) |

### 서브프로젝트 (`defs/<dataset>/`) — 데이터셋별, **정의만**(load_defs가 자동발견)

| 파일             | 역할                                                                          |
| ---------------- | ----------------------------------------------------------------------------- |
| `constants.py`   | 데이터셋 전용 `NAMESPACE`·`GROUP_NAME`·`SOURCE_BASE`, 원천 좌표(`PHYSIONET_*`·파일 상대경로) |
| `raw_assets.py`  | 파일·피드별 **명시적 `@dg.asset`**(원천 획득: 외부 → S3 `raw/`. PhysioNet 데이터셋)  |
| `assets.py`      | 테이블별 **명시적 `@dg.asset`**(bronze; 일반=IO 매니저 / 대용량=청크 append)   |
| `dbt_assets.py`  | 데이터셋 dbt 모델 소유 `@dbt_assets(select="fqn:<dataset>", project=dbt_project)` |

> S3 파일 원천: `defs/mimic_iv/`(icu·hosp 11테이블 — 일반=IO 매니저, chartevents·labevents=대용량),
> `defs/eicu/`(3테이블 — patient·diagnosis=일반, nurse_charting=대용량).
> 공개 API 원천: `defs/usgs_water/`(2테이블 — 순간값·관측소 메타, `dbt_assets.py` 없음 — bronze에서 멈춘다),
> NVD(CVE·Change History·CISA KEV)는 Airflow로 이관했다(→ [`airflow.md`](airflow.md)).
> 원천을 가로지르는 dbt 소유 서브프로젝트: `defs/stock_forecast/`(Polygon 뉴스·FRED).
> `@asset` 없이 `dbt_assets.py`만 둔다.
> 그 밖에 시장 원천 `defs/polygon_market/`(뉴스)·`defs/fred_calendar/`, 엔진 실행 자산 `defs/flink/`·`defs/poc/`가 있다.
> **원화 종가 파이프라인은 Airflow 소유다** — 환율 `frankfurter_fx.fx_rates_daily`·시세
> `polygon_market.equity_ohlcv_daily` 적재와 dbt `models/us_equity_krw/`·`equity_prices_daily`·`trading_calendar`
> 빌드가 `images/airflow/dags/`에 있다. `stock_forecast`는 두 silver를 `exclude`해 외부 상류로 읽는다
> ([airflow.md](../conventions/airflow.md)).
> 공유 리소스는 `defs/resources.py`(`@dg.definitions`), 잡·스케줄은 `defs/automation.py`에 두고,
> 최상위 `definitions.py`의 `load_defs(dagster_project.defs)`가 모두 **단일 `Definitions`** 로 합친다.

### 원천 획득 (PhysioNet → S3 `raw/`)

적재보다 **한 단계 앞**이다. MIMIC-IV·eICU의 원천 `csv.gz`를 PhysioNet에서 인증
세션으로 받아 `s3://warehouse/raw/<dataset>/...`에 놓는다. 이 구간은 원래
**사람 손**(수동 다운로드 + `scripts/upload_raw_to_seaweedfs.py`)이었고, 그래서
파이프라인의 첫 구간만 계보에 없었다.

- 자산 1개 = 원천 파일 1개(`raw_<dataset>_<table>`, 14개). bronze 자산과 1:1로
  대응해 `deps`가 곧게 이어진다. 3.3GB 하나가 실패해도 재시도 단위가 그 파일 하나다.
- 연결은 리소스(`common/physionet.py`의 `PhysioNetResource`)가 갖는다. **인증 방식이
  바뀌어도 자산은 그대로**다 — 리소스의 계약이 "인증된 `requests.Session`을 돌려준다"라서.
- 스트리밍 수신 → 멀티파트 업로드로 메모리가 일정하고, 그 흐름 위에서 sha256을 함께 계산한다.
- **멱등**: 상류 `SHA256SUMS.txt`가 정본, 로컬 증거는 **사이드카 객체**(`<key>.sha256`).
  객체 메타데이터를 안 쓰는 이유는 멀티파트에서 SeaweedFS가 user metadata를 보존하는지
  **미확인**이기 때문이다 — 보존하지 않으면 *에러 없이* 매 실행 3.3GB를 다시 받는다.
  쓰기 순서는 **데이터 → 사이드카**다(역순이면 깨진 객체를 영영 스킵한다).
- 재수신 강제는 자산 config `force: true`. 환경변수 플래그로 두지 않는다(켜둔 채 잊는다).

🔴 **가장 비싼 실패 모드는 401이 아니라 「200 + 로그인 HTML」이다.** 인증이 풀린 채
받으면 `chartevents.csv.gz`라는 이름의 HTML이 S3에 올라가고, 실패는 다운로드가 아니라
몇 시간 뒤 적재 자산의 pyarrow 파싱에서 터진다. 그래서 매직바이트·Content-Type 가드가
**런타임 경로에** 있고, 착수 전 관문으로 `scripts/physionet_access_probe.py`를 둔다
(그 프로브의 핵심은 **음성 대조** — 인증 없이도 받아지는 파일이면 200은 아무것도 증명하지 않는다).

⚠️ **이것을 "다섯 번째 적재 경로"라고 부르지 않는다.** 아래 A~D는 전부 Iceberg 테이블로
끝나는 *같은 단계의 변종*이고, 이 구간은 S3에서 멈추며 테이블을 만들지 않는다. 한 표에
넣으면 "적재 경로"가 두 가지 뜻을 갖게 된다.

**공개 API도 이 단계를 탄다(NVD, Airflow)** — 답이 바뀌는 구간 조회라 응답을 S3 raw 스냅샷으로 먼저 남긴다.
회차(`fetched=`)별 경로·page-0000 사이드카 커밋 표지 — [`../dataset_schema/nvd.md`](../dataset_schema/nvd.md).

### 네 가지 적재 경로

아래 표는 **`raw/` 이후**를 다룬다(그 앞은 위 §원천 획득).

| 경로 | 조건 | 방법 | 자산 반환 |
| --- | --- | --- | --- |
| **A. 일반** | 부하 없는 CSV | `read_csv_gz_table` → **dagster-iceberg IO 매니저**가 자동 create+write | `pa.Table` |
| **B. 대용량** | 무거운 csv.gz(예: 3.3GB) | boto3 스트리밍 + **청크 append**(IO 매니저 미사용) | `MaterializeResult` |
| **C. API 누적** | 창을 겹쳐 받는 스트림 원천 | `fetch_json` → `append_arrow_to_iceberg`(중복 누적이 **의도**) | `MaterializeResult` |
| **D. 파티션** | 일자별로 나뉘는 원천 | `fetch_json` → `replace_partition_in_iceberg`(재실행 **멱등**) | `MaterializeResult` |

C와 D는 **정반대 방향**이다 — C는 중복을 남겨 dedup 실습 재료로 쓰고, D는 파티션 재실행·백필이
전제라 중복이 곧 버그다. 같은 "API → Iceberg"라도 갈리는 지점이니 원천의 성격으로 고른다.
NVD는 D의 변종(입력이 raw 스냅샷)이지만 Dagster가 아니라 Airflow로 이관해 이 표 밖이다(→ [`airflow.md`](airflow.md)).

```mermaid
flowchart LR
    PHY[(physionet.org<br/>credentialed)]
    DL[수집 자산<br/>raw_*: 스트리밍 → S3]
    SRC[(s3 raw/ csv.gz)]
    S3R[dagster-aws<br/>S3Resource]
    A[일반: pa.Table 반환<br/>→ IO 매니저 write]
    B[대용량: boto3 스트리밍<br/>pyarrow 청크 append]
    ICE[(iceberg.ns.table<br/>JDBC 카탈로그)]
    Q[Trino · dbt]

    PHY --> DL --> SRC
    SRC --> S3R
    S3R --> A --> ICE
    S3R --> B --> ICE --> Q
```

### 핵심 설계

- **리소스로 관리**: S3는 `dagster-aws` `S3Resource`, Iceberg는 `dagster-iceberg`.
  연결 설정은 자산이 아니라 리소스에 둔다(관심사 분리).
- **메타스토어 불필요**: dagster-iceberg가 **동일한 Iceberg JDBC 카탈로그**를 재사용한다.
- **대용량 대응**: 3.3GB급 csv.gz는 IO 매니저(전량 메모리) 대신 `pyarrow` 청크 단위 `append`로 메모리 일정.
- **멱등성**: 대용량 경로 `mode="replace"`(기본)는 기존 테이블 제거 후 재적재.
- **에셋은 각각 명시적으로 정의**(팩토리/클래스 지양) — `CLAUDE.md` 컨벤션 준수.

### 사용법 (테이블 추가)

```python
# 일반 파일 — IO 매니저가 적재 (assets.py)
@dg.asset(group_name=GROUP_NAME, io_manager_key="io_manager_mimiciv", kinds={"python", "iceberg", "bronze"})
def admissions(s3: S3Resource) -> pa.Table:
    """MIMIC-IV hosp.admissions 적재."""
    return read_csv_gz_table(s3, f"{SOURCE_BASE}/hosp/admissions.csv.gz")
```

대용량(현재 `chartevents`·`labevents`·`nurse_charting`)은 `load_heavy_csv_gz_to_iceberg`를
호출하고, 대상 테이블용 `IcebergTableResource`를 `defs/resources.py`의 `resources`에 추가한다.

PhysioNet 데이터셋이면 **수집 자산도 함께 만든다**(`raw_assets.py`) — 파일 상대경로를
`constants.py`에 상수로 두고, bronze 자산에 `deps`를 건다.

```python
# 원천 획득 (raw_assets.py) — 파일 1개 = 자산 1개
@dg.asset(group_name=GROUP_NAME, kinds={"python", "s3"})
def raw_mimiciv_admissions(context, s3, physionet, config: RawFetchConfig) -> dg.MaterializeResult:
    """MIMIC-IV hosp/admissions.csv.gz를 받아 S3 raw/에 놓는다."""
    return fetch_physionet_file(context, s3=s3, physionet=physionet, ...)
```

🔴 **`deps`에는 문자열이 아니라 함수 객체를 넣는다.** Dagster는 존재하지 않는 문자열
자산키를 에러로 만들지 않고 **암묵적 external asset으로 조용히 만들어**, 오타 한 글자가
"의존이 걸린 것처럼 보이는데 아무 데도 연결되지 않은" 상태를 만들고 `dg check`도 통과한다.
함수 객체는 Python import가 fail-closed로 막는다. 배선 확인은 **고아 자산 0건**으로 센다
(자식 없는 `raw_*`가 있으면 그게 오타다).

### 검증 상태

컨테이너 `dg check defs`로 **정의 로드 검증 통과**(`All definitions loaded successfully`).
- 빌드: python:3.12-slim에서 `dagster-iceberg==0.3.14`·`pyiceberg-0.11.1`·`pyarrow-24.0.0` 휠 정상 설치.
- ⚠️ **자산 모듈에서 `from __future__ import annotations` 금지** — Dagster가 `context`를
  클래스 identity로 검사하므로 문자열화되면 로드에 실패한다.
  상세 [`conventions/dagster.md`](../conventions/dagster.md).
- 대용량 스트리밍 적재 경로는 **실제 머티리얼라이즈로만 확인된다** —
  로드 검증(`dg check`)이 보는 층이 아니다.

## 실행 방법

🔴 **절차의 정본은 [`../setup.md`](../setup.md)** 다. 여기서는 순서만 요약하고
명령을 중복 정의하지 않는다(단일 출처 — [`../doc-sync.md`](../doc-sync.md)).

재설계 이후 기동은 **"전체 스택 `compose up`" 하나가 아니라 여러 단계**이며 **compose는 등장하지 않는다**.
Terraform(스택 A·B)과 ArgoCD가 **선언을 나눠 소유**한다.

1. **`.env` 작성** — `.env.example` 복사([`../operations.md`](../operations.md) §1-2)
2. **클러스터·선행 조건** — `scripts/k8s-up.sh`(podman 머신·레지스트리) →
   `terraform -chdir=terraform/cluster/kind apply`
3. **플랫폼 스택** — `terraform -chdir=terraform/platform apply`(ingress-nginx·ArgoCD) → 오퍼레이터는 ArgoCD가 수렴
4. **스토리지·카탈로그·Airflow** — S3는 2의 스택 A가 함께 만든다(클러스터 밖 컨테이너), 카탈로그·Airflow는
   ArgoCD 차트이고 Secret은 앱보다 먼저 `scripts/k8s-secrets.sh`로 만든다
5. **Dagster(철거 대상)** — 클러스터에는 배포하지 않는다(호스트 `host-dagster` profile)

> 단계 순서와 이유의 정본은 `../setup.md` §3, 설계는 [../argocd-gitops.md](../argocd-gitops.md).

> 호스트 `uv run dg dev`(http://localhost:3000)는 **개발 루프 대안**으로 남는다 —
> 메타 DB·S3에 port-forward가 전제이고(메타 DB는 새 클러스터에 없다 — [../operations.md](../operations.md) §1-2),
> **메타 DB를 한 곳으로 고정해 compose와 섞지 않는다**
> (같은 서비스의 이중 존재 — [../conventions/monitoring.md](../conventions/monitoring.md) §3-④).
> compose의 `dagster-*`·`postgres`는 **전부 profile opt-in**이라
> 기본 `up`으로는 **아무것도 뜨지 않는다**(예: `podman compose --profile host-dagster up -d`).

dbt 모델 추가는 스캐폴딩이 필요 없다 — `models/<dataset>/`에 `.sql`을 넣으면 데이터셋 subproject의
`@dbt_assets(select="fqn:<dataset>")`가 자동 반영한다.

## 로컬 compose (옵션)

> **compose는 기본 `up`으로 아무것도 띄우지 않는다**(전부 profile opt-in이 됐다).

### 서비스

**뼈대(core)는 비어 있다 — 모든 서비스가 `--profile <name>`으로 opt-in**한다
(규칙 [../conventions/docker.md](../conventions/docker.md) §profiles).

| 서비스               | 이미지 / 위치              | profile                                      | 역할                                                                  |
| -------------------- | -------------------------- | -------------------------------------------- | --------------------------------------------------------------------- |
| `dagster-webserver`  | `dagster/dockerfile.d/`    | `host-dagster`                               | Dagster UI/GraphQL. `workspace.yaml`로 코드 로케이션 로드             |
| `dagster-daemon`     | `dagster/dockerfile.d/`    | `host-dagster`                               | 스케줄·센서·런큐 처리 + run 실행(`DefaultRunLauncher` 서브프로세스)   |
| `postgres`           | `postgres:15`              | `legacy-meta`·`host-dagster`                 | Dagster 메타데이터 저장소(호스트 Dagster 전용). Iceberg 카탈로그는 CNPG |

> 메트릭 수집기(Prometheus)는 compose에 없다 — 클러스터 안 `monitoring` 네임스페이스로 옮겼다
> ([monitoring.md](monitoring.md)).

> 🔴 **의존받는 서비스는 의존하는 쪽의 profile을 전부 물려받는다**([../conventions/docker.md](../conventions/docker.md)
> §profiles). 바꾼 뒤에는
> `docker compose --profile <p> config --services`로 profile별 구성을 확인한다.
> 오브젝트 스토리지 **정본 `seaweedfs`는 이 compose에 없다** — Terraform 스택 A(`terraform/cluster/kind`의
> `docker_container.seaweedfs`)가 클러스터 밖 컨테이너로 소유한다. compose 서비스는 `host.containers.internal`
> (podman 전제)로, 파드는 `Service seaweedfs`(ExternalName)로 닿는다 — [storage.md](storage.md).

### 컨테이너 구성도 (compose)

`compose.yml`의 서비스 의존성과 포트 매핑.

```mermaid
flowchart TB
    subgraph host[호스트 머신]
        U1([:3000 Dagster UI])
        U3([:8333 S3 API])
        U4([:8888 filer UI])
        U5([:9333 master UI])
    end

    subgraph net[compose 네트워크 dagster]
        WS[dagster-webserver]
        DM[dagster-daemon]
        PG[(postgres:15)]
    end

    subgraph tfa["compose 밖 — Terraform 스택 A"]
        SW[seaweedfs]
    end

    U1 --- WS
    U3 --- SW
    U4 --- SW
    U5 --- SW

    WS -->|depends_on healthy| PG
    DM -->|depends_on healthy| PG

    WS -. 공유 storage .- DM

    classDef ext fill:#eef,stroke:#88a
    class U1,U3,U4,U5 ext
```

> ⚠️ **이 구성도는 `compose.yml`에 정의된 전체**(+ compose 밖 `seaweedfs`)이고, 뼈대(core)는 비어 있어
> 기본 `up`으로는 **아무것도 뜨지 않는다**(Dagster는 `--profile host-dagster`).
> SeaweedFS 메트릭(9324)은 클러스터 안 Prometheus가 kind 네트워크 별칭 `seaweedfs-ext`로 긁는다
> ([monitoring.md](monitoring.md)).
>
> `dagster-webserver`·`dagster-daemon`은 `postgres` 헬스체크 통과 후 기동된다.
> webserver와 daemon은 같은 이미지·`dagster.yaml`을 쓰고
> **Postgres 공유 storage**로 상태를 협조한다.

### Dagster 프로세스 분리 (webserver / daemon)

개발 편의용 일체형 `dg dev`(webserver+daemon+code 단일 프로세스) 대신, 운영 토폴로지로
**webserver와 daemon을 별도 컨테이너로 분리**한다.

| 프로세스             | entrypoint / command                          | 역할                                                       |
| -------------------- | --------------------------------------------- | ---------------------------------------------------------- |
| `dagster-webserver`  | `dagster-webserver -h 0.0.0.0 -p $PORT -w workspace.yaml` | UI/GraphQL 서빙(가벼움)                          |
| `dagster-daemon`     | `dagster-daemon run -w workspace.yaml`        | 스케줄·센서·런큐 디스패치 + run 서브프로세스 실행(무거움)   |

- **공유 storage 필수**: `dagster.yaml`의 run/event/schedule storage가 모두 **Postgres**라
  두 프로세스가 같은 상태를 보고 협조한다. `DagsterDaemonScheduler`+`QueuedRunCoordinator`는
  **daemon이 떠 있어야** 스케줄·큐가 처리된다.
- **run 실행 위치**: `DefaultRunLauncher`라 run은 **daemon 컨테이너에서 서브프로세스**로 돈다
  → daemon에 자원을 더 배정한다(compose `deploy.resources`).
- **코드 로케이션**: 독립 바이너리는 자동발견 대신 [`workspace.yaml`](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/dagster/dockerfile.d/src/workspace.yaml)
  (`python_module: dagster_project.definitions`)로 명시 로드한다.
- **manifest 사전생성**: webserver/daemon은 비-dev라 `DbtProject.prepare_if_dev()`가 no-op이므로,
  이미지 빌드(`Dockerfile`)에서 `dbt deps && dbt parse`로 `target/manifest.json`을 미리 만들어
  `@dbt_assets` 로드를 보장한다.
- (추후) 무중단 배포·코드 격리가 필요하면 독립 gRPC code-server(`dagster code-server start`)를
  더해 3-way로 승격할 수 있다.

### 주요 포트 (compose)

| 포트 | 서비스                          | profile                                    |
| ---- | ------------------------------- | ------------------------------------------ |
| 3000 | Dagster UI (호스트 `dg dev` 전용) | `host-dagster` — 호스트 실행 전용          |
| 8333 | SeaweedFS S3 API                | — 스택 A(compose 밖)                       |
| 8888 | SeaweedFS filer UI              | — 스택 A(compose 밖)                       |
| 9333 | SeaweedFS master UI             | — 스택 A(compose 밖)                       |
| 9324 | SeaweedFS 메트릭                | — 스택 A(compose 밖) · 소비자는 in-cluster Prometheus |

> 🔴 **호스트 8080은 kind ingress-nginx가 점유**한다(스택 A `terraform/cluster/kind`의 호스트 포트 매핑).
> k8s Trino도 그 Ingress(`trino.localtest.me:8080`)로 닿는다([trino.md](trino.md)).
> 클러스터 UI(`*.localtest.me:8080`)와 노트북 Jupyter Lab(:8889)은 compose 밖이다.

## 참고

- Dagster — Docker 배포: https://docs.dagster.io/deployment/oss/deployment-options/docker
- Dagster — `dagster.yaml`: https://docs.dagster.io/deployment/oss/dagster-yaml
- dbt-trino: https://github.com/starburstdata/dbt-trino
- Trino — Iceberg connector: https://trino.io/docs/current/connector/iceberg.html
- Apache Iceberg: https://iceberg.apache.org/docs/latest/
- PyIceberg: https://py.iceberg.apache.org/
- SeaweedFS: https://github.com/seaweedfs/seaweedfs

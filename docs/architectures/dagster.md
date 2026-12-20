# Dagster (아키텍처 · 프로젝트 관점)

## 이 프로젝트에서의 역할

호스트에서 도는 오케스트레이터 — 동결 데이터셋의 적재·dbt 자산과 Iceberg 유지보수 잡을 정의한다.
클러스터에는 배포하지 않는다. 클러스터 안 오케스트레이션과 **새 데이터셋은 Airflow**가 맡는다.
여기 남은 정의(PhysioNet·USGS·Polygon 뉴스·FRED·주식예측 dbt, Spark·Flink 트리거 자산)는 신규 작업이 없는
**철거 대상**이다(#337). 스케줄은 모두 기본 정지로 선언돼 있다([데이터셋 허브](../dataset_schema.md)).

## 어떻게 도나

- 정의는 `dagster/dockerfile.d/src/src/dagster_project/`에 있다.
  `definitions.py`가 `defs/`를 `load_defs`로 자동발견해 하나의 `Definitions`로 묶는다.
- 데이터셋마다 `defs/<dataset>/`(적재 `assets.py`, dbt 모델은 `dbt_assets.py`)를 두고,
  공유 리소스는 `defs/resources.py`, 공통 로직은 `common/`에 둔다.
- 다른 스택과의 연결(경로는 위 디렉터리 기준):
  - dbt → k8s Trino: `common/dbt.py`
  - Spark: `defs/poc/resources.py`의 `SparkOperatorResource`가 `SparkApplication`을 제출·폴링한다
  - Flink: `defs/flink/resources.py`의 `FlinkSessionResource`
  - Iceberg 유지보수: `defs/maintenance.py`가 `common/trino.py`의 `TrinoResource`로 Trino에 맡긴다
- 호스트 실행 절차는 철거와 함께 지웠다(#337). 마지막 판본은 커밋 `ea3aee9`의 `docs/setup.md` §5.

## 개요

Dagster는 **자산(asset) 중심 오케스트레이터**다. "어떤 태스크를 어떤 순서로"가 아니라
"어떤 데이터 자산이 무엇에 의존하는가"를 선언하고, 그 그래프에서 실행 계획을 유도한다.
프로세스는 셋으로 나뉜다 — **webserver**(UI·GraphQL) / **daemon**(스케줄·센서·런큐) /
**code server**(사용자 코드 로드). 셋은 같은 **instance**(메타 스토리지)를 공유해야 서로를 본다.

- 이 저장소 고정 버전: **dagster 1.12.12 / dagster-* 0.28.12**

## 왜 이걸 골랐나 — 호스트 실행 (in-cluster 판본은 철거된 이력)

> ⚠️ **현행은 호스트 Dagster**(`host-dagster` profile)이고 **철거 대상**이다(#337) — 새 데이터셋은 Airflow가 맡는다.
> in-cluster 판본은 ArgoCD 전환으로 철거됐다([../argocd-gitops.md](../argocd-gitops.md) D6 — `k8s/dagster/` 삭제).
> 이 절 아래는 **in-cluster 배치 결정과 대안 비교의 이력**이다 — 현행 서술로 읽지 않는다.

**in-cluster 판본에서는 오케스트레이터도 클러스터 워크로드였다**. webserver·daemon을 구 kind 클러스터
`lakehouse`의 Deployment 2개로 두고 UI는 `http://dagster.localtest.me:8080` Ingress로 냈다.
Spark·Flink·SeaweedFS·CNPG와 **같은 층**에 놓여 컨트롤 플레인만 다른 실행 환경에 있던 상태가
끝났었으나, 철거로 **다시 호스트로 돌아왔다**.

### 무엇이 바뀌었었나 — 우회 경로의 소멸(이력)

호스트 Dagster는 클러스터에 닿기 위해 **port-forward**(카탈로그 PG 15432 —
S3는 클러스터 밖 스택 A 컨테이너라 `localhost:8333` 직결)가 필요하다(당시의 Spark Connect TLS Ingress 경로는 철거됐다).
in-cluster 판본에서는 이 전부가 **서비스 DNS 직결**로 대체됐었다. 현행 실행 경로는 아래 표의 **왼쪽 열**이고,
값(포트·호스트)의 정본은 [../operations.md](../operations.md) §1-2다 — 표는 철거 당시의 대비 기록이다.

| 축 | 호스트 Dagster | in-cluster (철거) |
| --- | --- | --- |
| Spark Connect | (철거) | `sc://spark-connect:15002` (평문) |
| S3 | `http://localhost:8333` (스택 A 컨테이너 직결) | `http://seaweedfs:8333` (ExternalName → 클러스터 밖) |
| 카탈로그 PG | `localhost:15432` (port-forward) | `catalog-postgres-rw:5432` |
| 메타 PG | compose `postgres` | 같은 CNPG의 `dagster` DB |

in-cluster에서 평문 gRPC가 된 것은 **보안이 낮아진 게 아니라 구간이 사라진 것**이었다 — TLS는 호스트↔클러스터
구간의 통제이고 in-cluster에는 그 구간 자체가 없었다. 호스트로 돌아온 현행은 그 구간이 다시 있으므로 TLS가 전제다.

### 대안 비교

| 선택지 | 판정 | 이유 |
| --- | --- | --- |
| **raw 매니페스트** | ✅ 채택 | 이 저장소의 워크로드 층 패턴(Flink 세션·SeaweedFS·CNPG Cluster 모두 raw). `resources`·probe·관측 주석을 직접 통제해 예산표가 거짓이 될 여지가 없다 |
| 공식 Helm 차트 `dagster/dagster` | 🔎 미채택 | 업스트림 표준이지만 전제가 어긋난다 — 아래 참조 |
| `DefaultRunLauncher` | ✅ 채택 | run이 daemon 파드의 서브프로세스라 자원 상한이 **파드 하나로 예측 가능**하다 |
| `K8sRunLauncher`(run당 Pod) | 🔎 후속 | 학습 가치가 크지만 일시 파드가 Spark와 CPU를 다퉈 경계를 다시 짜야 한다 |
| 전용 gRPC 코드서버(3-way) | 🔎 후속 | "Terminate run"이 크로스 파드로 닿게 되지만 파드가 하나 더 늘어난다 |

**Helm 차트를 안 쓴 이유**는 품질이 아니라 **전제**다. 차트는 `K8sRunLauncher` + gRPC 코드서버 +
자체 PostgreSQL subchart를 전제로 설계돼 있어, 이 프로젝트가 고른 셋(DefaultRunLauncher · 임베디드
코드서버 · 기존 CNPG 재사용)을 **전부 override**해야 한다. 게다가 `resources`를 명시하지 않으면
BestEffort로 떠 예산표가 처음부터 거짓이 되는데, 그 함정은 Flink Operator에서 이미 겪었다.
차트의 override 키 이름은 **미확인**이다 — raw를 택했으므로 확인할 필요가 없어졌다.

**오퍼레이터는 없다.** Spark·Flink·CNPG는 오퍼레이터를 Helm으로 설치하고 워크로드는 raw YAML로 두는데,
Dagster에는 오퍼레이터라는 층이 아예 없어 **워크로드 축 하나**로만 존재한다.

### 원격 컴퓨트 트리거 — 경로가 셋이고 이유가 다 다르다

`DefaultRunLauncher`라 **run 실행 자체에는 k8s API가 필요 없다**
(run = daemon의 서브프로세스 — in-cluster 판본에선 daemon 파드).
API 권한이 필요한 것은 **원격 컴퓨트를 부르는 자산들**뿐이고, 그 호출 방식이 셋으로 갈린다.

| 경로 | 수단 | 왜 이 형태인가 |
| --- | --- | --- |
| **SQL 엔진** | 자체 `TrinoResource` — dbapi 래퍼(k8s Trino) | 공식 Trino 리소스가 없다. 연결을 `execute` 호출 시점에 맺어 무관한 run이 Trino 가용성에 묶이지 않는다(구 `LazyPySparkResource`는 Connect 철거로 제거) |
| **Spark 배치** | 자체 `SparkOperatorResource` — `SparkApplication` CR 제출·폴링 | 🔴 오퍼레이터 watch가 죽어 상태가 **영구 고착**한 전례가 있어 **driver 파드 phase를 보조 신호로 병행**한다 |
| **Flink 배치** | 자체 `FlinkSessionResource` — `FlinkDeployment` 기동 + `sql-client` **exec 스트림** + 회수 | 잡이 jar가 아니라 SQL이라 CRD 제출 경로가 없고, `PipesK8sClient`는 §C5 조건 2와 충돌한다 |

🔴 **`PipesK8sClient`는 쓰지 않는다.** `dagster-k8s`는 **미설치**이고, Pipes가 띄우는 K8s Job/Pod
형태는 [conventions/k8s.md](../conventions/k8s.md) §C5 조건 2(*"stdout이 컨테이너 로그가 되는
Job/파드 형태로 만들지 않는다"*)와 정면 충돌한다. [redesign.md](../redesign.md) §3의 종전 서술은
**착수 전 계획이 남아 있던 것**이며 교정됐다.

⚠️ **Flink 경로만 세션 클러스터의 수명까지 진다** — 자산의 `finally`가 `teardown()`을 부른다.
Spark 배치는 잡 1회가 곧 CR 1개라 그 축이 없다. **같은 "제출·폴링"으로 뭉쳐 읽지 않는다.**

in-cluster 판본에서 권한은 Role **`dagster-compute-submit`** 하나에 모였다
(철거된 `k8s/dagster/dagster-rbac.yaml` — git 이력).
🔴 그중 **`pods/exec`가 가장 넓다** — Flink 파드 안에서 임의 명령을 실행할 수 있다는 뜻이고,
편의가 아니라 위 §C5 조건 2의 **대가**다. 범위는 `default` 네임스페이스 Role에 갇혀 있었다(ClusterRole 아님).

## 운영 메모

> in-cluster 판본 운영 중 얻은 기록이다. 실행 위치에 묶인 서술은 「in-cluster 판본」으로 표기했다.

### run 고아 — `run_monitoring`의 health check가 없다

`DefaultRunLauncher`는 `supports_check_run_worker_health`가 `False`다. 그래서 **daemon이 재시작하면
(in-cluster 판본에선 daemon 파드) 진행 중이던 run이 `STARTED`로 고아가 된다** — 이것이
`K8sRunLauncher` 후속 과제의 첫 근거다.

🔴 이 문서는 한때 「`run_monitoring`을 켜면 `NotImplementedError`」라 적었다. **dagster 1.12에서는 거짓이다** —
monitoring daemon은 런처가 health check를 지원하지 않으면 **그 단계만 건너뛰고**
(`_daemon/monitoring/run_monitoring.py` `monitor_started_run`), 시작·취소 타임아웃·`max_runtime_seconds`·
**끝난 run의 pool slot 회수**는 그대로 돈다. 예외는 런처의 `check_run_worker_health`를 **직접** 부를 때만 난다.
resume 미지원 런처의 제약은 `max_resume_run_attempts` > 0일 때뿐이고 기본값은 0이다.

현재는 **켜지 않았다** — 켜서 얻는 것 중 쓰이는 것이 없다(아래).

#### pool slot은 끝난 run에서 자동으로 돌아오지 않는다

step이 slot을 쥔 채 run worker가 죽으면(예: step 시작 전 env 미설정) run은 `FAILURE`인데
claimed slot은 남고, 같은 pool의 step은 `Step blocked by limit for pool <p>`로 **무한 대기**한다
(NVD 이관 전 재현, #305).
끝난 run의 slot을 회수하는 코드는 **`MonitoringDaemon` 한 곳**이고 `run_monitoring.enabled: true` **와**
`free_slots_after_run_end_seconds` 설정이 둘 다 있어야 돈다(`_daemon/monitoring/concurrency.py`).
회수 대상은 인스턴스 DB 전체라 `dagster asset materialize`로 띄운 run도 daemon이 떠 있으면 회수된다.

- **켤 조건**: Dagster 자산이 다시 `pool=`을 쓰게 되면 `dagster.yaml`에 아래를 함께 넣는다.
  지금은 `pool=` 사용처가 0건이라 넣지 않는다(NVD는 Airflow로 이관됐다).
  ```yaml
  run_monitoring:
    enabled: true
    max_resume_run_attempts: 0  # DefaultRunLauncher는 resume 미지원
    free_slots_after_run_end_seconds: 60
  ```
  ⚠️ 켜면 기본 `start_timeout_seconds`(180초)도 함께 발효된다 — STARTING에 묶인 run을 실패로 바꾼다.
- **즉시 회수**(daemon 없이): `instance.event_log_storage.free_concurrency_slots_for_run(<run_id>)`.
  남은 점유는 `get_concurrency_info(<pool>).claimed_slots`로 본다.
- Airflow Pool에는 이 축이 **없다** — 점유를 매번 TaskInstance 상태(`queued`·`running`, 옵션 `deferred`)로
  세므로(`airflow/models/pool.py` `Pool.slots_stats`, 3.2.2) 실패한 태스크는 즉시 빠진다.
  남는 것은 `running`에 멈춘 좀비 태스크가 스케줄러에 정리될 때까지 slot을 쥐는 경우다.

### 성공한 run이 관측 실패를 가린다

첫 in-cluster 실행에서 자산은 `RUN_SUCCESS`인데 **compute log의 S3 업로드가 실패**하고 있었다.
Dagster는 compute log 업로드 예외를 삼키므로 **run 상태만 보면 알 수 없다** — 버킷을 직접 봐야 드러난다.
⇒ 관측 경로는 "run이 성공했다"가 아니라 **"로그가 목적지에 도착했다"** 로 확인한다.

### 이미지 — 베이스 버전이 dbt/pyspark에 묶인다

pyspark 3.5 시절 `python:3.13-slim`으로는 **빌드가 통째로 실패**했다. `pyspark[connect]<3.6`이 `numpy<2`를
요구하는데 numpy 1.26.x에는 cp313 휠이 없어 소스 빌드로 떨어지고 `-slim`에 컴파일러가 없었다.
pyspark 4.1로 오르며 그 numpy 상한은 **풀렸다**. 다만 3.13 베이스 빌드는 아직 검증하지 않아 베이스는 **3.12**로 둔다.

### `.dockerignore`는 조용히 죽는다

패턴은 **빌드 컨텍스트 루트 기준**인데 이 저장소의 코드는 전부 `src/` 아래에 있다.
그래서 `.venv/`·`logs/`·`storage/` 같은 접두어 없는 패턴은 **아무것도 매칭하지 않았고**,
그 결과 **호스트 venv가 통째로 이미지에 들어갔다.**
규칙이 *있다*는 것과 *매칭된다*는 것은 다른 축이다 — 고친 뒤에는 **이미지 크기로 효과를 확인**한다.

### 두 DB, 두 계정

`POSTGRES_*`(메타)와 `ICEBERG_CATALOG_*`(카탈로그)는 in-cluster 판본에서 처음으로 갈렸다.
`common/constants.py`가 후자 미지정 시 전자로 **폴백**하므로 빠뜨리면 **접속은 되고 접근에서 거부**된다.
철거 전 배치의 기록은 [conventions/dagster.md](../conventions/dagster.md) §K8s in-cluster 배포.

## 교훈

- [Dagster 오케스트레이션 — 에러 없이 사라진 에셋들](../../wiki/dagster-orchestration.md)
- [Dagster 파티션 — 날짜를 키로 삼을 때 어긋나는 것들](../../wiki/dagster-partitions.md)

## 참고

외부 공식 문서는 [`../references.md`](../references.md)에 단일 관리한다 — URL을 여기 복제하지 않는다.
이 문서와 직접 관련된 항목: Dagster 배포(OSS) · `dagster.yaml` · dagster-aws(S3 compute log) ·
dagster-k8s · CloudNativePG.

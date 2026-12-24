# PIPELINE STUDY

같은 레이크하우스(S3 raw → Iceberg bronze → dbt silver/gold)를 **여러 스택으로 구현하고 갈아끼우며 비교한**
학습 저장소다. 오케스트레이터·실행 환경·SQL 엔진·카탈로그 DB를 바꿀 때마다 무엇을 왜 바꿨는지 남긴다.
소재는 공개 보안·DB 데이터다.

> 이 문서와 [`docs/`](docs/README.md)의 독자는 둘이다 — **위층은 검토자**(무엇을 왜 만들었나를 몇 분에),
> **아래층·`docs/`는 학습자**(클론해 자기 환경에서 돌리고 고친다). 위층은 「빠른 시작」 앞까지다.

```text
공개 API·피드 (NVD · CISA KEV · GeekNews · GitHub)
  → S3 raw 스냅샷               Airflow 수집 태스크 (GitHub 트렌드는 여기까지)
  → Iceberg bronze              Airflow 적재 태스크
  → dbt silver/gold             Airflow Cosmos → k8s Trino
  → Discord 알림 · 노트북 탐색 · 분석 리포트
```

## 구현해 본 스택

상태 범례는 [아키텍처 목차](docs/architectures/README.md)와 같다 — ✅ 채택 / 🚧 채택·이행중(PoC 게이트) / ⛔ 철거.
목차는 철거 행을 「철거(#번호)」로 적는다.

| 영역 | 기술 | 상태 | 역할 한 줄 | 상세 |
| --- | --- | --- | --- | --- |
| 오케스트레이션 | Airflow | ✅ | 클러스터 안 오케스트레이터 — 보안 데이터셋의 적재·dbt 변환·알림 발신을 실행한다 | [airflow](docs/architectures/airflow.md) |
| 오케스트레이션 | Dagster | ⛔ | 철거됨(#337) — 마지막 판본은 커밋 `ea3aee9` | [dagster](docs/architectures/dagster.md) |
| SQL 변환 | dbt · Trino | 🚧 | silver/gold 변환 — dbt가 k8s Trino에서 SQL을 실행하고, Trino는 Iceberg 유지보수도 맡는다 | [trino](docs/architectures/trino.md) |
| SQL 변환 | compose Trino | ⛔ | 다른 카탈로그 DB(compose postgres)를 보던 두 번째 Trino — #236에서 철거했다 | [trino](docs/architectures/trino.md) |
| SQL 변환 | dbt-spark | ⛔ | Spark Connect 위의 dbt 엔진 — Connect 철거 결정으로 #231에서 dbt-trino로 옮겼다 | [spark](docs/architectures/spark.md) |
| 테이블·카탈로그 | Iceberg · CNPG | ✅ | 테이블 포맷과 JDBC 카탈로그 — 모든 엔진이 카탈로그 `iceberg` 하나를 공유한다 | [cnpg](docs/conventions/k8s/cnpg.md) |
| 스토리지 | SeaweedFS | ✅ | S3 호환 오브젝트 스토리지 — 클러스터 밖 컨테이너(Terraform 스택 A) | [storage](docs/architectures/storage.md) |
| 컴퓨트 | Spark | 🚧 | 대용량 배치 엔진 — Spark Operator가 `SparkApplication`을 실행한다 | [spark](docs/architectures/spark.md) |
| 컴퓨트 | Spark Connect · Thrift | ⛔ | 상주 SQL 엔드포인트(Thrift는 선언만) — 소비자를 k8s Trino로 옮긴 뒤 #236에서 철거했다 | [spark](docs/architectures/spark.md) |
| 컴퓨트 | Flink | 🚧 | 스트림 엔진 PoC — Iceberg 스트리밍 읽기, 세션 클러스터는 쓸 때만 띄운다 | [flink](docs/architectures/flink.md) |
| 플랫폼 | Kubernetes | 🚧 | 로컬 단일 노드 플랫폼 — kind on Podman | [k8s](docs/architectures/k8s.md) |
| 플랫폼 | Docker Compose | ⛔ | 단일 호스트 실행 환경 — 마지막 용도(호스트 Dagster)와 함께 #337에서 철거했다 | [docker](docs/architectures/docker.md) |
| 배포 | ArgoCD | ✅ | `gitops/`의 선언으로 클러스터 앱을 수렴시킨다 | [argocd](docs/architectures/argocd.md) |
| 배포 | Terraform | ✅ | 스택 A(클러스터·S3) · 스택 B(ingress·ArgoCD) | [terraform](docs/architectures/terraform.md) |
| 배포 | Docker | ✅ | 컨테이너 이미지 빌드 — Airflow·Spark·Flink·Kafka Connect 러너 이미지를 굽는다(compose는 철거) | [docker](docs/architectures/docker.md) |
| 관측 | Prometheus | ✅ | 클러스터 안 메트릭 수집 | [monitoring](docs/architectures/monitoring.md) |

도입하지 않은 것: [Kafka](docs/architectures/kafka.md)(스트림 소스는 Iceberg가 대신한다 — `k8s/kafka/`는 학습 PoC 창) ·
[DuckDB](docs/architectures/duckdb.md) · [OCI k3s](docs/architectures/oci.md)(보류).

## 갈아끼운 이력과 이유

1. **오케스트레이터** — Dagster → Airflow. Dagster의 클러스터 안 배치는 ArgoCD 전환 때 거두고 호스트로 돌렸고,
   그러자 클러스터에 정기 실행 주체가 없었다. 도구 비교가 아니라 실행 위치가 이유다 —
   [Airflow 「왜 이걸 골랐나」](docs/architectures/airflow.md) · [재설계 「그 외 결정」](docs/redesign.md#그-외-결정) ·
   [Dagster 철거 기록](docs/architectures/dagster.md)
2. **실행 환경** — Docker Compose → kind on Podman + ArgoCD + Terraform. 단일 호스트의 자원 상한과
   스케일아웃 경로 부재를 넘고, 오케스트레이터 ↔ 원격 컴퓨트 분리를 로컬에서 재현하려 했다 —
   [재설계 「배경과 목표」](docs/redesign.md#1-배경과-목표)
3. **dbt 엔진** — compose Trino → dbt-spark on Spark Connect → k8s Trino. Spark Connect를 철거하기로 하며
   dbt-spark가 붙을 서버가 사라졌고, 그 경로는 어댑터 계약이 아니라 pyspark 내부 동작에 얹혀 있었다.
   타깃은 #231에서 옮기고 서버는 #236에서 지웠다. Spark 시절 dbt 결과와의 값 대조는 하지 않았다 —
   [재설계 「Trino 제거 결정 번복」](docs/redesign.md#trino-제거-결정-번복) · [Trino 이행 상태](docs/architectures/trino.md)
4. **데이터 서비스** — 카탈로그 Postgres는 Deployment + `emptyDir` → CNPG(재기동만으로 카탈로그가 소멸했다),
   S3는 클러스터 안 → 밖 컨테이너(재생성 때 레이크가 같이 사라졌다) — [재설계 「그 외 결정」](docs/redesign.md#그-외-결정)
5. **데이터셋** — 의료·수문·시장 → 보안·DB. 나머지는 지우지 않고 동결했다 —
   [데이터셋 허브 「데이터셋 축 결정」](docs/dataset_schema.md#데이터셋-축-결정)

지금 지키는 불변식은 둘이다 — 모든 엔진이 같은 JDBC 카탈로그 `iceberg`를 본다. 처음엔 Spark·Flink와
Dagster·Trino가 다른 카탈로그 이름을 써 서로의 테이블이 보이지 않을 상태였고, `iceberg`로 통일했다 —
[k8s 컨벤션 §11](docs/conventions/k8s.md#11-오브젝트-스토어iceberg-카탈로그-정합). 엔진 버전은 최신이 아니라
Iceberg가 지원하는 짝으로 고정한다([Spark](docs/architectures/spark.md) · [Flink](docs/architectures/flink.md)).

## 소재 — 보안·DB 데이터

세 질문을 둔다 — ① DB 엔진별 CVE 패치 리드타임·KEV 비율 ② 트렌드 ↔ 취약점 ③ CVE → CWE → CAPEC·ATT&CK.
NVD·KEV·GeekNews는 gold와 Discord 알림까지, GitHub 트렌드는 raw 수집까지 구현됐고 MITRE·DB 엔진 원천은
판정만 끝났다. 상태는 [데이터셋 허브](docs/dataset_schema.md).

## 교훈 하이라이트

- [엔진마다 값이 갈리는 SQL](wiki/cross-engine-sql.md) — "양쪽에서 돈다"와 "양쪽에서 같은 값이 나온다"는 다른 기준이다.
- [Dagster 오케스트레이션](wiki/dagster-orchestration.md) — Dagster에서 가장 무서운 실패는 예외가 아니라 침묵이다.
- [kubectl로 판정하기](wiki/kubectl-judgement.md) — 부정 결과는 관측 경로가 살아 있었을 때만 유효하다.

## 빠른 시작

> **환경 등급**: 이 저장소의 클러스터(kind on Podman, macOS)와 스택 A 컨테이너는 **dev(개발·검증) 환경**이다.
> 운영(prod) 환경이 아니며, 운영 배포 대상은 아직 없다([OCI k3s](docs/architectures/oci.md)는 보류).

**전제**([환경 세팅 「검증 환경」](docs/setup.md#검증-환경)):

- 호스트: macOS · Apple Silicon(arm64)
- 컨테이너 런타임: podman 5.x · `podman machine`(applehv VM) · **rootful**
- VM 크기: 8 CPU · 26702 MiB · 93 GiB

명령은 저장소 **루트 체크아웃**에서 실행한다. 도구 설치·`.env`·스택 A 변수 준비·내리기 등 상세는
[환경 세팅](docs/setup.md)(클러스터는 [§3](docs/setup.md#3-로컬-kubernetes))을 위에서 아래로 따른다.

```shell
git clone https://github.com/Melting-Face/pipeline-study.git && cd pipeline-study
cp .env.example .env

scripts/k8s-up.sh
terraform -chdir=terraform/cluster/kind init                # 클러스터 + SeaweedFS 컨테이너 + 버킷
terraform -chdir=terraform/cluster/kind apply
export KUBECONFIG=~/.kube/lakehouse.config
./scripts/k8s-secrets.sh                  # 앱보다 먼저 — Airflow Secret 8종 포함
terraform -chdir=terraform/platform init
terraform -chdir=terraform/platform apply   # 기본값: kind-lakehouse · 8080 · target_revision=main

kubectl get applications -n argocd        # 전부 Synced · Healthy 면 수렴
```

클러스터는 **Terraform 스택 A**, ingress-nginx·ArgoCD는 **스택 B**가 만들고, 오퍼레이터 이하는
**ArgoCD가 `gitops/charts/`에서 수렴**시킨다(`git push`로 바뀐다). 데이터 층(카탈로그 CNPG·Trino)도
ArgoCD 앱이고, S3(SeaweedFS)만 스택 A의 컨테이너다 — 절별 전제는 [환경 세팅 「절별 전제」](docs/setup.md#절별-전제).

웹 UI(ArgoCD·Airflow·Trino·Flink·Prometheus) 주소와 로그인 방법은
[환경 세팅 §3-1 접근 경로](docs/setup.md#3-1-접근-경로)에 모아 두었다.

> 이 프로젝트의 로컬 컨테이너 런타임은 `podman`이다. 문서에 남아 있는
> `docker compose` 예시는 `podman compose`로 실행한다.

## 주요 작업

데이터셋별 질문은 달라도 위 처리 패턴은 재사용한다.

| 축 | 하는 일 | 규칙 정본 |
| --- | --- | --- |
| 파이프라인 | raw 착지 → Iceberg 적재, dbt 변환, 오케스트레이션 | [Airflow](docs/conventions/airflow.md) · [dbt](docs/conventions/dbt.md) · 철거 기록 [Dagster](docs/conventions/dagster.md) |
| 분석 | gold 지표·코호트, 노트북 탐색, 리포트 | [분석](docs/conventions/analysis.md) |

데이터셋과 분석 질문은 [데이터셋 허브](docs/dataset_schema.md), 전체 구성과
데이터 흐름은 [아키텍처 개요](docs/architectures/overview.md)에서 확인할 수 있다.

### dbt 모델 작업

모델은 `dagster/dockerfile.d/src/dbt_pipelines/models/<dataset>/` 아래에 둔다.
레이어·네이밍·`source()`·`fqn:` 셀렉터 규칙은 [dbt 컨벤션](docs/conventions/dbt.md),
실행 전제는 [환경 세팅 §8](docs/setup.md#8-문제-해결)을 따른다.

```shell
cd dagster/dockerfile.d/src
uv run dbt build --project-dir dbt_pipelines --profiles-dir dbt_pipelines
```

### 노트북과 분석

탐색은 dbt CLI와 같은 가상환경의 Jupyter Lab을 사용한다. 실행법은
[노트북 안내](notebooks/README.md), 결론 수치와 리포트 규칙은
[분석 컨벤션](docs/conventions/analysis.md)이 정본이다.

```shell
cd dagster/dockerfile.d/src
uv run --group notebook jupyter lab --port 8889 --notebook-dir ../../../notebooks
```

분석 리포트는 `docs/analyses/`에 두며, 작성 규약은
[분석 리포트 안내](docs/analyses/README.md)를 따른다.

### 검사

```shell
pre-commit run --all-files
bash images/airflow/tests/lib.test.sh       # Airflow lakehouse 패키지 단위 테스트(접속 없음, CI 필수 체크)
```

테스트 계층과 각 성공 신호가 보증하는 범위는 [테스트 규약](docs/test.md)에 있다.

## 문서 지도

[문서 홈](docs/README.md)은 독자별 4칸으로 나뉜다.

| 칸 | 문서 | 언제 읽는가 |
| --- | --- | --- |
| 둘러보기 | [아키텍처 개요](docs/architectures/overview.md) | 서비스 위치, 데이터 흐름, 컴퓨트·스토리지 관계 |
| 둘러보기 | [데이터셋 허브](docs/dataset_schema.md) | 데이터셋 축 결정, 데이터셋별 용도·상태·도달 계층 |
| 따라 하기 | [환경 세팅](docs/setup.md) | 최초 설치, 기동·접속·회수, 자주 만나는 함정 |
| 따라 하기 | [운영](docs/operations.md) | 환경변수 전파, 보존 정책, 운영 절차 |
| 기여자·에이전트용 규칙 | [코딩 컨벤션](docs/conventions/README.md) | Python·Airflow·dbt·Docker·Kubernetes·Terraform 규칙(Dagster는 철거 기록) |
| 기여자·에이전트용 규칙 | [보안·거버넌스](docs/security.md) | 원천 데이터·비밀정보·DUA·공개 통제 |
| 기여자·에이전트용 규칙 | [참고 문서](docs/references.md) | 설계와 규칙이 근거로 삼는 외부 1차 문서 |
| 결정 기록 | [재설계](docs/redesign.md) | Kubernetes 단일 플랫폼 목표와 단계별 게이트 |

열린 항목은 [Issues](https://github.com/Melting-Face/pipeline-study/issues)에 있다.
문서는 한국어로 작성하고 식별자·명령어·경로는 원문 그대로 표기한다. 규칙을 바꿀
때는 [문서 동기화 규약](docs/doc-sync.md)에 따라 정본과 요약 문서를 함께 갱신한다.

## AI 에이전트 작업 방식

Claude Code와 Codex는 같은 전문 역할 체계를 쓰고, 메인 에이전트가 작업을 분해해 역할을 배정한다.
비가역 작업(커밋·푸시·배포·외부 발행)은 사용자가 최종 승인한다.
상세: [에이전트 오케스트레이션](docs/conventions/agents.md) · [Codex 구성](docs/conventions/codex.md) ·
[`CLAUDE.md`](CLAUDE.md) · [`AGENTS.md`](AGENTS.md)

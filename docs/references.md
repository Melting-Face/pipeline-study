# 참고 문서 (외부 표준·출처)

이 프로젝트의 규칙·설계가 근거로 삼는 외부 표준과 문서를 모은다. 각 문서의 `참고` 섹션은
여기의 항목을 링크한다(단일 출처 — [`doc-sync.md`](doc-sync.md)).

🔴 **상태 컬럼은 마커까지다.** 버전·실증 내역·`미확인` 항목은 여기 적지 않는다 —
표는 **인덱스**이지 진행 보고가 아니고, 그런 서술은 손대지 않아도 낡는다
(시제 축 — [`doc-sync.md`](doc-sync.md) §실무 규칙). 상세는 각 참조 문서와
`$OBSIDIAN_VAULT/status/`에 둔다.

## 코딩 철학·규칙

| 표준 | 용도 | 참조 문서 |
| --- | --- | --- |
| [PEP 20 — The Zen of Python](https://peps.python.org/pep-0020/) | 단순함·명시적·가독성 | [philosophy.md](philosophy.md) |
| [12-Factor App](https://12factor.net/config) | 설정/비밀정보는 환경변수 참조 | [philosophy.md](philosophy.md) · [operations.md](operations.md) |
| [Rule of Three / DRY](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming)) | 3회 반복부터 추출 | [philosophy.md](philosophy.md) |
| [PEP 8](https://peps.python.org/pep-0008/) · [PEP 257](https://peps.python.org/pep-0257/) | 스타일·docstring | [conventions/python.md](conventions/python.md) |
| [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) | docstring(Google 스타일) | [conventions/python.md](conventions/python.md) |
| [Conventional Commits](https://www.conventionalcommits.org/) | 커밋 메시지 규약 | [conventions/general.md](conventions/general.md) |
| [ISO 31000 — Risk management](https://www.iso.org/iso-31000-risk-management.html) | 리스크 분류·등급·대응 전략의 어휘 | [risk.md](risk.md) |
| [ISO/IEC 25012 — Data quality model](https://www.iso.org/standard/35736.html) | 데이터 품질 **차원** 구분의 근거 | [conventions/data-quality.md](conventions/data-quality.md) |
| [DAMA — Body of Knowledge](https://www.dama.org/cpages/body-of-knowledge) | 데이터 거버넌스·품질 관리 체계 | [conventions/data-quality.md](conventions/data-quality.md) |

## 도구

| 도구 | 용도 | 참조 문서 |
| --- | --- | --- |
| [ruff](https://docs.astral.sh/ruff/) | Python lint·format | [conventions/python.md](conventions/python.md) |
| [sqlfluff](https://docs.sqlfluff.com/) | SQL lint·format (trino dialect) | [conventions/dbt.md](conventions/dbt.md) |
| [uv](https://docs.astral.sh/uv/) | 의존성·가상환경 | [conventions/python.md](conventions/python.md) |
| [Claude Code — 사용자 정의 subagent](https://code.claude.com/docs/ko/sub-agents) | 워커 프론트매터 규약(`tools`·`skills`·`disallowedTools`·`hooks`) | [skills.md](skills.md) · [conventions/agents.md](conventions/agents.md) |
| [Claude Code — Agent Skills](https://code.claude.com/docs/ko/skills) | 스킬 구조·`SKILL.md`·호출 경로 | [skills.md](skills.md) |

## 플랫폼·프레임워크

| 문서 | 용도 | 참조 문서 |
| --- | --- | --- |
| [Dagster](https://docs.dagster.io/) | 오케스트레이션·에셋·리소스 | [conventions/dagster.md](conventions/dagster.md) · [architectures/overview.md](architectures/overview.md) |
| [dagster-dbt](https://docs.dagster.io/integrations/dbt) | dbt 통합(`@dbt_assets`) | [conventions/dbt.md](conventions/dbt.md) |
| [dbt-trino](https://github.com/starburstdata/dbt-trino) | dbt Trino 어댑터 | [conventions/dbt.md](conventions/dbt.md) |
| [Apache Iceberg](https://iceberg.apache.org/) | 테이블 포맷(JDBC 카탈로그) | [architectures/overview.md](architectures/overview.md) |
| [Trino](https://trino.io/docs/current/) | 쿼리 엔진 | [architectures/overview.md](architectures/overview.md) · [resource-sizing.md](resource-sizing.md) |
| [SeaweedFS](https://github.com/seaweedfs/seaweedfs) | S3 호환 오브젝트 스토리지 | [architectures/storage.md](architectures/storage.md) · [architectures/overview.md](architectures/overview.md) |

## 처리·배포 기술 (architectures)

| 기술 | 상태 | 참조 문서 |
| --- | --- | --- |
| [Docker Compose](https://docs.docker.com/reference/compose-file/) | ✅ 채택(배포) | [architectures/docker.md](architectures/docker.md) · [conventions/docker.md](conventions/docker.md) |
| [Apache Spark](https://spark.apache.org/docs/latest/) | 🚧 채택·이행중 | [architectures/spark.md](architectures/spark.md) |
| [Apache Flink](https://flink.apache.org/documentation/flink-stable/) | 🚧 채택·이행중 | [architectures/flink.md](architectures/flink.md) |
| [Kubernetes](https://kubernetes.io/docs/home/) | 🚧 채택·이행중 | [architectures/k8s.md](architectures/k8s.md) · [conventions/k8s.md](conventions/k8s.md) |
| [Argo CD — Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/) — ServerSideApply·SkipDryRun·Prune=false·Delete=false (R1) | ✅ 채택(GitOps) | [architectures/argocd.md](architectures/argocd.md) · [argocd-gitops.md](argocd-gitops.md) |
| [Argo CD — ApplicationSet 리소스 변경 통제](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Controlling-Resource-Modification/) — preserveResourcesOnDeletion (R2) | ✅ 채택(GitOps) | [architectures/argocd.md](architectures/argocd.md) |
| [Argo CD — Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/) — `helm.sh/resource-policy: keep` 지원 (R3) | ✅ 채택(GitOps) | [architectures/argocd.md](architectures/argocd.md) |
| [cert-manager Helm values](https://raw.githubusercontent.com/cert-manager/cert-manager/master/deploy/charts/cert-manager/values.yaml) — `crds.enabled`·`crds.keep` (R4) | 🔎 철거(재도입 시 근거) | [architectures/argocd.md](architectures/argocd.md) |
| [ASF Release Distribution Policy](https://infra.apache.org/release-distribution.html) — 구버전 링크 삭제·archive 보관 (R5) | ✅ 채택(GitOps) | [architectures/argocd.md](architectures/argocd.md) |
| [CloudNativePG charts](https://github.com/cloudnative-pg/charts) — CRD 템플릿의 keep (R6) | ✅ 채택(GitOps) | [architectures/argocd.md](architectures/argocd.md) |
| [kind — Rootless(pids_limit 절)](https://kind.sigs.k8s.io/docs/user/rootless/) — podman `pids_limit` 상향 + 클러스터 재생성 | ✅ 채택(로컬 K8s) | [conventions/k8s/pids.md](conventions/k8s/pids.md) |
| [containers.conf(5)](https://raw.githubusercontent.com/containers/common/main/docs/containers.conf.5.md) — `pids_limit`(0=무제한)·드롭인 경로 | ✅ 채택(로컬 K8s) | [conventions/k8s/pids.md](conventions/k8s/pids.md) |
| [systemd-system.conf(5)](https://raw.githubusercontent.com/systemd/systemd/main/man/systemd-system.conf.xml) — `DefaultTasksMax` = pid_max·threads-max·root cgroup pids.max 최솟값의 15% | ✅ 채택(로컬 K8s) | [conventions/k8s/pids.md](conventions/k8s/pids.md) |
| [Helm](https://helm.sh/docs/) | 🔎 K8s 패키징 | [conventions/k8s.md](conventions/k8s.md) |
| [Headlamp — 설치·인증](https://headlamp.dev/docs/latest/installation/) | ✅ 채택(데스크톱 앱) | [architectures/argocd.md](architectures/argocd.md) |
| [Headlamp 차트 values](https://raw.githubusercontent.com/kubernetes-sigs/headlamp/main/charts/headlamp/values.yaml) — 기본 `cluster-admin` | 🔎 인클러스터 기각 | [architectures/argocd.md](architectures/argocd.md) |
| [Headlamp Argo CD 플러그인](https://raw.githubusercontent.com/headlamp-k8s/plugins/main/argocd/README.md) — 직접 patch | 🔎 보류 | [architectures/argocd.md](architectures/argocd.md) |
| [Headlamp 플러그인 릴리스 검증](https://raw.githubusercontent.com/headlamp-k8s/plugins/main/docs/releases.md) — 설치기 미강제 | 🔎 보류 | [architectures/argocd.md](architectures/argocd.md) |
| [Robusta](https://docs.robusta.dev/master/) | 🚧 채택 결정(선행조건 뒤 배포) | [architectures/monitoring.md](architectures/monitoring.md) |
| [StarRocks — Iceberg catalog](https://docs.starrocks.io/docs/data_source/catalog/iceberg/) | 🔎 보류 | [architectures/trino.md](architectures/trino.md) |
| [ClickHouse — DataLakeCatalog](https://clickhouse.com/docs/reference/engines/database-engines/datalake) | 🔎 미채택 | [architectures/trino.md](architectures/trino.md) |
| [Prometheus](https://prometheus.io/docs/introduction/overview/) | ✅ 채택(클러스터 안 server 단독) | [architectures/monitoring.md](architectures/monitoring.md) · [conventions/monitoring.md](conventions/monitoring.md) |
| [Apache Kafka](https://kafka.apache.org/) | 🔎 미도입 유지 | [architectures/kafka.md](architectures/kafka.md) · [architectures/flink.md](architectures/flink.md) |
| [DuckDB](https://duckdb.org/docs/) | 🔎 미채택 | [architectures/duckdb.md](architectures/duckdb.md) · [conventions/analysis.md](conventions/analysis.md) |
| [Spark Kubernetes Operator](https://apache.github.io/spark-kubernetes-operator/) | ✅ 채택(오퍼레이터) | [architectures/operators.md](architectures/operators.md) · [conventions/k8s.md](conventions/k8s.md) |
| [Flink 차트 저장소](https://downloads.apache.org/flink/) — 현행 릴리스만 보관(구버전 404) | ✅ 채택(오퍼레이터) | [architectures/operators.md](architectures/operators.md) · [architectures/flink.md](architectures/flink.md) |
| [CloudNativePG](https://cloudnative-pg.io/) | ✅ 채택(오퍼레이터) | [architectures/operators.md](architectures/operators.md) · [conventions/k8s/cnpg.md](conventions/k8s/cnpg.md) |
| [CNPG operand 이미지 카탈로그](https://github.com/cloudnative-pg/postgres-containers) — 태그 형식·변형 타입 | ✅ 채택 | [architectures/operators.md](architectures/operators.md) · [conventions/k8s/cnpg.md](conventions/k8s/cnpg.md) |
| [Barman Cloud 플러그인(CNPG-I)](https://github.com/cloudnative-pg/plugin-barman-cloud) — 백업이 별도 컨테이너인 근거 | ✅ 채택(백업) | [architectures/operators.md](architectures/operators.md) · [conventions/k8s/cnpg.md](conventions/k8s/cnpg.md) |
| [MinIO](https://github.com/minio/minio) — 저장소 아카이브 상태의 1차 출처 | 🔎 교체 후보 **탈락** | [architectures/storage.md](architectures/storage.md) |
| [RustFS](https://github.com/rustfs/rustfs) — 정식 릴리스 도달·Apache 2.0 원문 / [문서](https://docs.rustfs.com) — S3 호환 범위·공식 Helm 차트 | 🔎 교체 후보 | [architectures/storage.md](architectures/storage.md) |
| [Ceph RADOS Gateway](https://docs.ceph.com/en/latest/radosgw/) — S3 호환 범위 | 🔎 교체 후보 **보류** | [architectures/storage.md](architectures/storage.md) |
| [Rook](https://rook.io/) — Ceph를 K8s에 올리는 오퍼레이터 | 🔎 교체 후보 **보류** | [architectures/storage.md](architectures/storage.md) |
| [Garage](https://garagehq.deuxfleurs.fr/) — 버저닝·object lock·SSE **미지원 명시**의 출처 | 🔎 교체 후보(약) | [architectures/storage.md](architectures/storage.md) |

### 엔진 버전·조합 판정에 쓴 1차 출처 (2026-08-23 확인)

**"최신이 아니라 Iceberg가 지원하는 짝"** 규칙을 실제로 판정할 때 근거로 삼은 A등급 1차 출처다.
🔴 **여기 모은 것은 결정의 근거이지 이행 기록이 아니다.** 두 축 모두 이행됐다 —
**Spark 4.1 상향은 ✅ 이행됐고**(러너 `spark-runner` 0.6.0 = Spark 4.1.3 · 클라이언트 `pyspark<4.2`,
`scripts/spark_connect_smoke.py` 관문 통과 뒤 상한을 올렸다),
**스트림 소스의 Iceberg changelog 전환은 2026-08-23 실행으로 이행됐다**(위 Flink 행 ·
[architectures/flink.md](architectures/flink.md) §스트리밍 왕복 실증).
**같은 날짜의 「결정」과 「실측」을 한 줄로 뭉개지 않는다.**

| 출처 | 용도 | 참조 문서 |
| --- | --- | --- |
| [Apache Spark 4.1.0 릴리스](https://spark.apache.org/releases/spark-release-4-1-0.html) | 상향 목표 버전의 GA 확인 | [architectures/spark.md](architectures/spark.md) |
| [Apache Spark 4.0.0 릴리스 노트](https://spark.apache.org/releases/spark-release-4-0-0.html) | 4.x 런타임 전제 — **Scala 2.13 전용**(`SPARK-45314`) · **JDK 17+**(`SPARK-45315`) | [architectures/spark.md](architectures/spark.md) |
| [Iceberg Multi-Engine Support](https://iceberg.apache.org/multi-engine-support/) | 엔진 지원 매트릭스 — Spark 상한이 **4.1**인 근거(**4.2 행 자체가 없다**) | [architectures/spark.md](architectures/spark.md) · [architectures/flink.md](architectures/flink.md) |
| [apache/spark-kubernetes-operator Releases](https://github.com/apache/spark-kubernetes-operator/releases) | 저장소가 핀한 chart 1.8.0(appVersion 1.0.0)의 **"drop Spark 3.5"** — 현행 조합이 지원 밖인 근거 | [architectures/spark.md](architectures/spark.md) |
| [Hadoop 3.4.0 릴리스 노트](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-common/release/3.4.0/RELEASENOTES.3.4.0.html) | S3A의 **AWS SDK v2 전환**(`HADOOP-18073`)·**v1 bundle 제거**(`HADOOP-18820`) — 버전이 아니라 **좌표가 바뀌는** 근거 | [architectures/spark.md](architectures/spark.md) |
| [Apache Flink CDC 3.6.0 릴리스 공지](https://flink.apache.org/2026/03/30/apache-flink-cdc-3.6.0-release-announcement/) | 지원 Flink가 **1.20.x · 2.2.x** — 현행 **2.1**과 짝이 아니라 DB CDC를 비권장한 근거 | [architectures/flink.md](architectures/flink.md) |
| [Iceberg Flink Writes](https://iceberg.apache.org/docs/latest/flink-writes/) | 싱크가 **체크포인트 완료 시점에 커밋** · upsert는 **format v2 + primary key** 필수 | [architectures/flink.md](architectures/flink.md) |
| [AWS SDK for Java v2 2.30.x CHANGELOG](https://raw.githubusercontent.com/aws/aws-sdk-java-v2/master/changelogs/2.30.x-CHANGELOG.md) | request checksum 기본 계산이 **`WHEN_SUPPORTED`로 전환**된 원문(기본 알고리즘 CRC32) | [conventions/k8s/checksum.md](conventions/k8s/checksum.md) |
| [AWS SDK for Java v2 2.30.0 릴리스 태그](https://github.com/aws/aws-sdk-java-v2/releases/tag/2.30.0) | 전환 판본이 **`2.30.0`**(2025-01-15)이라는 확정 — 체크섬 경계의 기준점 | [conventions/k8s/checksum.md](conventions/k8s/checksum.md) |
| [AWS SDK for Java 2.x — S3 checksums](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/s3-checksums.html) | 버전별 기본 동작 **표** — CHANGELOG와 값이 일치(A등급 2건 교차 확인) | [conventions/k8s/checksum.md](conventions/k8s/checksum.md) |
| [AWS SDKs·도구 레퍼런스 — Data integrity protections](https://docs.aws.amazon.com/sdkref/latest/guide/feature-dataintegrity.html) | 끄는 설정의 **이름·기본값** 3형태(env · config 키 · JVM 프로퍼티) | [conventions/k8s/checksum.md](conventions/k8s/checksum.md) |
| [Iceberg `1.6.1` 태그 `libs.versions.toml`](https://raw.githubusercontent.com/apache/iceberg/apache-iceberg-1.6.1/gradle/libs.versions.toml) | `iceberg-aws-bundle 1.6.1`의 번들 SDK = **`2.26.20`**(경계 **이전**) | [conventions/k8s/checksum.md](conventions/k8s/checksum.md) |
| [Iceberg `1.11.0` 태그 `libs.versions.toml`](https://raw.githubusercontent.com/apache/iceberg/apache-iceberg-1.11.0/gradle/libs.versions.toml) | `iceberg-aws-bundle 1.11.0`의 번들 SDK = **`2.44.4`**(경계 **이후**) | [conventions/k8s/checksum.md](conventions/k8s/checksum.md) |

🔴 **Iceberg 매트릭스는 정본 소스 경로를 틀리기 쉽다.** 위 페이지의 원본은 `apache/iceberg`
저장소의 **`site/docs/multi-engine-support.md`** 다. `docs/multi-engine-support.md`는 **부재**하고,
별도 저장소 `apache/iceberg-docs`의 사본은 **2023-10-06에서 멈춘 구식**이다. 경로를 잘못 잡으면
**살아 있는 구식 사본이 정본 대신 답한다** — 같은 계열의 실패 사례는
[architectures/spark.md](architectures/spark.md) §발견 2(죽은 `dbt-labs/dbt-spark` 저장소가 "0건"으로 답한 건).

## 보안·규제 (데이터 거버넌스)

| 표준·법령 | 용도 | 참조 문서 |
| --- | --- | --- |
| [ISMS-P 인증기준(2023.11)](https://www.privacy.go.kr/front/bbs/bbsView.do?bbsNo=BBSMSTR_000000000049&bbscttNo=20677) | 정보보호·개인정보보호 관리체계 101 인증기준 | [security.md](security.md) |
| [개인정보 보호법](https://www.law.go.kr/LSW/lsInfoP.do?lsiSeq=213857) | 가명정보 처리 특례(제28조의2·4·5) | [security.md](security.md) |
| [보건의료데이터 활용 가이드라인](https://www.pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS217&mCode=D010030000) | 보건의료 가명정보 처리 절차·심의(DRB) | [security.md](security.md) |
| [HIPAA De-identification (Safe Harbor)](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html) | 데이터셋 비식별 근거(18식별자) | [security.md](security.md) |
| [PhysioNet Credentialed License·DUA](https://physionet.org/content/mimiciv/) | 데이터 접근·재식별 금지 협약 | [security.md](security.md) |

## 데이터셋·도메인

| 출처 | 용도 | 참조 문서 |
| --- | --- | --- |
| [MIMIC-IV](https://physionet.org/content/mimiciv/) | 원천 데이터셋(icu·hosp 모듈) | [dataset_schema/physionet.md](dataset_schema/physionet.md) |
| [eICU-CRD](https://physionet.org/content/eicu-crd/) | 원천 데이터셋 | [dataset_schema/physionet.md](dataset_schema/physionet.md) |
| [mimic-code concepts](https://github.com/MIT-LCP/mimic-code) | 실버 모델(SOFA·Sepsis-3) 원 로직 | [dataset_schema/physionet.md](dataset_schema/physionet.md) |
| [Sepsis-3 (JAMA 2016)](https://jamanetwork.com/journals/jama/fullarticle/2492881) | Sepsis-3 정의(SOFA≥2 + 감염 의심) | [dataset_schema/physionet.md](dataset_schema/physionet.md) |

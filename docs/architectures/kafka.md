# Apache Kafka (아키텍처 · 프로젝트 관점)

## 이 프로젝트에서의 역할

쓰지 않는다 — 대신 Iceberg bronze 스트리밍 읽기가 스트림 소스다.
처리 엔진(Flink)의 대체재가 아니라 스트림 소스 후보였다.

## 개요

Kafka는 **분산 이벤트 스트리밍 플랫폼**이다. producer가 broker의 **topic**에 레코드를 추가하고,
topic은 **partition**으로 나뉘어 복제되며, consumer는 그 partition을 순서대로 읽는다.
브로커가 레코드를 보존 기간 동안 로그로 남기므로 소비자가 나중에 붙어도 과거 지점부터 다시 읽을 수 있다.

이 저장소의 맥락에서 Kafka가 놓이는 자리는 하나다 — **스트림 소스**, 즉 Flink가 무엇을 읽어
실시간 처리를 시작하는가. 그 자리는 현재 **Iceberg bronze 스트리밍 읽기**가 차지하고 있다.

🔴 **그래서 Kafka는 Flink의 대체재가 아니다** — 처리 엔진(Flink)과 로그·전송(Kafka)은
**다른 자리**다. 실제 선택지는 「Flink ↔ Kafka」가 아니라 **소스 축**(Iceberg changelog ↔
Kafka 토픽)과 **처리 축**(Flink ↔ Kafka Streams)의 **독립된 두 결정**이다.
「Flink를 Kafka로 교체」라는 프레이밍으로 오면 이 절부터 읽는다.

## 왜 이걸 골랐나 — 🔎 미도입 유지

**상태 마커 근거**: 이것은 새 판정이 아니라 **기존 결정의 유지**다. 그래서 이 문서는 근거를
새로 만들지 않는다. 이미 세 곳에 나뉘어 있는 결정을 **한 자리에서 가리키고**,
대안 비교와 재검토 트리거만 더한다.

### 근거는 세 곳에 있고 각각이 정본이다 — 여기 복제하지 않는다

| 축 | 정본 | 그 문서가 갖는 것 |
| --- | --- | --- |
| 리스크 **회피** 전략 | [../risk.md](../risk.md) | 대응 4종 중 *회피*의 대표 사례로 Redpanda 미도입이 등재돼 있다 |
| **대체되어 불필요** | [flink.md](flink.md) | 스트림 소스가 Iceberg bronze로 바뀌었다 — **기각이 아니라 대체**다 |
| **예산 경계** | [../conventions/k8s.md](../conventions/k8s.md) §9-3 | 허용이 Redpanda까지 확장되지 않는다는 경계와 재계산 의무 |

⇒ 복제하면 세 곳이 각자 낡는다. 위 표는 **인덱스이지 근거가 아니다.**

### 실제로 갈리는 축 셋

| 축 | Kafka | Iceberg 스트리밍 읽기(현행) |
| --- | --- | --- |
| **① 쓰는 쪽이 알아야 하는 것** | 프로토콜만 알면 된다 | **테이블 파일 레이아웃을 직접 만든다** — 데이터 파일을 in-place로 쓰고 메타데이터 파일을 낙관적으로 만든 뒤 **원자적 교체**로 커밋한다 (A) |
| **② 소비 진행 위치의 소재지** | **브로커가 관리한다** (A · 아래 단서) | **1차 문서 두 건이 침묵한다** — 관리 주체에 대한 서술 자체가 없다 |
| **③ 발견 지연** | 정성적 서술만 확인됐다 | 새 스냅샷을 **폴링해** split을 발견한다. `monitor-interval` 기본값 `60s` (A · main 기준) |

**함께 읽어야 하는 단서** — 빼면 확인이 과장된다.

- 🔴 **①의 확인과 「자격증명이 필요하다」를 섞지 마라.** Iceberg 스펙 전문 검색에서
  `credential`·`authentication`·`authorization`·`secret` 어휘가 **0건**이다 —
  인증·인가는 **스펙 범위 밖**이다. *"쓰는 쪽이 테이블 구조를 직접 다룬다"* 는 확인된 것이고
  *"그러려면 자격증명이 필요하다"* 는 이 출처가 답하지 않은 것이다.
  섞으면 전자의 확인이 후자의 확인처럼 읽혀 **검산을 통과하며 남는다.**
- 🔴 **③의 `60s`는 `main` 브랜치 값이다.** 이 프로젝트가 쓰는 Iceberg는 **1.11.0**이고
  그 시점에도 같은 기본값인지는 **미확인**이다.
- **②의 근거 문서는 구식일 수 있다.** 오프셋 저장 토픽명을 현행과 다르게 적고
  *"현재 구현 vs 이상적 최종 상태"* 를 논하는 전환기 설계 제안서로 읽힌다.
  ⇒ **「브로커가 관리한다」는 구조적 결론만** 취하고 토픽명·구현 세부는 취하지 않는다.
- **Kafka 지연의 구체 수치·측정 조건은 확인하지 못했다.** A·B 모두 정성적 서술뿐이라
  **수치를 적지 않는다**(측정 조건 없는 수치는 빼는 것이 규약이다).
- **카탈로그가 원자적 교체를 집행한다는 명시 귀속 문장은 찾지 못했다.**
  메커니즘(원자적 교체가 직렬화 격리의 기반)은 확인됐고 **주체 귀속은 부분 확인**이다.

### 쓰지 않는 대비 — 설계 단계에서 틀렸던 것을 남긴다

*"Kafka는 push, Iceberg는 폴링"* 이라는 대비로 설명하려던 초안이 있었으나 **원문이 이를 교정했다** —
Kafka도 **producer→broker는 push, broker→consumer는 pull인 혼합**이다(B등급).
⇒ 이 대비는 쓰지 않는다. 갈리는 것은 위 세 축이지 «푸시냐 폴링이냐»가 아니다.

### 1차 확인 실패 — 사유를 셋으로 가른다

**「근거 없음」이 아니라 「1차 확인 실패」다.** 사유가 다르면 다음 사람이 파야 할 곳도 다르다.

| 사유 | 무엇이 걸렸나 | 다음에 어디를 파나 |
| --- | --- | --- |
| ⓐ **도구 한계** — 렌더 문서 사이트의 nav-only 절단 | `kafka.apache.org` A등급 원문을 **3회 시도해 열지 못했다**. 그래서 Kafka 쪽 서술 일부가 B(Confluent)에 걸려 있다 | 렌더 사이트 대신 원문 저장소 경로 |
| ⓑ **범위 밖** — 스펙이 그 축을 다루지 않음 | 인증·인가(어휘 0건) · 소비 진행 위치의 관리 주체 | Iceberg 스펙이 아니라 엔진·카탈로그 구현 문서 |
| ⓒ **버전 불일치** — main vs 1.11.0 | `monitor-interval` 기본값 `60s` | 1.11.0 태그의 같은 파일 |

⚠️ **Confluent는 B등급이다** — Apache Kafka의 저작 주체는 ASF이고 Confluent는 창시자 조직이지
1차 저작 주체가 아니다. ⓐ 때문에 A를 못 연 자리를 B가 메우고 있으니 **등급을 함께 읽는다.**

## 운영 메모

- **재검토 트리거는 시점이 아니라 조건이다.** 셋 중 **하나라도 실제 요구로 등장하면** 연다.
  - **ⓐ 외부 주체가 이벤트를 밀어 넣어야 할 때** — Iceberg에 쓰는 주체는 파일을 in-place로
    만드는 구조라, 외부 프로듀서에게 그 능력과 스토리지 접근을 함께 줘야 한다.
  - **ⓑ 스냅샷 폴링 주기보다 짧은 발견 지연이 필요할 때** — 간격 자체는 낮출 수 있으나
    **커밋 주기라는 별도 하한**이 있다(그 하한의 벤더 서술은 **미확인**).
  - **ⓒ 다중 독립 소비자의 진행 위치를 테이블 계층에서 관리해야 할 때** —
    Iceberg 1차 문서 두 건이 이 축에 침묵한다.
- 🔴 **재검토를 연다고 도입이 아니다.** 어느 경우든
  [../conventions/k8s.md](../conventions/k8s.md) §9-3의 **예산 배분표와 경계 재계산이 선행**이고,
  그 전에는 허용 범위가 넓어지지 않는다.
- ⚠️ **이 트리거를 「규칙이 요구해서 둔 것」으로 읽지 마라.** [../risk.md](../risk.md)가 재검토
  트리거를 요구하는 것은 **수용**에 대해서이고, Redpanda 미도입은 **회피**다.
  여기 트리거를 두는 이유는 규칙 준수가 아니라 **「언제 다시 보나」가 결정 문서의 값**이기 때문이다.
- **저장소를 검색할 때는 두 이름을 함께 본다** — 이 자리의 기존 결정은 대부분
  **Redpanda**라는 이름으로 적혀 있다([flink.md](flink.md) · [../risk.md](../risk.md)).

### 재검토 이력

**1회 — 판정 유지(미도입).** 계기는 **①Flink 운영 부담 ②Kafka 학습 욕구** 두 축이었다.

- 🔴 **둘 다 트리거 ⓐⓑⓒ에 걸리지 않는다. 걸리지 않는다는 것이 결론이다** —
  트리거는 전부 *기능 요구* 축이고 이 둘은 다른 축이다. 그래도 **트리거 목록에 더하지 않았다.**
  - **운영 부담**은 Kafka로 **해소되지 않고 늘어난다**(브로커 + Iceberg 싱크 Connect가 순증).
    게다가 부담의 소재지가 Flink인지 **미착수 구간**인지 아직 갈리지 않는다 —
    Flink는 🚧라 배치 자산조차 「선언」 등급이고 스트림 잡 수명주기는 미착수다
    ([flink.md](flink.md) · [../redesign.md](../redesign.md)).
    ⇒ **미착수인 것을 교체 대상으로 평가할 수 없다.** 먼저 🚧를 닫는다.
  - **학습 욕구**는 도입 판정 축이 아니다. 학습은 **별도 PoC 창**의 문제이고,
    그 경우에도 예산 재계산이 선행이라는 위 규율은 그대로다.
- **트리거 ⓑ의 분모를 함께 적는다** — 발견 지연의 하한을 정하는 것은 스트림 엔진이 아니라
  **원천의 주기**다. 원천 6종이 전부 배치이고(PhysioNet 파일·USGS 폴링·환율 API),
  가장 짧은 것이 USGS IV의 **15분 cron 폴링**이다. **엔진을 바꿔도 이 값은 안 내려간다.**
  ⇒ ⓑ가 실제 요구로 등장하면 먼저 볼 것은 브로커가 아니라 **원천 주기**다.
- ⚠️ **미확인으로 남긴다** — Kafka 도입 시 실제 리소스 소요.
  [../resource-sizing.md](../resource-sizing.md)가 "표에 없다"고 명시하므로 **추정치를 적지 않는다.**

**학습 PoC 창 — 판정은 미도입 유지.** 위 「학습은 별도 PoC 창」을 실제로 연 경로가
[`k8s/kafka/`](../../k8s/kafka/README.md)다(Strimzi 단일 노드 KRaft + Iceberg Sink).
ArgoCD 앱 목록(`gitops/apps/`)에 등록하지 않고 창 안에서 띄웠다 회수하므로
**상주가 늘지 않고 이 문서의 판정도 바뀌지 않는다.**
아래 표의 Kafka 열은 그 PoC를 돌린 뒤에도 **이 저장소의 배선**이 아니라 가정으로 읽는다.

### 이 저장소에서 갈리는 것 — Flink 현행 vs Kafka 가정

⚠️ 위 「실제로 갈리는 축 셋」이 **일반론(외부 출처 등급 A/B)** 이라면, 이 표는 **이 저장소의
선언값과 실제 배선**을 나란히 둔 것이다. 출처는 저장소 자신이고, **Kafka 열은 전부 가정**이다 —
배선된 적이 없으므로 확인된 사실로 읽지 않는다.

| 축 | Flink (현행) | Kafka로 했을 때 (**가정** — 배선 없음) |
| --- | --- | --- |
| 새로 띄울 상주 | Operator + 세션 JM **2개**(이미 있음) | 브로커 + Connect(Iceberg 싱크) + Streams 앱 — **최소 3개 신규**로 추정 |
| 원천이 들어오는 길 | (철거된) Dagster 배치가 적재한 Iceberg bronze `water_iv_raw`(append, 동결 — 새 행 없음) | 같은 배치분을 **토픽에 다시 넣는 producer가 새로 필요**하다 — 원천이 밀어주지 않는다 |
| 소스 읽기 | Iceberg 스트리밍 읽기(`IncrementalAppendScan`) | 토픽 consume |
| 처리 | Flink SQL | Kafka Streams(JVM 앱) 또는 ksqlDB(상주 1개 추가) |
| Iceberg 쓰기 | Flink Iceberg 싱크가 카탈로그에 직접 | Kafka Connect Iceberg Sink 경유 — **홉 1개 증가** |
| 상태·정확성 | RocksDB + 체크포인트 `10s`·`EXACTLY_ONCE` → `s3://warehouse/flink-checkpoints` | RocksDB + **changelog 토픽** — 상태가 브로커에도 쌓인다 |
| 자원 | JM `1000m`/`2048Mi` · TM `1000m`/`2048Mi`(잡 제출 시) · Operator 컨트롤러 `200m`/`512Mi`(웹훅 끔) — **선언값**(`gitops/charts/flink-operator/values.yaml`, 실측 아님) | ⚠️ **미측정** — 정본 예산표에 항목 자체가 없다 |
| 오케스트레이터 연동 | 없음 — `flink_iceberg_batch` 자산(CR 기동 → SQL → `finally` teardown)은 #337로 철거, 수동 제출 | 없다. 새로 설계해야 하고 `PipesK8sClient`를 못 쓰는 제약은 동일하게 재발한다 |
| 진척 | 🚧 **선언 등급** — 저장소 선언은 있고 클러스터 관측 범위는 [flink.md](flink.md) §위치가 가리키는 정본이 갖는다. 실시간 피처·스트림 수명주기 **미착수** | **0** |
| 버전 족쇄 | Iceberg가 정한다 — Flink `2.1.3` + Iceberg `1.11.0` | Connect ↔ Iceberg 지원 짝을 새로 찾아야 한다 |
| 회수 | `flink cancel` → `kubectl delete` **순서가 규칙**(뒤집으면 `CLEANUPFAILED`로 CR이 `DELETING` 고착). JM 로그·체크포인트는 **회수 전에** 건진다(`DELETE_ON_CANCELLATION`이면 `cancel`이 지운다) | 토픽 데이터가 **PVC에 남을 것**으로 본다 |

**갈리는 것은 셋이다.**

- **① Kafka가 이기는 곳 — append-only 소스 제약이 사라진다.** 현행의 급소는 스트림 소스가
  append 전용이어야 한다는 것이다. 그래서 `merge into`를 쓰는 dbt 실버는 소스로 못 쓰고,
  `UPDATE`·`replace`가 한 번만 들어가도 **에러가 아니라 조용한 누락**으로 자격을 잃는다
  (#337로 삭제된 `common/helper.py`·`defs/usgs_water/assets.py`의 경고와 삭제된 `scripts/iceberg_changelog_probe.py`가
  이 제약이 물리는 비용이다). **토픽은 로그라서 이 제약이 통째로 없어진다** —
  Kafka로 갈 때 얻는 가장 확실한 것이다.
- **② Flink가 이기는 곳 — 홉 수와 상주 수.** Flink는 Iceberg를 직접 읽고 직접 쓴다. Kafka는
  `Iceberg → producer → 토픽 → Streams → Connect → Iceberg`로 홉이 늘고 홉마다 상주가 붙으며,
  그 전부가 **CPU 축**을 먹는다 — [../conventions/k8s.md](../conventions/k8s.md) §9-3 경계 ②
  (`spark.executor.instances` ≤ 1)가 걸린 그 축을 상주 Trino coordinator가 이미 상시 소비한다.
- **③ 어느 쪽도 못 바꾸는 것 — 지연.** USGS는 15분 폴링이고 PhysioNet은 정적 파일이다.
  **엔진이 무엇이든 데이터는 15분마다 온다.** 실시간성은 여기서 갈리지 않는다.

⇒ Kafka로 가면 **소스 유연성**을 얻고 **상주 3개·홉 3개**를 낸다. 지금 예산에선 그 교환이
맞지 않고, **예산이 늘면 맞는다** — 즉 「Kafka가 틀렸다」가 아니라 **「지금 이 노드에선 못 한다」** 이다.

## 참고

- Iceberg 테이블 스펙(**A** · `main` 기준 — writer가 파일을 만드는 구조 · 원자적 교체):
  https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md
- Iceberg Flink 설정(**A** · `main` 기준 — `monitor-interval` 기본값):
  https://raw.githubusercontent.com/apache/iceberg/main/docs/docs/flink-configuration.md
- Iceberg Flink 스트리밍 읽기(소비 진행 위치 관리 주체에 **침묵**):
  https://iceberg.apache.org/docs/latest/flink-queries/
- Apache Kafka 위키 — "Inbuilt Consumer Offset Management"(**A** · 구식 가능성 단서 있음):
  https://cwiki.apache.org/
- Apache Kafka 공식 문서(**A** · nav-only 절단으로 **3회 열지 못함**): https://kafka.apache.org/
- Confluent(**B** — push/pull 혼합 서술의 출처): https://www.confluent.io/
- Redpanda(🔎 **미도입 유지** — 스트림 소스가 Iceberg로 바뀌어 불필요): https://docs.redpanda.com/
- 스트림 소스 결정: [flink.md](flink.md) · 예산 경계: [../conventions/k8s.md](../conventions/k8s.md) ·
  리스크 전략: [../risk.md](../risk.md)

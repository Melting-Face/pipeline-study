# Frankfurter 환율 원천 (frankfurter_fx)

원천 데이터셋 색인은 [`../dataset_schema.md`](../dataset_schema.md)이고, 이 문서는 Airflow DAG `fx_rates_daily`가
적재하는 **bronze 한 테이블**을 갖는다.

> **동결 데이터셋이다** — 신규 작업이 없고 정의는 기본 정지로 선언돼 있다. 코드와 (있다면) 적재분은 보존한다.
> 결정과 범위는 [`../dataset_schema.md`](../dataset_schema.md) 「데이터셋 축 결정」.

## 원천

Iceberg 네임스페이스 `frankfurter_fx`. 원천이 S3 파일이 아니라 **공개 HTTP API**이고,
**이 저장소의 첫 일자 파티션 테이블**이다. **적재 주체는 Airflow DAG `fx_rates_daily`**
(`images/airflow/dags/`, 로직 `lakehouse/fx.py`)이고 처음엔 Dagster 자산이었다. 이 테이블 위에 bronze 전용
dbt 모델은 없고, 소비자 `us_equity_krw`가 `source.yml`로 받는다 — 원화 종가 규칙은
[`us-equity-krw.md`](us-equity-krw.md).

원천은 **Frankfurter**(환율을 무인증·무쿼터로 제공하는 공개 API)다. 처음 대상이던 상용 API는 **무료 플랜이
과거 일자 조회를 막아** 원천을 바꿨다 — 일자 파티션은 과거 조회가 전제라 그 제약이 설계를 무효화했다.

🔴 **이름을 상류 기관이 아니라 호출하는 서비스로 붙였다.** 초안은 `ecb_fx`였는데, 공식 문서가
*"By default, rates are blended across all providers"* 와 *"84 central banks"* 를 말해 **응답이 ECB
참조환율 그 자체라고 단정할 근거가 없다**(그 서술이 어느 API 판본을 가리키는지도 문서가 가르지 않는다 —
**미확인**). 실측 응답이 `base: EUR`·29통화라 모양은 맞지만 **모양이 맞는 것과 확인된 것은 다른 축**이고,
틀린 라벨은 검산을 통과한 채 남는다. 네임스페이스는 나중에 바꾸기 비싸므로 확인된 사실로 짓는다.

⚠️ **출처 표기 의무** — 상류에 ECB가 있고 그 이용조건은 자유 이용을 허용하되
*"When such information is distributed or reproduced, it must appear accurately and the ECB must be
cited as the source."* 로 **must**를 쓴다(요청이 아니다). 값을 외부로 내보내는 산출물에는 출처를 적는다.
거버넌스 판정은 [security.md](../security.md) §0.

## frankfurter_fx.fx_rates_daily

응답의 `rates` 객체를 **long 형태로 편** bronze 테이블(통화당 1행). wide로 두면 통화가 늘고 줄 때마다
스키마가 바뀌어 재적재가 필요해진다.

| 컬럼 | 타입 | 의미 |
|------|------|------|
| `rate_date` | string | **우리가 요청한 날짜** = 파티션 키(Airflow `data_interval_start`). 파티션 교체의 필터 대상 |
| `source_date` | string | **원천이 응답에 에코한 날짜.** `rate_date`와 다를 수 있다(아래) |
| `base_currency` | string | 기준 통화. 원천 기본값은 `EUR`이며 응답에서 읽는다 |
| `quote_currency` | string | 상대 통화(ISO 4217) |
| `rate` | double | `base_currency` 1단위당 `quote_currency` 환율 |
| `ingested_at` | timestamp(UTC) | 수집 처리시간 |

**왜 날짜가 두 개인가.** 상류 중앙은행은 영업일에만 고시하고, 원천은 **주말 요청에 직전 영업일 값을 조용히
돌려준다**(대조 실험으로 실측 — 토요일 요청에 HTTP 200, 통화 수는 평일과 동일, `date` 필드만 시프트).
상태코드로도 행 수로도 값의 범위로도 잡히지 않고 **응답의 날짜 필드 하나만 다르다.** 원천 문서는
이 동작을 서술하지 않는다.
그래서 요청값과 응답값을 나란히 두고 일치 여부를 Asset event의 `extra`(`date_matches_request`)에
남긴다 — 판정하지 않고 **관측**만 한다([conventions/data-quality.md](../conventions/data-quality.md)).
⇒ 이 테이블을 소비하는 쪽은 **`rate_date`로 조인하면 주말에 금요일 값이 딸려온다**는 것을 전제해야
한다. 영업일만 쓰려면 `rate_date = source_date` 조건을 명시적으로 건다.

**적재 모드**는 `replace_partition_in_iceberg`(파티션 범위만 교체)다. `append`는 재실행마다 행이
늘고, `replace`는 `drop_table`이라 스냅샷 계보를 끊는다. 파티션 키가 UTC인 근거(API 날짜 파라미터로
나간다)는 [timezone.md](../conventions/timezone.md), 스키마 고정은 `images/airflow/tests/lib/test_parity.py`다.

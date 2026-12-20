# Polygon 시장 데이터 원천 (polygon_market)

원천 데이터셋 색인은 [`../dataset_schema.md`](../dataset_schema.md)이고, 이 문서는 시세(Airflow DAG `equity_ohlcv_daily`)와
뉴스(Dagster `defs/polygon_market/`)가 적재하는 **bronze 두 테이블**을 갖는다.

> **동결 데이터셋이다** — 신규 작업이 없고 정의는 기본 정지로 선언돼 있다.
> 뉴스 쪽 Dagster 정의는 철거 대상(#337)이고, 시세 Airflow DAG는 그 범위 밖이다. (있다면) 적재분은 남긴다.
> 결정과 범위는 [`../dataset_schema.md`](../dataset_schema.md) 「데이터셋 축 결정」.

## 원천

Iceberg 네임스페이스 `polygon_market`. 공개 HTTP API이고 두 축(시세·뉴스) 모두 **일자 파티션 교체**다.
**적재 주체가 축마다 다르다** — 시세는 Airflow DAG `equity_ohlcv_daily`(로직 `lakehouse/polygon.py`),
뉴스는 Dagster `defs/polygon_market/`. 같은 API 키의 분당 한도를 두 오케스트레이터가 나눠 쓴다.
인증은 `Authorization: Bearer` 헤더라 크리덴셜이 URL에 실리지 않는다 — 쿼리 파라미터로만 받는 원천
(FRED)과 갈리는 지점이고, 그래서 이쪽에는 예외 마스킹 래퍼가 없다(**없어도 되는 것이지 빠뜨린 것이 아니다**).

🔴 **조회 가능한 과거 범위가 롤링 윈도우다.** `frankfurter_fx`(수십 년 전까지 열려 있음)와 축이 다르다 —
시간이 지나면 가장 이른 파티션이 권한 밖으로 밀려 거부되고, **이미 적재된 것은 남지만 재적재는 영구히
불가능해진다.** 그래서 ⓐ 초기 구간 백필을 미루지 않고 ⓑ 나중에 쓸지 모르는 컬럼도 지금 받는다
(`vwap`·`trade_count`·`insights`). 버리는 비용과 담는 비용이 **비대칭**이다.
경계는 문서의 서술을 믿지 않고 `scripts/stock_source_access_probe.py`가 이분 탐색으로 잰다 —
"확인된 가장 오래된 날짜"와 "경계"는 다른 값이고, 전자를 후자로 읽으면 학습 데이터를 조용히 버린다.

## polygon_market.equity_ohlcv_daily

**적재: Airflow DAG `equity_ohlcv_daily`.** 하루치 **전 미국 티커**를 한 번의 호출로 받는다.
파티션과 요청이 1:1이고, 그날 거래된 종목 전체가 응답 그 자체라
**별도 유니버스 테이블 없이 생존 편향이 구조적으로 해소**된다(상장폐지 종목도 그날까지 행이 남는다).

| 컬럼 | 타입 | 의미 |
|------|------|------|
| `trade_date` | string | **우리가 요청한 날짜** = 파티션 키. 교체 필터 대상 |
| `source_date` | string | 응답 bar의 시각에서 유도한 날짜. `trade_date`와 다를 수 있다 |
| `bar_timestamp` | timestamp(UTC) | 응답 bar의 시각 **원본**(아래) |
| `ticker` | string | 종목 티커 |
| `open`·`high`·`low`·`close` | double | 시가·고가·저가·종가 |
| `volume` | double | 거래량. 원천이 정수로 줄 때도 있어 넓게 받는다 |
| `vwap` | double | 거래량가중평균가. 없을 수 있다(null) |
| `trade_count` | bigint | 체결 건수. 없을 수 있다(null) |
| `ingested_at` | timestamp(UTC) | 수집 처리시간 |

**`bar_timestamp`를 날짜로 줄이지 않는 이유.** 이 컬럼 하나가 **방언 dispatch 매크로 한 벌을 없앤다.**
실버의 거래일 달력은 "세션 마감 = 16:00 America/New_York"을 UTC로 바꿔야 하는데, 그 변환 문법이
엔진마다 갈려 매크로 + sqlfluff 스텁이 필요하다. 그런데 **원천이 이미 그 값을 준다**(서머타임이 반영된
UTC 시각으로 온다).

⚠️ **그러나 실제 마감은 아니다.** 조기 폐장일에도 같은 16:00 기준 값이 온다(정상 거래일을 대조군으로
두고 실측해 반증했다). 관측 두 건만 보면 "이 값이 세션 마감"으로 읽히는데, 세 번째 관측이 그것을 깬다 —
**값이 맞는 것과 근거가 맞는 것은 다른 축**이다. 그래서 컬럼 이름에 `session_close`를 쓰지 않고,
해석은 가정을 함께 적어 실버가 붙인다.

**`source_date`가 따로 있는 이유**는 `frankfurter_fx`와 같다 — 휴장일 요청에 직전 거래일 값이 조용히
올 수 있는 축을 관측용으로 남긴다. 판정하지 않고 Asset event에 값만 적는다.

## polygon_market.news_articles

기사 **메타데이터만** 담는다. 본문·요약은 적재하지 않는다 — 저작물 저장 축을 피한다
(거버넌스 판정은 [security.md](../security.md) §0).

| 컬럼 | 타입 | 의미 |
|------|------|------|
| `published_date` | string | 요청한 UTC 하루 = 파티션 키 |
| `article_id` | string | 원천이 주는 안정 ID. 중복 제거의 단일 축 |
| `published_at` | timestamp(UTC) | **이벤트타임.** 누수 방지 설계 전체가 이 컬럼 위에 선다 |
| `title`·`article_url`·`publisher` | string | 제목·링크·발행처 |
| `tickers` | array\<string\> | 관련 종목. 전개는 실버에서 한다 |
| `insights` | array\<struct\> | **원천이 준** 티커별 감성(`ticker`·`sentiment`) |
| `ingested_at` | timestamp(UTC) | 수집 처리시간 |

**append가 아니라 파티션 교체인 이유.** 원천이 발행시각으로 **날짜 구간 질의**를 지원한다. RSS 계열은
롤링 윈도우라 폴링 주기가 피드 깊이를 넘으면 기사가 조용히 유실되고, append 자산에는 그 유실을 드러낼
수단이 없다. 날짜로 질의되면 그 축이 아예 사라지고 재실행이 멱등해진다.

**`insights`를 담는 이유.** 원천이 티커별 감성을 함께 준다. 우리가 계산하지 않으므로 모델 학습 시점이라는
또 하나의 누수 축이 생기지 않는다. 설명 문장(`sentiment_reasoning`)은 산문이라 **담지 않는다** — 기사
본문 미적재와 같은 축이고 스키마에 아예 두지 않아 구조로 강제한다.

⚠️ **이벤트타임이 없는 원천은 이 설계에 쓸 수 없다.** 후보였던 한 공개 피드는 접근·형식이 모두 통과했으나
모든 항목이 **같은 발행시각**(피드 생성 시각)을 갖는 것이 프로브에서 드러나 탈락했다. 수집 시각으로
대신하면 편향이 **에러 없이** 들어간다. 접근 가능성과 사용 가능성은 다른 축이다.

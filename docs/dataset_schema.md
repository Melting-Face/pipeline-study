# 데이터셋 허브 — 축 결정 · 상태 · 원천 스키마 색인

이 문서는 저장소가 **어떤 데이터셋으로 무엇을 묻는가**의 정본이다. 데이터셋별 원천 스키마·적재 모드·함정은
`dataset_schema/` 하위 문서가 갖고, 여기는 **결정 · 상태 표 · 색인**만 둔다.

> 저장은 UTC, 표시·스케줄은 KST. 저장/조인 흐름은 [architectures/overview.md](architectures/overview.md),
> source/ref·메달리온 태깅 규칙은 [conventions/dbt.md](conventions/dbt.md), 데이터셋별 개인정보·재배포
> 판정은 [security/datasets.md](security/datasets.md)가 정본이다.

## 데이터셋 축 결정

데이터셋 축을 **보안·데이터베이스**로 좁혔다. 분석 질문은 셋이다.

1. **DB 엔진 보안 포스처** — DB 엔진별 CVE가 공개에서 패치까지 얼마나 걸리고, 그중 KEV(악용 확인) 비율은 얼마인가
2. **트렌드 ↔ 취약점** — 개발자 커뮤니티·GitHub에서 주목받는 것과 취약점 공개가 어떻게 맞물리는가
3. **위협 매핑** — CVE → CWE(약점) → CAPEC(공격 패턴)·ATT&CK(기법)로 이어지는 연결

데이터셋은 세 범주로 나눈다.

| 범주 | 뜻 | 해당 |
| --- | --- | --- |
| **유지** | 위 질문에 쓰이고 신규 작업이 이어진다 | `nvd`(CVE·Change History·KEV) · `geeknews` · `alerts` · `github_trending` |
| **동결** | 신규 작업이 없다. Dagster 쪽 정의는 **코드 철거**(#337)했고 데이터(테이블·raw)와 dbt 모델은 남겼다. Airflow 쪽 DAG(환율·시세·원화 종가)는 기본 정지로 선언된 채 남는다 | `mimiciv` · `eicu` · `usgs_water` · `polygon_market` · `fred_calendar` · `frankfurter_fx` · `us_equity_krw` · `stock_forecast` |
| **판정만** | 개인정보·재배포 판정은 끝났고 적재 코드는 없다 | `mitre_cwe` · `mitre_capec` · `mitre_attack` · `db_engine_releases` · `ghsa` · `db_engines_ranking`(수집 보류) |

- **동결은 데이터 삭제가 아니다.** 적재분이 있으면 그대로 남긴다(레이크에 실재하는지는 이 문서가 보증하지 않는다).
  DUA·재식별 통제([security.md](security.md))는 데이터 보유 여부와 무관하게 유지한다.
- **호스트 Dagster는 철거했다**(#337). 지운 것은 Dagster 정의(`dagster_project/`)와 그 실행 구성(compose·CI 잡)이고,
  마지막 판본은 커밋 `ea3aee9`다. dbt 프로젝트(`dagster/dockerfile.d/src/dbt_pipelines/`)는 Airflow 이미지가
  빌드에 쓰므로 경로째 남겼다.
  - **가역만 했다**: 코드·설정 제거(git으로 되돌린다).
  - **비가역은 하지 않았다**([risk.md](risk.md) §4): 테이블 `DROP`·S3 `raw/` 삭제는 없었다. Dagster 메타 DB 데이터
    (호스트 `./postgres/data`, gitignore 대상)도 그대로이고 정리는 소유자 결정이다.
  - 주인이 없어진 것의 처리: Dagster 소유 dbt 모델은 **남기고 수동 `dbt` 실행**으로 둔다. Iceberg 유지보수는
    **수동 절차**([operations.md](operations.md) §2-2)로 바꿨다. Spark·Flink 트리거 자산은 함께 지웠다.
- 「기본 정지로 선언」은 코드의 기본값(Airflow 생성 시 일시정지)을 말한다.
  실행 중인 배포의 일시정지 상태는 이 문서가 보증하지 않는다.
- 수동 Iceberg 유지보수의 대상 테이블은 셋 다 동결 데이터셋(`mimiciv`·`eicu`)이다.
- **새 데이터셋은 Airflow 전용**이고 적재 전에 [security/datasets.md](security/datasets.md)에 판정 행을 먼저 둔다
  ([conventions/airflow.md](conventions/airflow.md) §2).

## 상태 표

「도달 계층」은 코드에 정의된 가장 먼 단계다(실행 이력이 아니다). gold는 `tags=['gold']` 모델이고 저장소 전체에 4개다.
「Dagster 철거」 행의 도달 계층은 철거 직전(`ea3aee9`) 기준이다 — 적재 코드는 없고, 적재분과 dbt 모델은 남았다.

| 데이터셋 | 용도 | 오케스트레이터 | 도달 계층 | 범주 | 정본 |
| --- | --- | --- | --- | --- | --- |
| `nvd` CVE·Change History | 질문 1·3의 바탕 — CVE 레코드·변경 이력·CWE·CPE | Airflow `nvd_cves`·`nvd_cve_history` → `nvd_dbt`(silver)·`alerts_dbt`(gold) | raw → bronze → silver 5 → gold `nvd__cve_digest` | 유지 | [nvd](dataset_schema/nvd.md) |
| `nvd` KEV | 질문 1 — 악용 확인 여부 | Airflow `nvd_kev` → `alerts_dbt` | raw → bronze → silver `nvd_kev_entries` | 유지 | [nvd](dataset_schema/nvd.md) |
| `geeknews` | 질문 2 — 커뮤니티 글이 언급한 CVE | Airflow `geeknews_items` → `geeknews_dbt`·`alerts_dbt` | raw → bronze → silver → gold `geeknews__cve_links` | 유지 | [geeknews](dataset_schema/geeknews.md) |
| `alerts` | gold를 읽어 Discord로 보내고 발신을 기록한다 | Airflow `alerts_digest`·`alerts_kev` | gold → 발신 → 기록 테이블 | 유지 | [alerts](dataset_schema/alerts.md) |
| `github_trending` | 질문 2 — 주목받는 저장소 | Airflow `github_trending` | raw JSON(bronze는 설계만) | 유지 | [github-trending](dataset_schema/github-trending.md) |
| `mimiciv` · `eicu` | 학습 이력 — SOFA → Sepsis-3 실버 22개 | Dagster 철거(#337) · dbt 모델은 수동 실행 | raw → bronze → silver(MIMIC-IV만) | 동결 | [physionet](dataset_schema/physionet.md) |
| `usgs_water` | 학습 이력 — Flink 스트리밍 실습 소스 | Dagster 철거(#337) | bronze(append) → Flink 파생 | 동결 | [usgs-water](dataset_schema/usgs-water.md) |
| `polygon_market` | 학습 이력 — 시세·뉴스 | Airflow(시세) · 뉴스는 Dagster 철거(#337) | bronze | 동결 | [polygon-market](dataset_schema/polygon-market.md) |
| `fred_calendar` | 학습 이력 — 거시 지표 vintage | Dagster 철거(#337) | bronze | 동결 | [fred](dataset_schema/fred.md) |
| `frankfurter_fx` | 학습 이력 — 환율 | Airflow `fx_rates_daily` | bronze | 동결 | [frankfurter-fx](dataset_schema/frankfurter-fx.md) |
| `us_equity_krw` | 학습 이력 — 원화 종가 | Airflow `us_equity_krw_dbt` | silver → gold `us_equity_krw__close_daily` | 동결 | [us-equity-krw](dataset_schema/us-equity-krw.md) |
| `stock_forecast` | 학습 이력 — 누수 방지 실버·방향 학습셋 | Dagster 철거(#337) · dbt 모델은 수동 실행 | silver → gold `stock_forecast__direction_training_h1` | 동결 | [stock-forecast](dataset_schema/stock-forecast.md) |

「판정만」 데이터셋은 이 표에 두지 않는다 — 판정과 근거는 [security/datasets.md](security/datasets.md)가 갖고,
적재 작업은 Issue로 추적한다.

## 하위 문서 색인

- [`nvd.md`](dataset_schema/nvd.md) — raw 스냅샷(커밋 표지·force 재수집)과 bronze 3테이블(CVE·변경 이력·KEV), silver
- [`geeknews.md`](dataset_schema/geeknews.md) — 피드 raw 레이아웃, bronze 한 테이블, silver·gold 한 모델씩
- [`alerts.md`](dataset_schema/alerts.md) — Discord 발신 기록 테이블과 두 발신 DAG의 입력
- [`github-trending.md`](dataset_schema/github-trending.md) — raw JSON 레이아웃·필드, 「트렌드」 근사의 한계와 차분 소비
  - ↳ [`github-trending-bronze.md`](dataset_schema/github-trending-bronze.md) — bronze 적재 설계(구현 전)
- [`physionet.md`](dataset_schema/physionet.md) — PhysioNet 획득·버전 계약(`PHYSIONET_VERSION`),
  MIMIC-IV·eICU 원천 테이블, SOFA → Sepsis-3 실버 22개
- [`usgs-water.md`](dataset_schema/usgs-water.md) — append 전용 bronze 2테이블·의도된 중복과 dedup 키, Flink 파생
- [`polygon-market.md`](dataset_schema/polygon-market.md) — 시세·뉴스 bronze, 롤링 조회 윈도우, 이벤트타임
- [`fred.md`](dataset_schema/fred.md) — 시리즈 정적 파티션, vintage 구간, 쿼리 파라미터 크리덴셜 마스킹
- [`frankfurter-fx.md`](dataset_schema/frankfurter-fx.md) — 요청일·응답일 두 날짜, 출처 표기 의무
- [`us-equity-krw.md`](dataset_schema/us-equity-krw.md) — 교차 USD/KRW·as-of 환율·시각 차이 오차와 그 게이트
- [`stock-forecast.md`](dataset_schema/stock-forecast.md) — 누수 방지 3축(세션 배정·as-of·라벨 격리)과 그 게이트·선언된 공백

## 데이터셋을 추가할 때

1. [security/datasets.md](security/datasets.md)에 판정 행을 둔다(적재 전).
2. `dataset_schema/<dataset>.md`를 만든다 — 머리 문단은 「원천 데이터셋 색인은 …이고, 이 문서는 …를 갖는다」 형식.
3. 이 문서의 **상태 표와 색인**에 한 줄씩 더한다. 범주가 바뀌면(판정만 → 유지, 유지 → 동결)
   「데이터셋 축 결정」의 범주 표도 함께 고친다.

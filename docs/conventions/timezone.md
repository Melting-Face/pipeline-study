# 타임존 정책 (timezone)

> **목적**: 저장·표시·스케줄 각 레이어의 타임존을 명시해 집계 오류·스케줄 오발화를 예방한다.
> **언제 읽나**: `datetime` 다루는 코드, Airflow DAG 스케줄 추가, 컨테이너·파드 env 추가 시.
> **원칙**: **저장은 UTC, 표시·스케줄은 KST**. (명시적 — [philosophy.md](../philosophy.md))

`data-pipeline` 레포에서 이식. 타임존은 코드·스케줄·컨테이너·표시 레이어에 걸쳐 있으므로
한 문서에서 관리한다.

## 레이어별 타임존

| 레이어 | 타임존 | 이유 |
| --- | --- | --- |
| **데이터 저장** (Iceberg 테이블, Postgres 컬럼) | **UTC** | 타임존 변환 없는 안전한 비교·집계. 소스가 여럿이어도 단일 기준 |
| **Airflow 스케줄** | **KST** | cron을 로컬 업무 시간으로 해석(timetable `timezone=` 또는 tz-aware `start_date`) |
| **표시 레이어** (UI·대시보드·리포트·Discord 발신) | **KST** | 최종 사용자 관점 |

> 핵심: **데이터는 UTC로 저장하고, 사람이 보는 지점(스케줄·표시)에서만 KST로 변환**한다.
> 저장 시점에 KST를 섞으면 서머타임 없는 한국이라도 소스 혼합·재처리에서 오차가 누적된다.

## 규칙

### 1. `datetime`은 timezone-aware(UTC)로 생성

```python
from datetime import datetime, timezone

# Good — tz-aware UTC
now = datetime.now(tz=timezone.utc)

# Bad — tz-naive (로컬 타임존 암시, 비교·저장 시 모호)
now = datetime.now()
```

- ruff `DTZ`(flake8-datetimez) 룰로 tz-naive `datetime`을 차단한다([python.md](python.md)).
- KST 표시가 필요하면 저장은 UTC로 두고 **표시 시점에만** 변환한다:
  `dt.astimezone(ZoneInfo("Asia/Seoul"))`.

### 2. 스케줄의 타임존을 **명시**한다

Airflow DAG는 타임존을 두 방법 중 하나로 명시한다. 둘 다 없으면 Airflow 기본 타임존(UTC)으로
cron을 해석해 9시간 어긋난다.

- timetable 인자: `CronTriggerTimetable("30 8 * * *", timezone="Asia/Seoul")`(`alerts_digest`·`nvd_kev`)
- cron 문자열이면 **tz-aware `start_date`** 의 타임존이 DAG 타임존이 된다:
  `schedule="0 9 * * *"` + `start_date=pendulum.datetime(..., tz="Asia/Seoul")`(`github_trending`)

> **예외** — 파티션 키가 그대로 원천 API의 날짜 파라미터로 나가는 일자 파티션은 **UTC**로 둔다
> (Airflow `CronDataIntervalTimetable(..., timezone="UTC")` — `fx_rates_daily`·`equity_ohlcv_daily`·`nvd_cves`).
> KST 하루와 원천 달력일이 9시간 어긋나고 그 어긋남은 기록되지 않는다. 규칙 정본은
> [airflow.md](airflow.md).

### 3. 컨테이너 `TZ`는 저장 타임존과 혼동하지 않는다

`TZ`는 **로그·프로세스 로컬 시간**에만 영향을 준다. Iceberg/Postgres에 **저장되는 값은
여전히 UTC**여야 한다(규칙 1).

> **Trino/Postgres에는 `TZ`를 넣지 않는다.** Trino JVM 기본 타임존을 바꾸면 `current_timestamp`
> 등 쿼리 시각 함수가 KST가 되어 "저장은 UTC" 원칙과 충돌할 수 있다.

## 적용 체크리스트

- [ ] 신규 태스크·헬퍼에서 `datetime`은 `tz=timezone.utc`로 생성 (상시 규칙)
- [ ] 신규 DAG는 timetable `timezone=` 또는 tz-aware `start_date`로 타임존 명시 (상시 규칙)

> **이력**: 철거된 Dagster(#337)는 `ScheduleDefinition(execution_timezone="Asia/Seoul")`와 compose
> 공용 앵커의 `TZ=Asia/Seoul`로 같은 규칙을 지켰다. 마지막 판본은
> [커밋 `ea3aee9`의 이 문서](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/docs/conventions/timezone.md).

## 참고

- Airflow — Time zones: https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timezone.html
- Python — `datetime` timezone-aware objects: https://docs.python.org/3/library/datetime.html
- Python — `zoneinfo`: https://docs.python.org/3/library/zoneinfo.html
- ruff — flake8-datetimez(`DTZ`): https://docs.astral.sh/ruff/rules/#flake8-datetimez-dtz

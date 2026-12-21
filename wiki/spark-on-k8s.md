# Spark를 K8s 위로 옮기며 — 파드가 뜬 것과 계산이 거기서 도는 것은 다르다

> 스터디 장. 상주 Spark SQL 엔드포인트를 로컬 모드에서 쿠버네티스 리소스 매니저로 옮기며 배운 것.
> 결론부터 쓰면 — **`--master` 한 줄을 바꾸면 소유권·수명·자격증명 축 셋이 함께 열린다.**
>
> 회고다 — 그 상주 엔드포인트(Spark Connect)는 이후 철거됐고,
> 지금 Spark는 Spark Operator의 `SparkApplication`으로만 돈다.

## 개념

Spark는 대용량 배치 엔진이다.
쿠버네티스 위에서는 executor가 **별도 파드**로 뜬다.
이 저장소는 Spark Operator가 `SparkApplication` CR 한 장으로 잡을 실행한다.

- 공식 문서: [Apache Spark](https://spark.apache.org/docs/latest/) ·
  [Spark Kubernetes Operator](https://apache.github.io/spark-kubernetes-operator/) ·
  [Iceberg + Spark](https://iceberg.apache.org/docs/latest/spark-getting-started/)

## 이 저장소에서의 쓰임

- 오퍼레이터: ArgoCD 앱 [`gitops/charts/spark-operator/`](https://github.com/Melting-Face/pipeline-study/blob/main/gitops/charts/spark-operator)
- 러너 이미지: [`k8s/spark/Dockerfile.spark-runner`](https://github.com/Melting-Face/pipeline-study/blob/main/k8s/spark/Dockerfile.spark-runner)
- PoC 매니페스트: [`k8s/spark/sparkapplication-poc.yaml`](https://github.com/Melting-Face/pipeline-study/blob/main/k8s/spark/sparkapplication-poc.yaml) ·
  [`k8s/spark/poc_ingest.py`](https://github.com/Melting-Face/pipeline-study/blob/main/k8s/spark/poc_ingest.py)
- 트리거: [`defs/poc/resources.py`](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/dagster/dockerfile.d/src/src/dagster_project/defs/poc/resources.py)의
  `SparkOperatorResource`가 CR을 제출하고 폴링한다.
- 쓰는 곳: Iceberg 카탈로그 `iceberg`와 S3(SeaweedFS)다. dbt 엔진은 Spark가 아니라 Trino다.

경로 출처는 [docs/architectures/spark.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/architectures/spark.md) 「어떻게 도나」다.
아래 「함정」의 Spark Connect 상주 서버는 철거된 구성이다(「함정」 첫 절).

## 실습

**띄우기** — 러너 이미지를 로컬 레지스트리에 올린다. 최초 1회, 그리고 이미지를 바꿀 때 한다.

출처: [docs/setup.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup.md) §4 「러너 이미지」

```shell
podman build -f k8s/spark/Dockerfile.spark-runner -t localhost:5001/spark-runner:0.6.0 k8s/spark
podman push --tls-verify=false localhost:5001/spark-runner:0.6.0
```

레지스트리에 이미 태그가 있으면 다시 올리지 않는다. 태그 목록으로 확인한다.
이번 관측에서는 이미지가 레지스트리 볼륨에 남아 있어 build·push를 하지 않았다 — 두 명령의 출력은 미관측이다.

```text
# 관측: curl -s http://127.0.0.1:5001/v2/spark-runner/tags/list
{"name":"spark-runner","tags":["0.5.0","0.6.0"]}
```

**확인** — 매니페스트가 push한 태그를 가리키는지 본다.

출처: [docs/setup.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup.md) §4 「러너 이미지」

```shell
grep -rn "image:" k8s/spark/*.yaml k8s/flink/*.yaml
```

```text
# 관측: grep -rn "image:" k8s/spark/*.yaml k8s/flink/*.yaml
k8s/spark/sparkapplication-poc.yaml:32:        spark.kubernetes.container.image: "localhost:5001/spark-runner:0.6.0"
k8s/flink/flinkdeployment-session.yaml:19:    image: localhost:5001/flink-runner:0.3.0
```

- 성공 기준: `k8s/spark/*.yaml`의 `image:` 태그(`spark-runner:0.6.0`)가 레지스트리 태그 목록에 있다.
  §4는 태그를 올릴 때 `image:`도 함께 바꾸라고 적는다.
- 잡 제출은 Dagster의 `SparkOperatorResource`가 맡는다. 손 제출 명령은 출처 문서에 없다 — 미관측이라 비워 둔다.
- Flink와 동시에 띄울 때는 `spark.executor.instances` ≤ 1을 지킨다(§3-2).

**내리기** — 출처 문서에 명령이 없다. 미관측이라 비워 둔다.
회수 판정은 「함정」 ①의 executor 셀렉터로 한다.
CR이 남아 있지 않은지는 아래로 본다.
이번에 Spark 잡을 돌리지 않았으므로 잡을 낸 뒤의 회수가 아니라 CR이 없는 상태다.

```text
# 관측: kubectl get flinkdeployment,sparkapplication -A   (회수 뒤)
No resources found
```

## 고장 대응

| 증상 | 먼저 볼 것 | 처방 |
| --- | --- | --- |
| JVM 파드가 `unable to create native thread`(메모리는 여유) | `k8s-up.sh` 출력에 PID 상한 경고가 있는가 | 원인은 컨테이너 PID 상한이다. 경고가 나면 클러스터를 재생성한다(비가역) — [pids.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/conventions/k8s/pids.md) |
| S3 업로드는 성공했는데 객체가 손상된다 | executor에도 체크섬 환경변수가 있는가 | `AWS_REQUEST_CHECKSUM_CALCULATION=when_required` — [checksum.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/conventions/k8s/checksum.md) |
| (철거된 Spark Connect 시절) replica 0 뒤에도 executor 파드가 `Running` | `kubectl get pods -l spark-role=executor` | driver 파드를 executor의 소유자로 건다 |
| (철거된 Spark Connect 시절) 상주 driver 파드가 재시작 루프에 빠진다 | `--deploy-mode cluster`를 줬는가 | `--deploy-mode`를 주지 않는다(client) |
| (철거된 Spark Connect 시절) `PYTHON_VERSION_MISMATCH` | 클라이언트 커널과 서버 이미지의 파이썬 마이너 버전 | 두 마이너 버전을 맞춘다 |

첫 행의 재생성은 카탈로그도 지우므로 재적재가 필요하다(카탈로그 Postgres는 CNPG 소유) —
[cnpg.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/conventions/k8s/cnpg.md)

앞 두 행은 [docs/setup.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup.md) §8, 나머지는 아래 「함정」에서 옮겼다.

## 함정

### 무엇을 바꿨나

노트북과 dbt가 붙는 SQL 엔드포인트로 **Spark Connect** 서버를 썼다(이후 철거했고, 지금 그 자리는
Trino다). 배치 잡은 끝나면 사라져 세션을 유지할 수 없으므로, 이것만 Deployment로 상주시켰다.

그 서버가 **`--master local[2]`** 로 돌고 있었다. 이름은 클러스터인데 실제로는 **파드 한 개 안의
로컬 모드**였고 executor가 없었다. 쿠버네티스는 그 파드를 스케줄했을 뿐, 계산을 분산하지 않았다.

이것을 `--master k8s://…`로 바꿨다. 바꾸고 나면 executor가 **별도 파드**로 뜬다.

### client mode를 골랐다

`--deploy-mode`를 주지 않는다. 기본값 client이고, 그러면 **driver는 Deployment 파드 그 자체**다.
`cluster`를 주면 제출 명령이 별도 driver 파드를 만들고 원래 파드는 즉시 종료해서,
서비스가 리스너 없는 대상을 가리킨다. 증상은 "접속이 안 된다"가 아니라 **파드 재시작 루프**다.

client mode를 고르면 세 가지가 따라온다.

- driver 자원 다이얼은 `spark.driver.memory`가 아니라 **파드의 requests/limits**다.
- executor를 만드는 주체가 이 파드이므로 인증은 **파드의 서비스 계정**으로 한다.
- executor가 driver에게 **역방향으로 접속**한다. 그래서 driver 주소가 필요하다.

### 에러 없이 깨진 것 ① — 회수 다이얼이 절반만 듣는다

상주 컴퓨트는 안 쓸 때 replica를 0으로 내린다. 그런데 executor 파드에 **소유자를 걸어 두지 않으면**
그 명령이 **driver만 내리고 executor를 남긴다.**

남은 executor는 driver를 잃어 아무 일도 못 하면서 CPU 한 개와 메모리를 계속 점유한다.
파드 목록에 그냥 `Running`으로 보인다. 에러도, 재시작도, 알림도 없다.

```shell
kubectl scale deploy/spark-connect --replicas=0   # 당시 명령 — 이 배포는 철거됐다
kubectl get pods -l spark-role=executor   # 여기가 비어야 회수가 끝난 것이다
```

고치는 방법은 driver 파드 이름을 설정으로 넘겨 executor의 소유자로 거는 것이다. 그러면
driver가 사라질 때 쿠버네티스가 executor를 함께 지운다.

⚠️ **"종료 시 executor를 삭제한다"는 옵션이 이미 기본값으로 켜져 있는데도 그렇다.**
그 옵션은 **정상 종료 경로만** 덮는다. 소유자 설정의 대체재가 아니다.

이 프로젝트는 같은 형태를 이미 한 번 겪었다. 검증용으로 띄운 상주 컴퓨트가 반나절 넘게 살아
있었고, 발견 경로는 성능 이상이 아니라 **"안 쓰는 것 정리"** 였다. 성능으로는 드러나지 않는다.

### 에러 없이 깨진 것 ② — 한 몸이던 것이 갈라지며 설정이 새어 나간다

오브젝트 스토리지가 최신 AWS SDK의 체크섬 프레이밍을 풀지 못해서, 그것을 끄는 환경변수 두 개를
driver에 걸어 두고 있었다. **로컬 모드에서는 driver와 executor가 한 프로세스**라 그 두 개가
양쪽을 동시에 덮었다.

executor가 별도 파드가 되는 순간 그 우연이 깨진다. executor에도 같은 환경변수를 명시하지 않으면
**업로드가 성공한 것처럼 보이면서 객체가 프레이밍이 붙은 채 저장된다.**

⇒ 전환에서 가장 먼저 확인할 것은 성능이 아니라 **"한 몸이라서 덮여 있던 것이 무엇인가"** 다.
자격증명, 환경변수, 파일시스템 설정이 전부 이 축에 걸린다.

### 그럴듯해서 속은 것 ① — 두 경로가 다르게 실패하는데 하나로 읽었다

내부 문서에 *"원격 세션에서는 클라이언트가 보낸 설정이 조용히 무시된다"* 고 적혀 있었다.
그래서 노트북에 「조용히 무시되는 것을 관측하는 셀」을 만들었다. 그런데 실행하니 **예외가 터졌다.**

```text
AnalysisException: [CANNOT_MODIFY_CONFIG] Cannot modify the value of the Spark config
```

경로가 **둘**이었다.

| 무엇으로 설정하나 | 어떻게 실패하나 |
| --- | --- |
| 세션을 만들 때 빌더에 넘기는 설정 | 조용히 무시된다 — 경고로 강등된다 |
| 세션이 살아 있을 때 런타임 API로 바꾸기 | **예외로 거부된다** |

문서가 말한 것은 앞의 경로였고, 내가 쓴 것은 뒤의 경로였다. 같은 값을 같은 이름으로 설정하는데
실패 방식이 반대다. **문서가 틀린 게 아니라 내가 두 경로를 한 문장으로 뭉갠 것이다.**

⇒ 실행해 보지 않았다면 노트북에 **거짓 설명을 박제**했을 것이다. 그럴듯했기 때문에 더 위험했다.

### 그럴듯해서 속은 것 ② — 파드가 떴으니 거기서 돌겠지

전환이 됐는지 확인하려고 executor 파드 목록을 봤다. 하나 떠 있었다. 성공으로 읽었다.

그런데 **파드가 존재하는 것**과 **내 쿼리가 거기서 계산된 것**은 다른 축이다.
파드는 뜨고 등록까지 됐는데 태스크는 driver가 다 처리하는 상태도 성립한다.

호스트 이름을 돌려주는 사용자 정의 함수를 걸어 확인하려 했더니 이렇게 죽었다.

```text
PYTHON_VERSION_MISMATCH: Python in worker has different version (3, 10) than that in driver 3.12
```

원격 세션에서 파이썬 함수는 **클라이언트에서 직렬화돼 executor의 파이썬이 실행**한다.
두 파이썬의 마이너 버전이 같아야 한다. 서버 이미지와 내 노트북 커널이 달랐다.

그래서 다른 경로로 셌다 — 쿼리 **전후로 executor별 누적 태스크 수**를 읽는다.

```text
[전] executor 1   completedTasks=484      driver  0
[후] executor 1   completedTasks=486 (+2) driver  0 (+0)
```

🔴 **`driver` 행이 0으로 남는 것이 이 관측의 핵심이다.** executor 쪽 숫자만 보면
"원래 그 값이었다"와 구분되지 않는다. **음성 대조가 같이 있어야 양성이 증거가 된다.**

### 그럴듯해서 속은 것 ③ — 같은 이름의 두 파티션

노트북에 「파티션 프루닝이 도는 것을 보여주는 셀」을 넣으려 했다. 이 프로젝트의 적재 자산은
**날짜 파티션**을 쓰고 있으니 당연히 될 줄 알았다.

안 됐다. **테이블에 파티션 스펙이 아예 없었다.**

| 무엇 | 정체 | 어디에 있나 |
| --- | --- | --- |
| 오케스트레이터의 파티션 | 적재의 **논리 단위** — 어느 조각을 다시 쓸지 | 자산 정의 |
| 테이블 형식의 파티션 | 파일의 **물리 레이아웃** | 테이블 스펙 |

적재 헬퍼가 테이블을 만들 때 파티션 스펙을 주지 않는다. 그래서 논리 파티션은 있는데 물리
파티션은 없다. 스킵은 파티션 프루닝이 아니라 **파일별 최소·최대 통계**로 일어난다.

같은 단어가 두 층에서 다른 것을 가리키는데, 한쪽을 보고 다른 쪽을 안다고 생각했다.

같은 셀에서 하나 더 걸렸다. 스냅샷 계보를 보여주려고 *"이 쓰기 방식은 계보를 끊는다"* 는
내부 기록을 그대로 옮겨 적었는데, 실제로 세어 보니 **부모 없는 스냅샷이 하나뿐인 선형 체인**이었다.
그 테이블은 그 문제를 겪지 않은 쪽이었다. 옮겨 적기 전에 **세어 봤어야 했다.**

### 그럴듯해서 속은 것 ④ — 종료 코드가 0이라 아무 일도 없었다고 읽었다

전환 뒤 회귀 점검 스크립트를 돌렸다. 통과했다. **종료 코드 0.**

로그를 열어 보니 마지막에 이렇게 적혀 있었다.

```text
⚠ 정리 실패 — 임시 스키마 수동 삭제 필요
   unable to create native thread: possibly out of memory or process/resource limits reached
```

**시스템은 정직했다.** 에러를 로그에 찍었고, 스크립트는 자기가 검사 항목으로 정의한 것을 전부
통과했으니 0을 냈다. 정리 실패를 회귀로 치지 않도록 만들어져 있었을 뿐이다.
틀린 것은 **종료 코드 하나만 보고 「아무 일도 없었다」로 읽은 쪽**이다.
남은 임시 테이블은 다음 사람이 발견한다.

📌 종료 코드는 **그 스크립트가 무엇을 실패로 정의했는지**를 말할 뿐, 무슨 일이 있었는지 말하지 않는다.
같은 형태를 이 작업에서 세 번 더 밟았다 — 파이프 끝 명령의 종료 코드를 앞 명령의 것으로 읽었고,
셸이 변수를 단어로 나누지 않아 검사기가 **파일을 하나도 안 읽고 「0건」** 을 냈고(하필 보안 스캔이었다),
없는 명령을 부른 스크립트가 실행조차 못 했는데 배경 작업은 성공으로 보고했다.
셋 다 **성공처럼 생긴 미실행**이다.

### 그래서 무엇을 배웠나

**한 몸이던 것을 가르면, 가려져 있던 의존이 전부 드러난다.** 로컬 모드에서 driver와 executor가
한 프로세스였다는 사실이 자격증명·환경변수·파이썬 버전을 전부 덮고 있었다. 전환의 작업량은
`--master` 한 줄이 아니라 **그 우연에 기대고 있던 것들의 목록**이다.

**수명과 소유권은 다른 축이다.** "종료 시 삭제한다"는 옵션이 켜져 있어도 소유자가 없으면
회수되지 않는다. 자원을 만드는 코드를 쓸 때는 **누가 이것의 부모인가**를 함께 정해야 한다.

**부정 결과는 관측 경로가 살아 있을 때만 유효하다.** executor가 0건이라는 관측은 셀렉터가
틀려도 똑같이 0건으로 나온다. 그래서 전환 **전에** 0건을 찍어 두고, 셀렉터 없는 전체 목록을
대조군으로 함께 봤다. 전환 후 executor가 뜬 것이 증거가 되는 이유는 그 짝이 있기 때문이다.

**문서를 옮겨 적기 전에 실행해 본다.** 이 노트의 「속은 것」 넷 중 앞의 셋은 내부 문서를 정확히
읽었는데도 생겼다. 문서가 틀린 게 아니라 **내 상황이 그 문서의 전제와 달랐다.**
실행은 그 차이를 즉시 드러낸다. 그럴듯한 설명일수록 검산 없이 통과한다.

**그리고 이 문장이 한 번 틀렸다.** 처음에는 「세 개」라고 적혀 있었다. 절 하나를 다른 범주로
옮기면서 개수를 세는 문장을 같이 고치지 않았고, 그 상태로 커밋 훅·CI 네 잡·공개 위키 발행까지
전부 통과했다. **산문 속의 수는 어느 기계도 세지 않는다** — 링크는 검사되고 줄 길이도 검사되지만
「셋」이 정말 셋인지는 사람이 다시 읽어야 나온다. 발견 경로는 다른 사람이 자기 노트에서 같은 실수를
찾아 알려준 것이었다.

---

[← 홈으로](Home.md) · [Dagster 오케스트레이션](dagster-orchestration.md) · [엔진마다 값이 갈리는 SQL](cross-engine-sql.md)

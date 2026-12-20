# 빈 클러스터를 세우며 — 순서는 취향이 아니라 제약이다

> 스터디 장. 아무것도 없는 로컬 쿠버네티스에 레이크하우스 한 벌을 올리며 배운 것.
> 결론부터 쓰면 — **단계를 가르는 것은 의존이 아니라 「소유」와 「해석 시점」이다.**

## 개념

kind는 컨테이너를 노드로 삼아 로컬 쿠버네티스 클러스터를 만든다. 이 저장소는 Podman 위에 올린다.
그 위는 Terraform 스택 둘과 ArgoCD가 층층이 쌓는다.

- 공식 문서: [Kubernetes](https://kubernetes.io/docs/home/) · [kind](https://kind.sigs.k8s.io/)

## 이 저장소에서의 쓰임

아래 층부터 쌓인다. 각 층은 바로 아래 층이 있어야 만들어진다.

| 층 | 만드는 주체 | 경로 |
| --- | --- | --- |
| ① VM · ② 레지스트리 | `podman machine` · `podman run` | [`scripts/k8s-up.sh`](https://github.com/Melting-Face/pipeline-study/blob/main/scripts/k8s-up.sh) |
| ③ 클러스터 · S3 | Terraform 스택 A | [`terraform/cluster/kind/`](https://github.com/Melting-Face/pipeline-study/blob/main/terraform/cluster/kind) |
| Secret | `kubectl create secret` | [`scripts/k8s-secrets.sh`](https://github.com/Melting-Face/pipeline-study/blob/main/scripts/k8s-secrets.sh) |
| ④ 플랫폼 | Terraform 스택 B | [`terraform/platform/`](https://github.com/Melting-Face/pipeline-study/blob/main/terraform/platform) |
| ⑤ 앱 | ArgoCD | [`gitops/`](https://github.com/Melting-Face/pipeline-study/blob/main/gitops) |

- kubeconfig는 `~/.kube/lakehouse.config`다.
- 경로 출처는 [docs/architectures/k8s.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/architectures/k8s.md) 「어떻게 도나」와
  [docs/setup.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup.md) §3 「층 지도」다.
- 아래 「함정」의 여섯 단계 표는 회고 당시의 구성이다. 올리는 절차는 「실습」을 따른다.

## 실습

명령은 저장소 **루트 체크아웃(`main`)** 에서 실행한다. 스택 A는 linked worktree에서 precondition이 멈춘다.
층마다 직접 치며 배우려면 [docs/setup/local-k8s.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup/local-k8s.md)를 따른다.

**띄우기**

출처: [docs/setup.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup.md) §3 「올리기 (단축 경로)」

```shell
scripts/k8s-up.sh

# 스택 A 변수 3개(S3 키 2개 · podman 소켓) — 값을 화면에 찍지 않는 준비 명령은 setup/local-k8s.md 2단계
terraform -chdir=terraform/cluster/kind init                # 클러스터 + SeaweedFS 컨테이너 + 버킷
terraform -chdir=terraform/cluster/kind apply
export KUBECONFIG=~/.kube/lakehouse.config

./scripts/k8s-secrets.sh                  # 앱보다 먼저 — Airflow Secret 8종 포함

terraform -chdir=terraform/platform init
terraform -chdir=terraform/platform apply   # 기본값: kind-lakehouse · 8080 · target_revision=main

kubectl get applications -n argocd        # 전부 Synced · Healthy 면 수렴
```

관측한 출력은 핵심만 발췌했다. 클러스터·컨테이너가 없는 빈 상태에서 돌렸다.

```text
# 관측: scripts/k8s-up.sh
...
[k8s] 로컬 레지스트리 기동: kind-registry → 127.0.0.1:5001
<컨테이너 ID>
[k8s] 없음: seaweedfs — 스택 A apply가 만든다
[k8s] 없음: lakehouse-control-plane — 스택 A apply가 만든다
[k8s] 완료: podman machine + 레지스트리(127.0.0.1:5001) 준비됨
[k8s] 다음: terraform -chdir=terraform/cluster/kind apply (클러스터), 이후 platform 스택
```

- 성공 기준: 끝줄이 `완료`이고, 클러스터·SeaweedFS는 `없음 … 스택 A apply가 만든다`로 안내된다.

```text
# 관측: terraform -chdir=terraform/cluster/kind apply
Apply complete! Resources: 5 added, 0 changed, 3 destroyed.
```

- 성공 기준: `Apply complete!`. 이번 `3 destroyed`는 `terraform_data` 교체(레지스트리 인증서·네트워크·버킷)이다.

```text
# 관측: ./scripts/k8s-secrets.sh
[k8s] Secret 생성: default/lakehouse-creds
[k8s] Secret 생성: default/catalog-pg-app
...
[k8s] Secret 생성: airflow/airflow-conn-polygon
[k8s] 완료. 카탈로그 Cluster는 ArgoCD(catalog-postgres)가, S3는 클러스터 밖 스택 A(terraform/cluster/kind)가 맡는다
```

- 성공 기준: 끝줄이 `완료`다. 선택 Secret은 `건너뜀`으로 나올 수 있다(`physionet-creds` — 자격 환경변수 미설정).
- ⚠️ 위 관측은 NVD·알림 DAG가 생기기 전 것이다. 지금 스크립트는 `airflow-conn-polygon` 뒤에
  `airflow-conn-nvd`·`airflow-conn-discord`·`airflow-alerts-watchlist`도 만든다(그 출력은 관측해 싣지 않았다).

```text
# 관측: terraform -chdir=terraform/platform apply
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

- 성공 기준: 3개(`argo-cd`·`appset`·`ingress-nginx` helm 릴리스)가 생성된다.
- apply 직후 Application은 아직 대부분 `OutOfSync`·`Missing`이다. 수렴은 다음 절의 확인으로 본다.

**확인** — 층마다 하나씩 본다.

출처: [docs/setup/local-k8s.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup/local-k8s.md) 2·4·5단계 「확인」

```shell
kubectl get nodes                                # lakehouse-control-plane  Ready
podman inspect -f '{{.State.Health.Status}}' seaweedfs   # healthy
helm list -A                                  # ingress-nginx · argo-cd · appset
kubectl get applications -n argocd                # 전부 Synced · Healthy
```

```text
# 관측: kubectl get nodes
NAME                      STATUS   ROLES           AGE   VERSION
lakehouse-control-plane   Ready    control-plane   <경과>   v1.35.0
```

- 성공 기준: 노드 `lakehouse-control-plane`이 `Ready`다.

```text
# 관측: podman inspect -f '{{.State.Health.Status}}' seaweedfs
healthy
```

- 성공 기준: 출력이 `healthy` 한 단어다.

```text
# 관측: helm list -A
NAME         	NAMESPACE    	REVISION	UPDATED                             	STATUS  	CHART               	APP VERSION
appset       	argocd       	1       	<시각>	deployed	appset-0.1.0
argo-cd      	argocd       	1       	<시각>	deployed	argo-cd-10.9.6      	v3.5.3
ingress-nginx	ingress-nginx	1       	<시각>	deployed	ingress-nginx-4.15.1	1.15.1
```

- 성공 기준: 릴리스 셋(`appset`·`argo-cd`·`ingress-nginx`)이 모두 `deployed`다.

```text
# 관측: kubectl get applications -n argocd
NAME               SYNC STATUS   HEALTH STATUS
airflow            Synced        Healthy
catalog-postgres   Synced        Healthy
cnpg-operator      Synced        Healthy
flink-operator     Synced        Healthy
prometheus         Synced        Healthy
spark-operator     Synced        Healthy
storage-external   Synced        Healthy
trino              Synced        Healthy
```

- 성공 기준(수렴, 5단계): Application 수가 `gitops/apps/*/config.yaml` 수와 같고(위 관측에서는 8개),
  전부 `Synced` · `Healthy`다. 스택 B apply 직후에는 바로 오지 않는다 — 수 분 폴링한다.
- 그 전에는 `airflow`(마이그레이션 Job → 상주 파드)와 `prometheus`(`ContainerCreating`)가
  마지막까지 `Progressing`이었다.
  수렴 중의 `Progressing`은 고장이 아니다.

**내리기**

- 일상 회수: 검증이 끝나면 그 자리에서 내린다 —
  [docs/conventions/k8s.md 「회수 규율은 예산이 늘어도 유지된다」](https://github.com/Melting-Face/pipeline-study/blob/main/docs/conventions/k8s.md#회수-규율은-예산이-늘어도-유지된다)
- 철거: [docs/setup/local-k8s.md 「내리기」](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup/local-k8s.md#내리기).
  ⚠️ 이 절은 클러스터를 지운다. CNPG 카탈로그도 함께 사라져 재적재가 필요하다
  ([cnpg.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/conventions/k8s/cnpg.md)).

## 고장 대응

| 증상 | 먼저 볼 것 | 처방 |
| --- | --- | --- |
| `k8s-up.sh`가 rootful 오류로 멈춘다 | 머신의 rootful 여부 | `podman machine set --rootful` 후 재시작 — [architectures/k8s.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/architectures/k8s.md) |
| `MACHINE_*`를 바꿔도 VM 자원이 그대로다 | 머신을 새로 만들었는가 | 머신을 중지하고 `podman machine set --cpus/--memory` — [resource-sizing.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/resource-sizing.md) |
| `k8s-secrets.sh`가 「반쪽 Secret 쌍」으로 멈춘다 | 쌍 중 남은 쪽 | 남은 쪽을 지우고 다시 실행한다 — [cnpg.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/conventions/k8s/cnpg.md) |
| 스택 A `terraform apply`가 linked worktree를 거부한다 | 실행한 체크아웃 | 루트 체크아웃에서 실행한다. state도 거기 있다 |
| 호스트 포트를 바꿔야 한다 | 클러스터 생성 때 건 포트 매핑이 원하는 값인가 | 포트 매핑은 생성 시점에만 정해지므로 클러스터를 다시 만든다(비가역, 카탈로그 재적재 필요) — [argocd-gitops.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/argocd-gitops.md) §6 |
| 15432 port-forward가 접속마다 끊긴다 | 호스트 압박 판정 지표 | 재기동 루프로 감싼다 — [resource-sizing.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/resource-sizing.md) |
| 레지스트리 기동이 `the container name "<레지스트리>" is already in use`로 죽는다 | 컨테이너가 중지 상태로 있는가 | 새로 만들지 않고 시작한다 |
| 클러스터 이름은 보이는데 다음 단계가 노드 명령에서 죽는다 | 노드 컨테이너 상태(`exit 137`) | 노드를 시작하고 API가 응답할 때까지 기다린다 |
| 파드가 `Init:ErrImagePull` | 이미지를 push했는가 | push하면 kubelet이 재시도해 같은 파드가 올라온다. 지우지 않는다 |
| 스택 A `plan`이 `could not locate any control plane nodes for cluster named 'lakehouse'`로 멈춘다 | state에 `kind_cluster.this`가 있는데 `kind get clusters`·노드 컨테이너는 없는가 | state 백업 후 `terraform -chdir=terraform/cluster/kind state rm kind_cluster.this`, 다시 `plan`한다. state 편집이라 비가역 게이트를 거친다 |
| 호스트 수면 뒤 VM 시계가 호스트보다 뒤처진다 | 호스트 `date +%s`와 `podman machine ssh 'date +%s'`의 차 | VM 안에서 시계를 호스트 epoch로 맞춘다: `podman machine ssh "sudo date -u -s @<호스트 epoch>"`. 상주 컴퓨트가 떠 있으면 영향을 먼저 본다 |

앞 여섯 행은 [docs/setup.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/setup.md) §8, 그다음 셋은 아래 「함정」에서 옮겼다.
마지막 두 행은 이 장의 실습 관측에서 왔다.
첫 번째 관측 행의 `state rm` 뒤 `plan`은 `5 to add, 0 to change, 3 to destroy`였고, 3은 `terraform_data` 교체다.
비가역 게이트의 판정 기준은 [risk.md](https://github.com/Melting-Face/pipeline-study/blob/main/docs/risk.md) §4다.

## 함정

### 무엇을 세웠나

노트북 한 대 안에 컨테이너 VM을 띄우고, 그 안에 쿠버네티스 클러스터를 만든다.
그 위에 오퍼레이터 셋 — 배치 컴퓨트·스트리밍 컴퓨트·데이터베이스 — 과 인증서 발급 체인,
오브젝트 스토리지, 카탈로그 데이터베이스, 오케스트레이터가 차례로 올라간다.

**제품 이름은 가리지 않는다**(런타임 값을 가린다). 클러스터는 **kind**를 Podman 위에
올린 것이고, 오퍼레이터 셋은 **Spark Operator · Flink Kubernetes Operator ·
CloudNativePG**, 인증서는 **cert-manager**(뒤에 유일한 소비자였던 Flink 웹훅을 끄며 철거),
인그레스는 **ingress-nginx**,
오브젝트 스토리지는 **SeaweedFS**, 오케스트레이터는 **Dagster**다.
테이블 형식은 **Apache Iceberg**이고 카탈로그를 PostgreSQL에 둔다.

"한 명령으로 올린다"가 안 된다. 빈 클러스터 최초 구축은 **여섯 단계**이고
그중 **같은 도구가 두 번** 나온다.

| 단계 | 무엇을 만드나 | 누가 소유하나 |
| --- | --- | --- |
| ① | 컨테이너 VM · 클러스터 · 로컬 레지스트리 · 인그레스 컨트롤러 | 셸 |
| ② | 오퍼레이터 네임스페이스 · 인증서 관리자 · 백업 플러그인 | 셸 |
| ③ | **오퍼레이터 셋만** — 대상을 찍어서 | Terraform |
| ④ | 크리덴셜 · 오브젝트 스토리지 · 버킷 · 카탈로그 DB | 셸 |
| ⑤ | 나머지 매니페스트 열여덟 — CA 체인 · RBAC · 오케스트레이터 | Terraform |
| ⑥ | 러너 이미지 빌드·push · 설정 맵 | 셸 |

처음엔 과하다고 생각했다. 줄여 보려고 하나씩 들여다보니
**줄일 수 없는 이유가 단계마다 달랐다.** 그 이유들이 이 글이다.

### 에러 없이 깨진 것 ① — 도는 클러스터는 코드의 알리바이가 아니다

오퍼레이터 셋은 각각 자기 네임스페이스에 들어간다. 그런데 그 네임스페이스를
**아무도 만들지 않는 상태**였다.

- 백업 플러그인의 원격 매니페스트는 네임스페이스를 **참조만** 하고
  `kind: Namespace` 문서는 **0건**이다. 문서 열일곱 개를 전수로 셌다.
- helm 릴리스 셋은 전부 `create_namespace = false`다. 이건 실수가 아니라 결정인데,
  플래그가 상태에 기록되지 않아 **매 plan이 update로 뜨고 진짜 diff가 묻히기** 때문이다.

그런데도 라이브 클러스터는 멀쩡히 돌고 있었다. **과거 설치 명령이 만들어 둔 네임스페이스가
남아 있었기 때문**이다. 설치 주체를 셸에서 Terraform으로 옮기면서 `--create-namespace`가
사라졌고, 그 뒤로 코드는 **빈 클러스터에서 재현되지 않는 상태**로 있었다.

🔴 **라이브 클러스터의 건강은 현행 코드가 옳다는 증거가 아니다.** 클러스터는 누적된 상태이고
코드는 그중 일부만 만든다. 둘이 어긋났는지는 **빈 클러스터에서만** 드러난다.

빼고 돌리면 더 나쁘다. 네임스페이스가 없어도 **클러스터 스코프 오브젝트는 먼저 생성된다** —
CRD와 ClusterRole은 그대로 들어가고, 네임스페이스 스코프 아홉 개만 이렇게 죽는다.

```text
namespaces "<오퍼레이터-ns>" not found
```

CRD는 생겼고 에러는 아홉 줄이다. **부분 성공처럼 보인다.**

### 에러 없이 깨진 것 ② — 볼륨에 이름을 안 붙이면 되돌릴 길이 없다

클러스터가 이미지를 받아 가는 로컬 레지스트리는 컨테이너 하나로 돈다.
러너 이미지들이 여기 push돼 있다.

이 컨테이너를 **익명 볼륨**으로 띄우면, 정리 스크립트의 컨테이너 강제 삭제 한 번에
**push해 둔 이미지가 전부 사라진다.** 되돌리는 유일한 길은 전량 재빌드다.

볼륨에 이름을 붙이면 컨테이너를 지워도 볼륨이 남아 다음 기동이 그대로 이어받는다.
선언 한 줄 차이인데 **가역과 비가역이 갈린다.**

⚠️ 이 축은 성능에도 에러에도 안 나타난다. 지워진 다음에야 안다.
그래서 자원을 만드는 코드를 쓸 때 **"이걸 지우면 무엇이 같이 지워지나"** 를 먼저 적는다.

### 그럴듯해서 속은 것 ① — `Plan: 20 to add`를 띄운 채 실패한다

Terraform 스택 하나가 리소스 **스물한 개**를 적용한다 —
매니페스트 열여덟 개와 helm 릴리스 셋이다. 그중 **하나**가 CloudNativePG의
커스텀 리소스이고, 그 CRD를 **같은 스택의 helm 릴리스가 같은 apply 안에서 만든다.**

순서 문제니까 `depends_on`이면 되겠다고 생각했다. 안 된다.
`depends_on`은 **apply 순서**를 보장하지만, 매니페스트 리소스는 **plan 시점에**
API 서버에 물어 종류를 해석한다. plan은 apply보다 먼저다.

```text
Error: API did not recognize GroupVersionKind from manifest (CRD may not be installed)
  no matches for kind "<커스텀 리소스>" in group "<오퍼레이터 API 그룹>"
```

여기서 속는다. **나머지 스무 개는 정상적으로 계획된다.** 출력 맨 아래에
`Plan: 20 to add`가 찍힌 채로 죽는다. 리소스 스물한 개 중 스무 개면 "거의 다 됐다"로 읽힌다.

읽기는 그렇게 읽히는데 **적용된 것은 0개**다. plan이 실패하면 apply 단계에 들어가지 않는다.
계획의 완성도와 적용의 진척은 **다른 축**인데, 같은 화면에 나란히 찍혀 있어서 섞인다.

⇒ 이것이 apply가 두 번인 이유다. 첫 번째는 **CRD를 만들려고** 대상을 찍어 돌리고,
두 번째가 전체다. CRD가 생긴 뒤로는 한 번으로 합쳐진다.
**같은 명령이 두 번 나오는 것은 게으름이 아니라 해석 시점의 결과다.**

### 그럴듯해서 속은 것 ② — 상태는 둘이 아니라 셋이다

멱등적인 기동 스크립트를 짤 때 자연스럽게 `있으면 통과, 없으면 만든다`로 쓴다.
이 이분법이 **두 자리에서 같은 방식으로 틀렸다.**

**레지스트리 컨테이너.** "도는 중이 아니면 새로 만든다"로 짰더니,
컨테이너가 **중지 상태로 존재할 때** 이렇게 죽었다.

```text
the container name "<레지스트리>" is already in use
```

재시작 정책을 걸어 뒀는데도 VM을 재부팅하면 중지로 남을 수 있어서, 드문 경로가 아니었다.

**클러스터.** "이름이 있으면 통과"로 짰다. 그런데 클러스터 목록 명령은
**노드 컨테이너가 죽어 있어도 이름을 그대로 낸다.** 실제로 노드가 `exit 137`로 남아 있었고,
통과한 다음 단계에서 노드에 명령을 넣다가 죽었다.

| | 레지스트리 | 클러스터 |
| --- | --- | --- |
| 없음 | 만든다 | 만든다 |
| **있는데 중지** | **시작한다** | **노드를 시작하고 API가 응답할 때까지 기다린다** |
| 도는 중 | 통과 | 통과 |

📌 **가운데 칸이 늘 비어 있다.** 컨테이너·클러스터·파드·터널 전부 그렇다.
"존재하나?"와 "응답하나?"는 서로 다른 질문인데, 목록 명령 하나가 둘 다 답하는 것처럼 보인다.

그리고 재기동 분기에는 함정이 하나 더 있다. 클러스터를 **새로 만들면** 도구가 컨텍스트를
알아서 전환해 주지만, **이미 있는 것을 깨우는 분기에는 그 전환이 없다.** 뒤따르는 명령들이
현재 컨텍스트로 나가므로, 다른 클러스터가 설정에 함께 있으면 **엉뚱한 곳에 깔린다.**
이것도 에러가 아니다.

### 그럴듯해서 속은 것 ③ — 고장처럼 보이는 정상

앞의 셋과 반대 방향도 있다.

오케스트레이터의 배포 선언은 ⑤단계 Terraform이 만들고, 그 배포가 쓸 **이미지는
⑥단계 셸이 빌드해 push**한다. 순서가 그렇게 짜여 있으니 ⑤가 끝난 시점에
파드는 **이미지가 없는 상태로 먼저 생긴다.**

```text
Init:ErrImagePull
```

빨간 글씨라 손이 먼저 나간다. 그런데 이건 **정상 경로**다. 이미지를 push하면
kubelet이 스스로 재시도해 **같은 파드가 그대로 올라온다** — 재시작 횟수 0으로 실행 상태가 된다.
지우거나 롤아웃을 다시 돌릴 필요가 없다.

⇒ 앞의 셋은 **정상처럼 보이는 고장**이고 이건 **고장처럼 보이는 정상**이다.
둘 다 같은 원인에서 나온다 — **출력의 색깔이 아니라 그 출력을 만든 순서를 알아야 읽을 수 있다.**

### 그래서 무엇을 배웠나

**순서를 정하는 것은 의존이 아니라 소유와 해석 시점이다.** 여섯 단계를 보고 처음 떠올린 질문은
"무엇이 무엇을 필요로 하는가"였다. 그 답으로는 단계가 줄어들지 않았다.
실제로 단계를 가른 것은 둘이었다 — **누가 이 선언을 소유하는가**, 그리고
**그 도구가 언제 세상을 들여다보는가.** 선언 도구가 계획 단계에 클러스터를 조회하기 때문에
같은 명령이 두 번 나온다. 이건 배선이 서툴러서가 아니라 도구의 성질이다.

**빈 상태에서 돌려 보지 않은 절차는 절차가 아니다.** 네임스페이스 구멍은 몇 주 동안
아무 증상도 내지 않았다. 라이브 클러스터가 계속 초록이었기 때문이다.
**누적된 상태가 코드의 결함을 덮고 있으면, 초록은 코드가 아니라 역사를 증명한다.**

**부분 성공은 실패보다 위험하다.** 이 노트의 사례 대부분이 같은 모양이다 —
CRD는 생기고 네임스페이스 스코프만 죽는다, 리소스 스무 개는 계획되고 하나가 죽는다,
이름은 보이고 노드는 죽어 있다. **완전한 실패는 에러를 내고 멈추지만 부분 성공은 진척처럼 보인다.**
읽는 사람이 유리한 쪽으로 반올림한다.

**멱등성을 쓸 때는 가운데 칸을 먼저 적는다.** 있음/없음으로 나누면 그 사이의
"있는데 안 도는" 상태가 조용히 빠지고, 그 상태는 **재부팅 한 번이면 흔해진다.**
있음·없음이 아니라 **없음 / 있는데 안 응답 / 응답함** 셋으로 시작하는 편이 낫다.

**비가역인 것을 표시해 둔다.** 이 절차에서 되돌릴 수 없는 것은 둘뿐이었다 —
이름 없는 볼륨과 함께 사라지는 이미지, 그리고 생성 시점에만 정할 수 있는 노드의 공개 포트다.
나머지는 다시 돌리면 된다. **그 둘을 아는 것과 모르는 것의 차이가
"다시 돌리면 되지"와 "반나절"의 차이다.**

---

[← 홈으로](Home.md) · [읽는 법](how-to-read.md) · [kubectl로 판정하기](kubectl-judgement.md) · [Spark를 K8s 위로](spark-on-k8s.md)

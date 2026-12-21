# 로컬 Kubernetes — 손으로 올리기

[`../setup.md`](../setup.md) §3의 상세다. 로컬 클러스터를 **podman·terraform·kubectl 명령을 직접 치는 순서**로
올리고 내린다. 스크립트를 열어 보지 않아도 각 층이 무엇으로 만들어지고 어떻게 확인하는지 알 수 있게 하는 것이
목적이다. 같은 일을 하는 스크립트는 단계마다 「단축」 한 줄로만 적는다 — 두 경로의 결과는 같다.

검증 환경(호스트·VM 크기·버전)은 [`../setup.md`](../setup.md) §검증 환경, 설계는
[`../argocd-gitops.md`](../argocd-gitops.md).

## 층 지도

아래 층부터 쌓인다. 각 층은 바로 아래 층이 있어야 만들어진다.

| 층 | 만드는 주체 | 소유하는 것 | 확인 |
| --- | --- | --- | --- |
| ① VM | `podman machine` | podman machine(rootful) | `podman machine list` |
| ② 레지스트리 | `podman run` | 컨테이너 `kind-registry` · 볼륨 `kind-registry-data` | `podman ps -a --filter name=kind-registry` |
| ③ 클러스터 · S3 | 스택 A `terraform/cluster/kind` | kind 노드 · 포트 매핑 · kubeconfig · 노드의 레지스트리 설정 · 컨테이너 `seaweedfs` · 버킷 3개 | `kubectl get nodes` · `podman inspect -f '{{.State.Health.Status}}' seaweedfs` |
| Secret | `kubectl create secret` | `lakehouse-creds` · `catalog-pg-app` · Airflow 8종(`scripts/k8s-secrets.sh`만) | `kubectl get secret` |
| ④ 플랫폼 | 스택 B `terraform/platform` | `helm_release` 3개(ingress-nginx · argo-cd · appset) | `helm list -A` |
| ⑤ 앱 | ArgoCD | `gitops/charts/<app>` | `kubectl get applications -n argocd` |

- **Terraform이 관리하는 것은 ③과 ④**다. ①②·Secret은 Terraform state에 없다.
- 오브젝트 스토리지 **컨테이너**는 ③에 속하지만 **데이터** `seaweedfs/data`는 호스트 바인드 마운트라 state 밖이다 —
  ③을 지우고 다시 만들어도 데이터가 남는다(Terraform은 그 디렉터리를 만들지도 지우지도 않는다).
- Secret은 비밀값이라 Git(ArgoCD)에 두지 않는다. 그래서 유일하게 손(또는 스크립트)으로 만드는 클러스터 객체다.
- ⑤는 `terraform apply`로 바뀌지 않는다. `gitops/charts/`에 커밋하고 push하면 ArgoCD가 반영한다.

## 올리기

클러스터는 변수 기본값 **`lakehouse`(8080/8443)** 다 — 아래 명령은 `-var` 없이 기본값으로 올린다.
검증용 병행 클러스터처럼 이름·포트를 바꿀 때만 `-var`를 붙인다([`../setup.md`](../setup.md) §3).
명령은 모두 저장소 **루트**에서 실행한다(Terraform state 위치 때문이다 — 아래 「내리기」).

각 단계는 **명령 → 무엇이 생기나 → 확인 → 단축** 순서다.

### 1단계 — ① VM · ② 레지스트리 (podman)

```shell
# ① VM — 기존 머신이 있으면 그것을 켠다(이름은 podman machine list로 확인)
podman machine start <기존 머신>
# 머신이 하나도 없을 때만 만든다. kind의 podman provider는 rootful이 필요하다
podman machine init dagster-k8s --rootful --cpus 8 --memory 26702 --disk-size 93
podman machine start dagster-k8s

# ② 레지스트리 — 푸시한 이미지는 명명 볼륨에 남아 컨테이너를 지워도 보존된다
podman run -d --restart=always \
  -p 127.0.0.1:5001:5000 \
  -v kind-registry-data:/var/lib/registry \
  --name kind-registry docker.io/library/registry:2.8.3
```

- **생기는 것**: Linux VM 하나(컨테이너가 실제로 도는 곳)와 호스트 `127.0.0.1:5001`의 이미지 레지스트리.
  숫자는 [`scripts/k8s-env.sh`](../../scripts/k8s-env.sh)의 기본값이다.
- **확인**: `podman machine list`에서 `Currently running` · `podman ps --filter name=kind-registry`에서 `Up`.
- **단축**: `scripts/k8s-up.sh`. 스크립트는 분기 세 개를 더한다.
  - VM: 기존 머신이 있으면 새로 만들지 않고 그 머신을 쓴다. 실행 중이면 그대로, 중지된 머신이 하나뿐이면
    켜서 쓰고, 중지된 머신이 여럿이면 고르지 않고 멈춘다(먼저 `podman machine start <이름>`).
    재사용할 머신이 rootless면 켜기 전에 멈춘다. 머신이 하나도 없을 때만 `dagster-k8s`를 만든다.
    전용 머신을 강제하려면 `MANAGE_MACHINE=true`. 분기 테스트는 `bash scripts/tests/k8s-up-machine.sh`.
  - 레지스트리: 상태가 셋이다 — 실행 중이면 그대로, 중지면 `podman start kind-registry`, 없을 때만 `podman run`.
  - S3(`seaweedfs`)·kind 노드(`lakehouse-control-plane`): 중지면 `podman start`(S3 먼저), 없으면 만들지 않고
    스택 A apply를 안내한다(생성은 2단계 소유). VM이 재부팅되면 이 둘이 Exited로 남아 API가
    `connection refused`가 된다. restart 정책으로는 살아나지 않으므로(VM의 `podman-restart.service`가 꺼져 있다)
    **재부팅 뒤에도 `k8s-up.sh`를 다시 돌린다**. 파드 수렴에는 수 분이 걸린다.

### 2단계 — ③ 클러스터 · S3 (Terraform 스택 A)

스택 A는 클러스터와 함께 **오브젝트 스토리지(SeaweedFS) 컨테이너**도 만든다 — 컨테이너는 클러스터 밖에 서고
(파드는 엔드포인트와 자격증명으로만 닿는다), 「클러스터 다음에 S3를 kind 네트워크에 붙인다」는 순서는
의존 그래프가 지킨다. **메인 체크아웃에서만** apply한다 — 데이터 기본 경로 `seaweedfs/data`가 체크아웃마다 따로
생기므로 linked worktree에서 apply하면 precondition이 멈춘다.

**체크리스트** — `.env`의 `AWS_*`와 `ICEBERG_S3_*`는 같은 값이다(호스트 스크립트는 `AWS_*`를 읽는다).
일치를 검사하는 단계는 없고, 다르면 나열은 되는데 `load_table`이 `ACCESS_DENIED`로 죽는다.

```shell
# (a) S3 키 — .env 의 ICEBERG_S3_* 를 환경변수로만 넘긴다(값을 화면·히스토리에 남기지 않는다)
env_value() { grep -E "^$1=" .env | tail -n 1 | cut -d= -f2- | sed -E 's/[[:space:]]+#.*$//; s/[[:space:]]+$//; s/^"//; s/"$//'; }
export TF_VAR_s3_access_key="$(env_value ICEBERG_S3_ACCESS_KEY)"
export TF_VAR_s3_secret_key="$(env_value ICEBERG_S3_SECRET_KEY)"

# (b) docker 프로바이더가 붙을 podman 소켓 — 기본 머신이 아니면 inspect 뒤에 머신 이름을 붙인다
export TF_VAR_container_host="unix://$(podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}')"

# (c) 클러스터 + S3
terraform -chdir=terraform/cluster/kind init
terraform -chdir=terraform/cluster/kind plan
terraform -chdir=terraform/cluster/kind apply

export KUBECONFIG=~/.kube/lakehouse.config   # 스택 A가 쓴 클러스터 전용 kubeconfig — 이후 kubectl 전부가 쓴다
```

- `TF_VAR_*` 세 개는 기본값이 없다. 키가 비면 `validation`이 멈추고(빈 키로 띄우지 않는다), 소켓은 `unix://`로
  시작해야 한다. 이 셸에서 `destroy`할 때도 같은 셋이 필요하다.
- 위 `env_value`는 큰따옴표와 줄 끝 주석만 벗긴다 — 그래서 **키 값에 「공백+`#`」을 넣지 않는다**(잘려도 에러가
  없다). `.env` 파싱 규칙(작은따옴표 등)의 스크립트 간 정합은 Issue #177이 추적한다.
- **`plan`에서 읽을 것** — 새로 만드는 리소스는 6개다([`main.tf`](../../terraform/cluster/kind/main.tf)).

  | 리소스 | 하는 일 |
  | --- | --- |
  | `kind_cluster.this` | 노드 컨테이너 `lakehouse-control-plane` · 호스트 포트 매핑(80→8080, 443→8443) · kubeconfig 파일 |
  | `terraform_data.registry_certs` | 노드 containerd가 `localhost:5001`을 `kind-registry:5000`으로 보내게 한다 |
  | `terraform_data.registry_network` | 레지스트리 컨테이너를 kind 네트워크에 붙인다 |
  | `docker_image.seaweedfs` | `chrislusf/seaweedfs` 이미지(태그 고정). destroy해도 로컬 이미지는 남긴다 |
  | `docker_container.seaweedfs` | 컨테이너 `seaweedfs` — kind 별칭 `seaweedfs-ext`, 포트는 `127.0.0.1`에만(9333·8333·8888·9324), 데이터는 `seaweedfs/data` 바인드, `s3.json`은 컨테이너 내부로 주입 |
  | `terraform_data.seaweedfs_buckets` | 버킷 `warehouse`·`pg-backup`·`dagster-logs`를 만든다(생성만 — destroy 동작 없음) |

  `data.external.runtime`·`data.external.checkout`은 만들지 않고 읽기만 한다 — PATH에서 잡히는 런타임이
  `podman`인지, 지금 체크아웃이 linked worktree인지 보는 precondition의 입력이다.
  예전 구성(compose `seaweedfs` + `terraform_data.seaweedfs_network`)의 state에서 넘어오면
  `seaweedfs_network` **1개가 제거**로 나온다 — destroy 동작이 없는 리소스라 무해하다.
- **확인**:

  ```shell
  terraform -chdir=terraform/cluster/kind output   # kubeconfig_path · kube_context(kind-lakehouse)
  kubectl get nodes                                # lakehouse-control-plane  Ready
  kubectl get pods -A                              # kube-system · local-path-storage 파드
  podman inspect -f '{{.State.Health.Status}}' seaweedfs   # healthy
  ```

- **생기는 것(S3)**: S3 API `http://localhost:8333`(루프백만), 데이터 디렉터리 `seaweedfs/data`, 버킷 3개.
  호스트 스크립트·노트북은 `localhost:8333`으로, 다른 컨테이너는 `host.containers.internal:<게시 포트>`로 닿는다
  (이 이름은 podman 전제 — Docker Desktop은 `host.docker.internal`). 이 경로를 쓰던 compose 컨테이너
  (`host-dagster`)는 철거됐다(#337). **스택 A를 먼저 apply하는 것은 운영자 몫**이다.
- `kubectl`에 옵션을 붙이는 대신 `KUBECONFIG`를 export한다(zsh는 `$K` 형태의 명령 변수를 쪼개지 않는다).
- 포트 매핑은 **생성 시점에만** 정해진다. 포트를 바꾸려면 destroy → 새 `-var`로 apply.
- **클러스터를 다시 만들면 `seaweedfs` 컨테이너도 교체**된다(`replace_triggered_by` — 새 kind 네트워크에 별칭을
  다시 붙이기 위해서다). 데이터는 바인드라 그대로다.
- 키를 바꾸면 컨테이너 내부 `s3.json`이 바뀌어 `plan`에 컨테이너 교체로 나온다. Secret `lakehouse-creds`와
  `.env`도 같은 값으로 함께 바꾼다(3단계).

#### 스택 A가 `kind_cluster` 말고 하는 일 — 손으로 하기

`terraform_data` 3개는 `local-exec`로 호스트의 podman을 부르고, `docker_*`는 podman 소켓에 직접 붙는다.
그래서 이 층은 ①에 묶여 있다. `terraform_data`를 손으로 하면 다음과 같다.

```shell
# registry_certs
podman exec lakehouse-control-plane mkdir -p /etc/containerd/certs.d/localhost:5001
podman exec -i lakehouse-control-plane \
  sh -c "cat > '/etc/containerd/certs.d/localhost:5001/hosts.toml'" \
  < terraform/cluster/kind/registry/hosts.toml

# registry_network — 이미 연결돼 있으면 스택 A는 건너뛴다
podman network connect kind kind-registry

# seaweedfs_buckets — weed shell 은 실패해도 0으로 끝날 수 있어 목록으로 확인한다
for b in warehouse pg-backup dagster-logs; do
  podman exec seaweedfs sh -c "echo 's3.bucket.create -name $b' | weed shell -master localhost:9333 -filer localhost:8888"
done
podman exec seaweedfs sh -c "echo 's3.bucket.list' | weed shell -master localhost:9333 -filer localhost:8888"
```

- 컨테이너(`docker_container.seaweedfs`)의 손 경로는 두지 않는다 — 설정 전부가 `main.tf`의 한 블록에 있고
  `plan`에 그대로 드러난다. 손으로 띄우면 state가 모르는 컨테이너가 이름을 점유해 apply가 충돌한다.
- `registry_*`는 **클러스터가 새로 만들어질 때만** 다시 돈다(`registry_certs`는 `hosts.toml`이 바뀔 때도),
  `seaweedfs_buckets`는 컨테이너가 교체될 때 다시 돈다. 노드·컨테이너 안의 설정이 지워져도 Terraform state는
  그 사실을 모르므로 `plan`에 차이가 나오지 않는다.
- 런타임 precondition은 PATH의 런타임 이름만 본다. VM이 멈춰 있어도 통과하므로 `podman machine list`로 따로
  확인한다.

### 3단계 — Secret (kubectl)

카탈로그 Postgres(4단계 뒤 ArgoCD가 만든다)와 Spark·Flink 파드가 읽는 비밀값이다.
ArgoCD보다 먼저 두는 편이 깔끔하지만 늦어도 된다 — CNPG가 Secret이 생길 때까지 기다린다.

```shell
kubectl -n default create secret generic lakehouse-creds \
  --from-literal=s3-access-key='<ICEBERG_S3_ACCESS_KEY>' \
  --from-literal=s3-secret-key='<ICEBERG_S3_SECRET_KEY>'

kubectl -n default create secret generic catalog-pg-app --type=kubernetes.io/basic-auth \
  --from-literal=username=iceberg \
  --from-literal=password='<카탈로그 비밀번호>'
```

- `lakehouse-creds`의 값은 2단계 `TF_VAR_s3_*`와 **같은 키**다.
  다르면 파드는 뜨는데 `load_table`이 `ACCESS_DENIED`로 죽는다.
- `catalog-pg-app`의 `username`은 CNPG Cluster CR의 `owner`
  ([`catalog-postgres/templates/cluster.yaml`](../../gitops/charts/catalog-postgres/templates/cluster.yaml))와 같아야 한다.
- 이미 있으면 `create`는 실패한다. 값을 바꾸려면 지우고 다시 만들되, 회전은 Secret·DB 롤·`.env`·워크로드를
  한 벌로 한다([`conventions/k8s/cnpg.md`](../conventions/k8s/cnpg.md)).
- **Airflow Secret 8종**(ns `airflow` 7개 + `default/airflow-pg-app`)은 **손 경로가 없다** — 짝 규칙(한쪽만
  만들면 거부) 때문에 `scripts/k8s-secrets.sh`로만 만든다.
- **확인**: `kubectl get secret -n default`에 두 이름이 있고, `kubectl -n airflow get secret`에 Airflow 7개가 있다.
- **단축**: `./scripts/k8s-secrets.sh` — **이 단계도 단축을 권장한다**(값이 셸 히스토리에
  남지 않는다). 스크립트는 `.env`에서 S3 키를 읽고, 위 `owner` 일치를 먼저 검사하고, **없을 때만** 만든다(get‖create).
  `PHYSIONET_*`가 있으면 `physionet-creds`도 만든다.
  `CLUSTER_NAME`을 빼면 스크립트가 `KUBECONFIG`를 `~/.kube/lakehouse.config`로 **덮어써**
  ([`k8s-env.sh`](../../scripts/k8s-env.sh)) 컨텍스트 검사에서 멈춘다.

### 4단계 — ④ 플랫폼 (Terraform 스택 B)

```shell
terraform -chdir=terraform/platform init
terraform -chdir=terraform/platform plan
terraform -chdir=terraform/platform apply
```

- **`plan`에서 읽을 것** — `helm_release` 3개가 이 순서로 생긴다(각각 `wait = true`라 Ready까지 기다린다).

  | 리소스 | 네임스페이스 | 하는 일 |
  | --- | --- | --- |
  | `helm_release.ingress_nginx` | `ingress-nginx` | 호스트 8080/8443 → 클러스터 Ingress 입구 |
  | `helm_release.argo_cd` | `argocd` | ArgoCD 본체 |
  | `helm_release.appset` | `argocd` | ApplicationSet `apps` — `gitops/apps/*/config.yaml`마다 Application 하나를 만든다(앱 목록은 git 소유) |

- **확인**:

  ```shell
  helm list -A                                  # ingress-nginx · argo-cd · appset
  kubectl get pods -n ingress-nginx             # 전부 Running
  kubectl get pods -n argocd                    # 전부 Running
  kubectl get applicationset -n argocd          # apps
  ```

- 스택 B가 어느 클러스터에 붙을지는 위 두 `-var`(kubeconfig·context)가 정한다 — 스택 A의 `output`과 같은 값이다.
- 기능 브랜치를 클러스터에서 검증할 때만 `target_revision=<브랜치>`로 바꾸고, 그 전에 브랜치를 push한다.

### 5단계 — ⑤ 앱 수렴 (ArgoCD)

여기서부터는 명령을 치지 않는다. ApplicationSet이 만든 Application이 `gitops/charts/<app>`을 Git에서 읽어
클러스터에 적용한다.

```shell
kubectl get applications -n argocd                # 전부 Synced · Healthy
kubectl get pods -n cnpg-system                   # 앱마다 자기 네임스페이스에 파드가 뜬다
kubectl get clusters.postgresql.cnpg.io -n default  # catalog-postgres  (Secret 3단계가 있어야 진행)
kubectl get svc seaweedfs -n default              # ExternalName → seaweedfs-ext (2단계 스택 A의 별칭)
kubectl get pods -n airflow                       # 이미지 v0.2.0 발행 전에는 ImagePullBackOff

terraform -chdir=terraform/platform output -raw argocd_url
terraform -chdir=terraform/platform output -raw argocd_initial_admin_password_command
```

- **통과 기준**: Application 수 = `gitops/apps/*/config.yaml` 수, 전부 `Synced` · `Healthy`.
  apply 직후엔 몇 분 걸린다 — RollingSync가 `tier` `"0"` → `"1"` → `"2"` 순으로 sync하므로 뒤 tier는 앞 tier가
  Healthy가 된 뒤에 움직인다. 진행은 `kubectl get applicationset apps -n argocd -o yaml`의 `status.applicationStatus`.
- `Healthy`인데 `OutOfSync`가 남으면 `scripts/argocd-core.sh app diff <앱>`으로 필드를 확인한다
  ([`argocd-gitops.md`](../argocd-gitops.md) §5). `argocd ... --core`를 직접 부르면 전용 kubeconfig의
  기본 네임스페이스(`default`) 때문에 `configmap "argocd-cm" not found`로 죽는다 — 래퍼가 그것을 흡수한다.
- ⚠️ Airflow 이미지 `v0.2.0`이 레지스트리에 발행되기 전에는 `airflow` 파드가 `ImagePullBackOff`다(앱 결함이 아니다).

## 운영 — 바꾸기·되돌리기

올린 뒤의 변경은 **무엇을 바꾸느냐에 따라 반영 경로가 다르다**. 앱 이하는 git이, ArgoCD 자신은 Terraform이 소유한다
([`argocd-gitops.md`](../argocd-gitops.md) §3).

| 바꾸는 것 | 파일 | 반영 경로 |
| --- | --- | --- |
| 앱 추가 | `gitops/apps/<앱>/config.yaml` (+ umbrella면 `gitops/charts/<앱>/`) | PR 머지 → ApplicationSet이 생성 |
| 앱 차트·값 | `gitops/charts/<앱>/` 또는 upstream 앱의 `gitops/apps/<앱>/values.yaml` | PR 머지 → RollingSync가 sync |
| 앱 제거 | 설정 파일 삭제 | PR 머지 **+ Application 손 삭제**(`create-update`가 남긴다) |
| ArgoCD 설정·버전 | `terraform/platform/values/argocd.yaml.tftpl`·`argocd.tf` | `terraform apply`(스택 B) |
| ApplicationSet 템플릿 | `terraform/platform/charts/appset/` | `terraform apply`(스택 B) |

앱 추가·제거의 세부(스키마·tier·upstream)는 [`argocd-gitops.md`](../argocd-gitops.md) §3 「앱 추가·제거」.

### git 변경은 RollingSync가, drift는 사람이

생성된 Application은 **자동 sync가 꺼져 있다**(`spec.syncPolicy.automated.enabled: false` — RollingSync가 강제한다,
[`argocd-gitops.md`](../argocd-gitops.md) §5 「D5 개정 기록」). 그래서:

- **git 변경** — **ApplicationSet 컨트롤러가 sync를 건다**(실측 2회 — Trino 추가와 그 값 수정. `operationState`의
  `initiatedBy`가 `applicationset-controller`·`automated: true`). Application의 `enabled: false`와 무관하게 돈다.
  머지에서 sync까지 **수 분 걸린다** — 대부분이 repo 반영(reconcile 주기) 대기라,
  그 사이의 Synced는 **이전 revision 기준**이다. 판정은 `status.sync.revisions`에 머지 커밋이 보이는지로 한다.
- **라이브 drift**(손으로 바꾼 replicas·리소스) — **되돌려지지 않는다**(관문 ②에서 scale 0이 복원되지 않음을 확인).
  되돌리려면 손 sync한다:

  ```shell
  scripts/argocd-core.sh app diff <앱>              # 무엇이 다른가(종료코드 1=차이 있음)
  scripts/argocd-core.sh app sync <앱> --dry-run    # 무엇을 적용할지 미리 본다
  scripts/argocd-core.sh app sync <앱>              # 적용(prune 없음 — 지우기는 --prune 를 명시할 때만)
  ```

  UI(`argocd_url`)의 **SYNC** 버튼도 같은 동작이다. 실측(Trino): scale 0 → `diff` 종료코드 1 → 기다려도
  자동 복구 없음 → `app sync trino` → Synced·Healthy, Deployment는 재생성 없이 replicas만 복귀.
  손 sync의 `initiatedBy`는 비어 있다(core 모드) — 컨트롤러 sync와 이것으로 구분한다.

### 스택 B(Terraform) 바꾸기

1. **state 위치를 먼저 본다** — 로컬 백엔드라 state는 **apply를 돌린 트리**의
   `terraform/platform/terraform.tfstate`에 있다(ignored). worktree에서 apply하려면 루트 사본을
   **백업 → worktree로 복사 → 해시 대조**하고, 머지 뒤 worktree를
   지우기 **전에** 루트로 되돌린다(`git worktree remove`는 ignored 파일도 지운다). 되돌린 뒤 루트에서 `plan`이
   `No changes`인지로 연속성을 판정한다.
2. **plan을 파일로 남기고 그 plan만 apply한다** — `plan -out=<경로>`의 요약(`N to add, N to change, N to destroy`)을
   읽은 뒤 `apply <경로>`. 저장된 plan은 그 사이 **state가 바뀌면** 거부되지만(stale) 코드 변경은 검사하지 않으므로,
   plan과 apply 사이에 트리를 건드리지 않는다. plan 파일은 apply 직후 지운다.
3. **apply 뒤** — ArgoCD 파드가 재기동되면(`configs.params` 변경은 `checksum/cmd-params`로 재기동을 부른다)
   ApplicationSet 컨트롤러가 다시 reconcile할 때까지 Application 라벨·상태가 늦게 따라온다.
   `status.applicationStatus`가 채워진 뒤에 판정한다.
4. 비가역이므로 실행 전 [risk.md](../risk.md) §4 게이트(reviewer 체크리스트 + 사용자 승인)를 거친다.

### 되돌리기

- **앱 변경** — 되돌리는 커밋(revert)을 머지한다. `scripts/argocd-core.sh app sync <앱>`은
  **git의 현재 상태**로만 맞추므로 급해도 revert가 먼저다.
- **스택 B** — **apply 뒤 state + 이전 코드로 다시 `apply`** 한다. apply 전 state 백업은 state가 손상됐을 때만 쓴다
  (`helm rollback`은 state와 어긋나므로 쓰지 않는다).
  ⚠️ ApplicationSet 템플릿을 `applicationsSync: create-update` 이전으로 되돌리면 기본값 `sync`(삭제 포함)가 돌아와,
  그 사이 `gitops/apps/`에 추가된 앱의 Application이 지워진다(하위 리소스는 finalizer가 없어 남는다).

## 내리기

위에서부터 거꾸로 내린다. Terraform이 만든 것은 **`destroy`로 먼저** 내린다 — `kind delete cluster`로 지우면
Terraform state가 남아 다음 `apply`가 꼬인다.

```shell
# ④ → ③ (Secret은 클러스터와 함께 사라진다). 스택 A destroy에도 2단계의 TF_VAR_* 세 개가 필요하다
terraform -chdir=terraform/platform destroy
terraform -chdir=terraform/cluster/kind destroy

# ② 레지스트리 — 컨테이너만 지운다. 볼륨 kind-registry-data(푸시한 이미지)는 남는다
podman rm -f kind-registry

# ① VM — 필요할 때만. <머신>은 지금 실행 중인 머신(podman machine list)
podman machine stop <머신>
podman volume rm -f kind-registry-data        # 삭제까지 할 때만 — 푸시한 이미지가 사라진다
podman machine rm -f <머신>                   #   〃 VM 안의 데이터가 모두 사라진다
```

- 스택 A destroy는 컨테이너 `seaweedfs`도 지운다. **destroy해도 `seaweedfs/data`는 남는다** — 바인드 마운트라
  컨테이너 밖에 있고, 버킷도 그 안에 있다. 다음 apply가 같은 디렉터리를 다시 마운트해 기존 객체가 그대로 보인다.
- `<머신>`은 ①에서 기존 머신을 재사용했다면 `dagster-k8s`가 아니다.
- **단축**: Terraform destroy 뒤 `scripts/k8s-down.sh`.

  | 명령 | 하는 일 |
  | --- | --- |
  | `scripts/k8s-down.sh` | kind 클러스터가 남아 있으면 삭제 + 레지스트리 컨테이너 삭제 |
  | `STOP_MACHINE=true scripts/k8s-down.sh` | + VM 중지 |
  | `REMOVE_MACHINE=true scripts/k8s-down.sh` | + 레지스트리 볼륨·VM 삭제(데이터 소멸) |

  대상 머신은 실행 중인 머신이고(`MANAGE_MACHINE=true`면 `MACHINE_NAME`), 실행 중인 대상이 없으면
  **아무것도 지우지 않고** 실패한다.
- tfstate는 `terraform/*/terraform.tfstate`에 생긴다. 그래서 Terraform은 **저장소 루트에서만** 실행한다
  ([`conventions/terraform.md`](../conventions/terraform.md) §4).
- 스택 A는 linked worktree에서 apply하면 precondition이 멈춘다(2단계). 스택 B를 worktree에서 apply했다면
  그 worktree를 지우기 전에 state를 루트로 옮기고,
  **apply 때와 같은 `-var`로** `plan`해 `No changes.`를 확인한다. `-var`를 빼면 기본값과 비교돼 교체가 나온다.

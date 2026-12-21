# Docker (아키텍처 · 프로젝트 관점)

## 이 프로젝트에서의 역할

컨테이너 이미지 빌드 — Airflow·Spark·Flink·Kafka Connect 러너 이미지를 굽는다(compose는 철거).

## 어떻게 도나

- Dockerfile은 넷이다: `images/airflow/Dockerfile`, `k8s/spark/Dockerfile.spark-runner`,
  `k8s/flink/Dockerfile.flink-runner`, `k8s/kafka/Dockerfile.connect-runner`. 런타임은 Podman이다.
- 러너 이미지는 로컬 레지스트리 `localhost:5001`에 push하고, Airflow 이미지는 CI(`airflow-image.yml`)가 발행한다.
- 클러스터 밖 컨테이너는 SeaweedFS 하나이고 Terraform 스택 A(`docker_container.seaweedfs`)가 소유한다.

## 개요

Docker는 **OS 수준 가상화(컨테이너)** 로 앱과 의존성을 이미지로 패키징해 어디서나 재현 가능하게
실행한다. 이 저장소에서 실행 주체는 컨테이너 런타임이 아니라 Kubernetes(kind)다 — 이미지는 파드로 뜬다.

## 왜 이걸 골랐나 — ✅ 채택(이미지 빌드)

- **역할**: 엔진·오케스트레이터 이미지를 재현 가능하게 굽는다. 이미지 태그는 고정한다(`latest` 금지).
- **compose는 철거했다(#337)**: 마지막 용도는 호스트 Dagster(webserver·daemon)와 그 메타 Postgres였다.
  Dagster를 지우면서 `compose.yml`도 지웠다. 마지막 판본은
  [커밋 `ea3aee9`의 `compose.yml`](https://github.com/Melting-Face/pipeline-study/blob/ea3aee9/compose.yml).
- **K8s 대비**: 단일 호스트 다중 컨테이너 선언이 필요한 서비스가 더는 없다. 이행 기준은 [k8s.md](k8s.md).
- **구성 규칙**: [conventions/docker.md](../conventions/docker.md).

## 운영 메모

- 리소스 상한은 파드 `resources`로 선언한다. 수치는 [resource-sizing.md](../resource-sizing.md).
- 비밀정보는 이미지에 굽지 않는다 — Secret 참조([security.md](../security.md)).

## 참고

- Dockerfile 레퍼런스: https://docs.docker.com/reference/dockerfile/
- Docker Compose 파일 레퍼런스(철거 전 사용): https://docs.docker.com/reference/compose-file/

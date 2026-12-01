# Week 11 - Kubernetes ConfigMap, Secret 및 Probe

## 개요

이번 주 실습에서는 Kubernetes의 ConfigMap과 Secret을 사용하여 애플리케이션 설정 및 비밀번호를 관리하고, Readiness Probe와 Liveness Probe를 통해 컨테이너의 상태를 확인하는 방법을 실습하였다.

실습은 Minikube 환경에서 Guestbook 애플리케이션을 사용하여 진행하였다.

## 1. ConfigMap

ConfigMap을 사용하여 컨테이너 이미지와 애플리케이션 설정을 분리하였다.

다음 환경 변수를 ConfigMap에 설정하였다.

- APP_TITLE
- THEME_COLOR
- REDIS_HOST
- REDIS_PORT

ConfigMap의 APP_TITLE과 THEME_COLOR 값을 변경한 후 Deployment를 재시작하여 변경된 설정을 적용하였다.

## 2. Secret

Redis 비밀번호를 저장하기 위해 Kubernetes Secret을 생성하였다.

Secret에 저장된 값을 Base64로 디코딩하여 확인하였다.

    kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d

Base64는 인코딩 방식이며 암호화가 아니다. 따라서 Base64만으로 민감한 정보를 안전하게 보호할 수 없다.

## 3. Readiness Probe

Readiness Probe는 애플리케이션이 트래픽을 받을 준비가 되었는지 확인한다.

- Endpoint: /readyz
- Port: 5000

Redis에 연결할 수 없는 상황에서 Readiness Probe가 HTTP 503을 반환하였다. 이때 Pod는 실행 중이지만 Ready 상태가 되지 않았다 (0/1).

Redis가 정상적으로 연결된 후 Deployment를 재시작하였고, 모든 Guestbook Pod가 Readiness Probe를 통과하여 Ready 상태가 되었다 (1/1).

## 4. Liveness Probe

Liveness Probe는 애플리케이션이 정상적으로 실행되고 있는지 확인한다.

- Endpoint: /healthz
- Port: 5000

Liveness Probe 실패를 테스트하기 위해 Endpoint를 임시로 /wrong-healthz로 변경하였다.

해당 Endpoint는 HTTP 404를 반환하였으며, Kubernetes가 컨테이너를 재시작하였다. 이로 인해 Pod의 Restart Count가 증가하였다.

이후 올바른 설정으로 복구하여 Deployment를 다시 적용하였고, 모든 Guestbook Pod가 정상적으로 1/1 Running 상태가 되었다.

## 5. ConfigMap 변경 실습

ConfigMap의 값을 다음과 같이 변경하였다.

- APP_TITLE: DevOps Week 11 - ConfigMap Test
- THEME_COLOR: #7C3AED

ConfigMap을 적용하고 Deployment를 재시작한 후, Guestbook 웹 애플리케이션에서 변경된 제목과 보라색 테마를 확인하였다.

또한 애플리케이션 화면에서 Redis 연결 상태를 확인하였다.

## 6. 문제 해결 방법

문제가 발생했을 때 다음 세 가지 명령어를 순서대로 사용하여 확인하였다.

1. kubectl get pods - Pod의 현재 상태 확인
2. kubectl describe pod <pod-name> - Pod 이벤트, Probe 및 설정 확인
3. kubectl logs <pod-name> - 애플리케이션 로그 및 오류 확인

이 과정을 통해 애플리케이션 설정, 의존성 및 Kubernetes Health Check와 관련된 문제를 확인하고 해결할 수 있었다.

## Screenshots

- readiness-failure.png
- guestbook-redis-ready.png
- liveness-failure.png
- liveness-recovery.png
- configmap-change.png
- secret-decode.png

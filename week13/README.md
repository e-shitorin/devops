# Week 13 - GitOps와 Argo CD

## 개요

이번 주 실습에서는 GitOps 방식으로 Kubernetes 애플리케이션을 관리하기 위해 Argo CD를 설치하고 구성하였다.

Git 저장소의 변경 사항을 Kubernetes 클러스터에 자동으로 동기화하고, Self-Heal 및 Prune 기능을 확인하였다.

실습은 Minikube 환경에서 Guestbook 애플리케이션을 사용하여 진행하였다.

## 학습 목표

- Argo CD 설치 및 구성
- Git 저장소를 기반으로 Kubernetes Application 등록
- GitOps 자동 동기화 확인
- Git 변경 사항을 Pull Request를 통해 적용
- Self-Heal 기능 확인
- Git을 통한 Rollback 실습
- Prune 기능을 통한 리소스 자동 생성 및 삭제 확인

## 구현 내용

### 1. Argo CD 설치 및 Application 등록

Argo CD를 Kubernetes 클러스터에 설치하고 Guestbook Application을 등록하였다.

Application은 GitHub 저장소의 `main` 브랜치와 `guestbook/k8s` 경로를 참조하도록 구성하였다.

자동 동기화 정책을 설정하였다.

- Automated Sync
- Self-Heal
- Prune

### 2. GitOps를 통한 Replica 변경

Git 저장소의 Deployment 설정을 변경하였다.

- 기존 Replica: 5
- 변경 Replica: 4

변경 사항을 Pull Request로 생성하고 Merge하였다.

Argo CD가 Git 저장소의 변경 사항을 감지하여 Kubernetes Deployment에 자동으로 적용하는 것을 확인하였다.

### 3. Self-Heal 확인

Kubernetes에서 Deployment의 Replica 수를 수동으로 변경하였다.

Argo CD는 Git에 정의된 원하는 상태와 실제 클러스터 상태의 차이를 감지하고, Git에 정의된 Replica 수인 4개로 복구하였다.

이를 통해 Self-Heal 기능이 정상적으로 동작하는 것을 확인하였다.

### 4. Rollback

Git에서 이전 설정으로 복구하기 위해 Rollback을 수행하였다.

1. Rollback 브랜치 생성
2. 이전 Merge Commit Revert
3. Pull Request 생성
4. Pull Request Merge

Rollback 이후 Argo CD가 변경 사항을 동기화하여 Deployment의 Replica 수를 5개로 복구하였다.

### 5. Prune - ConfigMap 생성

Git 저장소에 `hello.yaml` ConfigMap을 추가하였다.

Pull Request를 생성하고 Merge한 후 Argo CD를 통해 ConfigMap이 Kubernetes에 생성되는 것을 확인하였다.

### 6. Prune - ConfigMap 삭제

Git 저장소에서 `hello.yaml` 파일을 삭제하고 Pull Request를 통해 Merge하였다.

Argo CD가 Git 저장소에서 제거된 ConfigMap을 Kubernetes에서도 자동으로 삭제하는 것을 확인하였다.

이를 통해 `prune: true` 기능이 정상적으로 동작함을 확인하였다.

## 결과

- Argo CD를 사용하여 Git 기반 Kubernetes 애플리케이션 관리
- Git 변경 사항의 자동 동기화 확인
- Self-Heal을 통한 실제 클러스터 상태 복구 확인
- Git Revert 및 Pull Request를 통한 Rollback 수행
- Prune 기능을 통한 ConfigMap 자동 생성 및 삭제 확인
- GitOps 기반의 선언적 Kubernetes 리소스 관리 실습 완료

## 스크린샷

### 1. Argo CD Application 등록

![Application PR Merged](screenshots/argocd_application_pr_merged.png)

![Guestbook Synced](screenshots/argocd_guestbook_synced.png)

### 2. GitOps Replica 변경

![Scale Four PR Merged](screenshots/scale_four_pr_merged.png)

![Replica Four Applied](screenshots/gitops_scale_four_applied.png)

### 3. Self-Heal

![Self Heal](screenshots/gitops_self_heal_four.png)

### 4. Rollback

![Rollback PR Merged](screenshots/rollback_scale_pr_merged.png)

### 5. Prune - ConfigMap 생성

![ConfigMap PR Merged](screenshots/prune_configmap_pr_merged.png)

![ConfigMap PR Merged 2](screenshots/prune_configmap_pr_merged2.png)

### 6. Prune - ConfigMap 삭제

![ConfigMap Deleted](screenshots/prune_configmap_deleted.png)

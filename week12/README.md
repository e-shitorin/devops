# Week 12: GitHub Actions CI/CD

## 학습 목표
- GitHub Actions를 이용한 CI/CD 파이프라인 구성
- 자동 코드 검사(Lint) 및 테스트 실행
- Docker 이미지 빌드 및 배포 자동화
- CI 실패 및 복구 과정 확인 (Red X → Green Check)
- main 브랜치 보호 규칙 설정

## 구현 내용
- `.github/workflows/build.yml` 워크플로우 파일 생성
- Pull Request 및 main 브랜치 push 시 GitHub Actions 실행 설정
- Ruff를 이용한 코드 검사 설정
- Python 단위 테스트 실행 설정
- Docker 이미지 빌드 및 GitHub Container Registry(GHCR) 푸시 설정
- Pull Request 및 CI 성공을 요구하는 브랜치 보호 규칙 설정

## CI 실패 테스트
1. `feature/ci-errors` 브랜치 생성
2. `guestbook/app.py`에 의도적인 문법 오류 추가
3. Pull Request #15 생성
4. GitHub Actions 실행 실패 (Red X) 확인
5. 필수 CI 검사 실패로 Merge가 차단되는 것을 확인
6. 의도적으로 추가한 오류를 Revert하여 수정
7. GitHub Actions 실행 성공 (Green Check) 확인
8. Pull Request #15를 main 브랜치에 Merge

## 결과
- GitHub Actions CI 워크플로우 정상 실행 확인
- 코드 검사 및 단위 테스트 통과
- Docker 이미지 빌드 워크플로우 구성
- 필수 상태 검사(Required Status Checks) 확인
- Red X → Green Check 과정 확인
- Pull Request 및 CI 검사를 통한 main 브랜치 보호 설정

## 스크린샷

### 1. 로컬 테스트 성공
![Tests Passed](screenshots/01_tests_passed.png)

### 2. Pull Request 생성
![Pull Request](screenshots/02_pull_request_created.png)

### 3. Main 브랜치 보호 설정
![Branch Protection](screenshots/03_branch_protection.png)

### 4. CI 실패 (Red X)
![Red X](screenshots/04_red_x.png)

### 5. CI 성공 (Green Check)
![Green Check](screenshots/05_green_check.png)

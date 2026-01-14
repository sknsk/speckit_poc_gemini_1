# Quickstart: 롯데손해보험 그룹웨어 시스템

## 1. 개요

이 문서는 롯데손해보험 그룹웨어 시스템의 로컬 개발 환경을 빠르게 설정하는 방법을 안내합니다.

## 2. 전제 조건 (Prerequisites)

- Java 17 or higher
- Node.js 18 or higher
- Docker and Docker Compose
- Git

## 3. 백엔드 실행 (Backend)

```bash
# 1. 데이터베이스 실행
cd backend
docker-compose up -d

# 2. 백엔드 애플리케이션 실행
./gradlew bootRun
```

백엔드 서버는 `http://localhost:8080` 에서 실행됩니다.

## 4. 프론트엔드 실행 (Frontend)

```bash
# 1. 종속성 설치
cd frontend
npm install

# 2. 프론트엔드 개발 서버 실행
npm run dev
```

프론트엔드 개발 서버는 `http://localhost:3000` 에서 실행됩니다.

## 5. API 문서 확인

API 문서는 백엔드 서버 실행 후 `http://localhost:8080/swagger-ui.html` 에서 확인할 수 있습니다.
초기 API 명세는 `specs/001-lotte-groupware-rfp/contracts/openapi.yaml` 파일을 참고하십시오.

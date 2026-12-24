# Backend - Week 01

> Python 개발 환경 구축 및 FastAPI 프로젝트 초기화

## 1. 개발 목표

- Python 기반 백엔드 개발 환경 구축
- FastAPI 프로젝트 초기화
- 프로젝트 디렉터리 구조 설계
- 백엔드 서버 정상 동작 확인

## 2. 개발 환경

| 구분 | 사용 기술 |
| --- | --- |
| Language | Python 3.12 |
| Framework | FastAPI |
| ASGI Server | Uvicorn |
| Virtual Environment | venv |
| IDE | Visual Studio Code |
| Version Control | Git / GitHub |
| API Documentation | Swagger UI |

## 3. 작업 완료 사항

- [x] Python 개발 환경 구축
- [x] Python 가상환경(.venv) 생성
- [x] VS Code Python 인터프리터 설정
- [x] FastAPI 및 Uvicorn 설치
- [x] requirements.txt 생성
- [x] 프로젝트 디렉터리 구조 설계
- [x] FastAPI 프로젝트 초기화
- [x] main.py 작성
- [x] 기본 API 구현
- [x] Uvicorn 서버 실행 테스트
- [x] Swagger UI 동작 확인
- [x] .gitignore 작성
- [x] README.md 작성

## 4. 프로젝트 구조

backend/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── routers/ -> API 경로
│   ├── schemas/ -> 데이터 검증
│   ├── services/ -> 핵심 처리 로직
│   └── core/ -> 환경 설정
├── tests/ -> 테스트 코드
├── .venv/
├── .gitignore
├── requirements.txt
└── README.md

## 5. 테스트 결과

| 테스트 항목 | 결과 |
| --- | --- |
| Python 가상환경 활성화 | PASS |
| FastAPI 라이브러리 실행 | PASS |
| Uvicorn 서버 실행 | PASS |
| 기본 GET 요청 및 응답 | PASS |
| Swagger UI 접속 | PASS |

## 6. 개발 성과

Python 가상환경을 기반으로 독립적인 백엔드 개발 환경을
구축하였으며, FastAPI 프로젝트 초기화를 완료하였다.

기본 API 구현과 서버 실행 테스트를 통해 HTTP 요청 및
JSON 응답 처리를 확인하였다.

향후 허니팟 로그 수집, 데이터베이스 연동 및 프론트엔드
API 연동을 위한 기본 개발 환경을 구축하였다.

## 7. 다음 주 개발 계획

- [ ] REST API 구조 설계
- [ ] 허니팟 로그 데이터 형식 정의
- [ ] Pydantic 데이터 검증 학습
- [ ] 허니팟 로그 수신 API 개발
- [ ] API 라우터 분리
- [ ] 테스트 데이터 기반 API 검증

---

**Development Status: Completed**
**Week: 01 / 10**
**Part: Backend**
![유도영 · 백엔드 개발자](assets/profile.svg)

# 유도영 | Backend Developer

Python과 FastAPI를 중심으로 웹 서비스를 개발하고 있습니다.  
팀 프로젝트를 통해 **외부 API 연동, 데이터베이스 기반 CRUD, 사용자 권한 처리, 데이터 조회 및 검색**을 경험했습니다. 오류가 발생하면 로그와 출력값을 먼저 확인하고 데이터의 흐름을 따라 원인을 찾으려고 노력합니다.

[GitHub 프로필](https://github.com/doyoung1011) · [학습 기록](https://github.com/doyoung1011/Humancenter)

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

| 영역 | 프로젝트에서 사용한 기술 |
| --- | --- |
| Backend | Python, FastAPI, REST API |
| Database & Search | MariaDB, SQL, SQLModel, SQLAlchemy, Elasticsearch |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| API & Tools | OpenAI API, ALIO API, Git, GitHub, DBeaver, Swagger UI |

## Team Projects

| 구분 | 프로젝트 | 개발 기간 | 인원 | 개인 역할 |
| --- | --- | --- | --- | --- |
| 3차 | [FLOWER](#3차-프로젝트--flower) | 2026.11.16 ~ 2026.12.17 | 4명 | 커뮤니티 백엔드 · AI 고객센터 |
| 2차 | [CRuDeR](#2차-프로젝트--cruder) | 2026.09.28 ~ 2026.10.21 | 4명 | 팀장 · 백엔드 개발 |

---

## 3차 프로젝트 — FLOWER

**AI Agent 기반 여행 추천 및 일정 관리 서비스**

사용자 맞춤 여행 추천, 일정 관리, 여행 커뮤니티를 제공하는 팀 웹 서비스입니다.

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2026.11.16 ~ 2026.12.17 |
| 개발 인원 | 4명 |
| 담당 기능 | 자유게시판, 여행 계획 공유, 여행 후기, AI 고객센터 |
| 주요 기술 | Python, FastAPI, MariaDB, SQLAlchemy, Jinja2, JavaScript, OpenAI API |

[개인 프로젝트 저장소 ↗](https://github.com/doyoung1011/Flower_team_dy) · [게시판 라우터 코드 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/work/%EB%8F%84%EC%98%81/router/board_router.py)

### 내가 수행한 업무

| 담당 영역 | 주요 구현 |
| --- | --- |
| 자유게시판 | CRUD, 검색·정렬·페이지네이션, 작성자 권한, 첨부파일, 임시저장 |
| 여행 계획 공유 | 저장된 여행 계획 연동, 일정 조회, 게시글 CRUD 및 태그 |
| 여행 후기 | 완료된 여행 계획 조회, 후기와 일정 연동, 게시글 CRUD |
| 공통 커뮤니티 | 댓글·대댓글, 북마크, 추천·비추천, 신고 기능 |
| AI 고객센터 | DB 기반 FAQ 조회 및 OpenAI API 상담 기능 |

### 핵심 구현 및 문제 해결

**공통 게시글 테이블로 세 게시판 구분**

`board_posts.board_type`의 FREE, PLAN, REVIEW 값을 기준으로 게시판을 구분했습니다. 공개 여부와 검색 조건을 목록 조회에 반영하고 COUNT 쿼리로 페이지 수를 계산했습니다.

[목록 조회 코드 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/work/%EB%8F%84%EC%98%81/router/board_router.py#L30-L121)

**여행 후기와 일정 데이터 연동**

후기에서 날짜별 방문 장소를 표시하려면 여러 테이블에 분산된 데이터가 필요했습니다. ERD와 외래키를 확인하고 여행 계획 식별자 `plan_code`를 기준으로 JOIN문을 구성해 방문 일정·장소 정보를 화면에 전달했습니다.

```text
게시글 (plan_code)
    └─ 여행 계획
        └─ 세부 일정
            └─ 방문 장소 → Jinja2 화면
```

[일정 조회 코드 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/work/%EB%8F%84%EC%98%81/router/board_router.py#L3889-L4062)

**여행 계획 공유 시 후기 조회 조건 수정**

계획과 후기가 같은 테이블에 저장되므로 작성자와 일정이 같아도 게시판 유형을 구분해야 합니다. 계획 공유 함수에서 잘못 지정된 조회 조건을 다음과 같이 수정했습니다.

```diff
- WHERE board_type = 'REVIEW'
+ WHERE board_type = 'PLAN'
  AND bp.plan_code = :plan_code
  AND bp.user_code = :user_code
```

[수정 커밋 ↗](https://github.com/doyoung1011/Flower_team_dy/commit/655af481bddcc22da349153fcacc68fe7d0f4f37)

**댓글·대댓글 계층 조회 및 삭제**

부모 댓글 식별자와 재귀 CTE를 활용해 댓글을 계층적으로 조회했습니다. 답글이 있는 원댓글은 본문을 삭제 안내 문구로 변경하고, 답글이 없는 댓글은 행을 삭제하도록 처리했습니다.

[계층 조회 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/work/%EB%8F%84%EC%98%81/router/board_router.py#L205-L255) · [삭제 구현 커밋 ↗](https://github.com/doyoung1011/Flower_team_dy/commit/6867b49a8befb291a963c6fc83a710e3fdb4d2ac)

**추천·비추천 상태 처리**

| 기존 상태 | 사용자 동작 | DB 처리 |
| --- | --- | --- |
| 반응 없음 | 추천 또는 비추천 | INSERT |
| 동일한 반응 | 재선택 | DELETE |
| 반대 반응 | 선택 변경 | UPDATE |

사용자별 반응 이력과 게시글의 집계 값을 함께 변경하도록 구현했습니다.

[추천 처리 코드 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/work/%EB%8F%84%EC%98%81/router/board_router.py#L3302-L3494)

---

## 2차 프로젝트 — CRuDeR

**취업 할래말래 | 공공기관 채용 정보 제공 웹 서비스**

ALIO 공공데이터 API를 활용해 채용공고를 수집하고 공고 조회와 검색 기능을 제공하는 팀 웹 서비스입니다.

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2026.09.28 ~ 2026.10.21 |
| 개발 인원 | 4명 |
| 담당 역할 | 팀장 · 백엔드 개발 |
| 주요 기술 | Python, FastAPI, MariaDB, Elasticsearch, Jinja2, JavaScript |

[개인 저장소 ↗](https://github.com/doyoung1011/cruder) · [팀 프로젝트 원본 ↗](https://github.com/mikuchan1004/cruder)

### 내가 수행한 업무

- 프로젝트 주제 제안, 팀원별 역할 분담 및 일정 조율
- 기존 설계안을 참고한 ERD 및 DTO 작성·수정 참여
- 로그인, 회원가입, 메인 페이지 구현
- 채용공고 목록 조회, 검색 및 페이지네이션 구현
- 팀원과 함께 ALIO API 연동 및 공고 데이터 저장·조회 구현
- Elasticsearch 인덱스 및 검색용 임베딩 데이터 저장

### 핵심 구현 및 문제 해결

**외부 API 데이터가 웹 화면에 전달되는 흐름 구현**

ALIO에서 받은 공고 데이터를 서비스에서 어떻게 활용할지 고민했습니다. Swagger UI에서 API 응답과 수집 결과를 확인했고, 진행 중인 공고 데이터를 MariaDB에 저장해 웹 페이지에서 조회하도록 구성했습니다. 검색을 위한 임베딩 데이터는 Elasticsearch에 저장하는 방식으로 구분했습니다.

```text
ALIO 공공데이터 API
        │
        ▼
FastAPI · 공고 데이터 가공
        ├── MariaDB ────────── 웹 목록 조회
        └── Elasticsearch ─── 검색용 임베딩 저장
```

[회원 인증 코드 ↗](https://github.com/doyoung1011/cruder/blob/main/router/auth_router.py) · [공고 조회 코드 ↗](https://github.com/doyoung1011/cruder/blob/main/router/jobs_router.py) · [임베딩 코드 (팀 원본) ↗](https://github.com/mikuchan1004/cruder/blob/main/router/GPT_embedding.py)

---

## Education & Learning

- 남서울대학교 컴퓨터소프트웨어학과 졸업
- 휴먼교육센터 국비지원 개발 교육과정 | 2026.06.22 ~ 2026.12.22 (6개월)
- [Humancenter](https://github.com/doyoung1011/Humancenter) — Python, FastAPI, SQL, JavaScript 및 교육과정 실습 기록

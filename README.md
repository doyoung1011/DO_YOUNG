![유도영 · 백엔드 개발자](assets/profile.svg)

# 유도영 · 백엔드 개발자

사용자의 행동이 데이터베이스에 어떻게 기록되고, 다음 화면에 어떤 결과로 돌아오는지에 관심이 많습니다. Python과 FastAPI로 여행 커뮤니티를 만들며 일정 공유부터 댓글과 추천까지 구현했습니다.

**[FLOWER 프로젝트](https://github.com/doyoung1011/Flower_team_dy)**　·　[백엔드 코드](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py)　·　[GitHub 프로필](https://github.com/doyoung1011)

## 🌺 FLOWER · 여행 계획에서 후기까지

**4인 팀 프로젝트**　/　AI 여행 추천 및 일정 관리 서비스　/　**커뮤니티 백엔드 담당**

여행을 마친 사용자가 후기를 쓸 때, 이미 저장한 방문 장소를 다시 입력해야 할까요? FLOWER에서는 **완료한 일정을 선택하면 방문 장소가 후기의 해시태그로 이어지도록** 구현했습니다.

### 여행 일정이 후기가 되는 과정

| 단계 | 백엔드에서 처리한 일 |
| :--- | :--- |
| **01　일정 선택** | 로그인한 사용자가 여행을 마친 일정만 조회해 [후기 작성 화면](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py#L2427-L2524)에 전달했습니다. |
| **02　후기 등록** | 선택한 일정의 방문 장소를 조회하고 장소명을 해시태그로 만들어 [후기 본문에 반영했습니다](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py#L2525-L2722). |
| **03　일정 확인** | 독자가 후기에서 여행 경로를 살펴볼 수 있도록 [일정 상세 조회 기능](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py#L3889)을 구현했습니다. |

### 직접 구현한 백엔드 로직

**추천 버튼을 두 번 누르면 어떻게 될까?**  
사용자별 반응 이력을 조회해 처음 누르면 추가하고, 같은 버튼을 다시 누르면 취소하고, 반대 버튼을 누르면 기존 선택을 변경했습니다. 각 경우에 맞춰 게시글의 추천·비추천 수도 함께 조정했습니다. [반응 처리 코드 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py#L3302-L3696)

**댓글과 답글을 어떻게 묶어 보여줄까?**  
부모 댓글 ID로 답글 관계를 기록하고, SQL의 재귀 CTE로 원댓글에서 답글까지 따라가며 조회했습니다. [댓글 조회 SQL ↗](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py#L2160-L2200)

**세 게시판에서 공통으로 쓰는 데이터는 어떻게 관리할까?**  
자유게시판, 여행 계획, 여행 후기를 하나의 `board_posts` 테이블에 저장했습니다. `board_type`으로 게시판을 구분하고, 목록 조회에는 공개 범위와 검색 조건, 페이지네이션을 적용했습니다. [게시글 조회 코드 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py#L30-L121)

## 사용 기술

| 분야 | 프로젝트에서 사용한 기술 |
| --- | --- |
| API 개발 | Python · FastAPI |
| 데이터 저장과 조회 | MariaDB · SQL · SQLAlchemy · SQLModel |
| 화면 연동 | Jinja2 · JavaScript · HTML · CSS |
| 협업 | Git · GitHub |

[**FLOWER에서 맡은 기능과 구현 과정 더 보기 →**](https://github.com/doyoung1011/Flower_team_dy#readme)

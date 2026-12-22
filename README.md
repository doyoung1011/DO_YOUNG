![유도영 · 백엔드 개발자](assets/profile.svg)

# 유도영 · 백엔드 개발자

**여행 계획을 공유할 때 후기 게시글을 잘못 조회하던 SQL을 수정했습니다.** 또 여행 후기에서는 원댓글을 삭제해도 다른 사람이 남긴 답글이 제자리에 남도록 삭제 방식을 설계했습니다.

두 문제 모두 여러 사용자가 같은 데이터를 읽고 쓰는 여행 커뮤니티에서 만났습니다. 어떤 데이터를 조회해야 하는지, 삭제 후에도 어떤 관계가 남아야 하는지를 기준으로 코드를 작성했습니다.

## 🌺 FLOWER · AI 여행 추천 및 일정 관리 서비스

4인 팀에서 **커뮤니티 백엔드**를 맡아 자유게시판, 여행 계획 공유, 여행 후기를 개발했습니다.

[프로젝트 소개](https://github.com/doyoung1011/Flower_team_dy#readme)　·　[게시판 백엔드 코드](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py)　·　[GitHub 프로필](https://github.com/doyoung1011)

### 01　트러블슈팅 · 여행 계획을 공유할 때 왜 후기 글을 조회했을까?

**여행 계획 등록 함수의 조회 조건을 `REVIEW`에서 `PLAN`으로 바꿔, 일정 정보를 가져올 때 계획 공유 글만 참조하도록 수정했습니다.**

여행 계획과 후기는 같은 `board_posts` 테이블에 저장됩니다. 한 사용자가 같은 여행에 대해 계획과 후기를 모두 쓸 수 있어, 작성자와 여행 일정이 일치해도 글의 종류는 다를 수 있습니다.

`plan_share()`에서 게시글과 여행 일정표를 연결하는 SQL을 확인해 보니, 게시판 유형이 후기로 지정돼 있었습니다. 이 조건에서는 해당 일정에 계획 글만 있으면 조회 결과가 비고, 후기까지 있으면 후기 글이 선택됩니다.

```diff
- WHERE board_type = 'REVIEW'
+ WHERE board_type = 'PLAN'
  AND bp.plan_code = :plan_code
  AND bp.user_code = :user_code
```

이 사례에서 중요한 테스트 조건은 **같은 사용자가 같은 일정으로 두 종류의 글을 모두 작성한 경우**입니다. 조회 결과가 존재하는지만 확인하면 잘못된 글을 가져와도 놓칠 수 있습니다.

[수정 전후 코드 보기 ↗](https://github.com/doyoung1011/Flower_team_dy/commit/655af481bddcc22da349153fcacc68fe7d0f4f37)

### 02　설계 결정 · 원댓글을 지워도 답글은 어떻게 남길까?

**답글이 있는 원댓글은 본문만 바꾸고, 답글이 없는 댓글은 행을 삭제하도록 구현했습니다.**

여행 후기의 답글은 부모 댓글 ID를 참조합니다. 원댓글 행을 지우면 답글을 화면에 표시할 때 대화의 시작점을 잃을 수 있습니다. 그래서 삭제 요청이 들어오면 먼저 해당 댓글을 부모로 참조하는 답글이 있는지 조회합니다.

| 삭제 시점 | 서버 처리 | 결과 |
| --- | --- | --- |
| 답글이 있음 | `UPDATE`로 본문을 ‘삭제된 댓글입니다.’로 교체 | 원댓글 ID와 답글의 연결 유지 |
| 답글이 없음 | `DELETE`로 해당 행 삭제 | 빈 댓글을 남기지 않음 |

두 경우 모두 SQL 조건에 댓글 ID, 게시글 ID, 로그인한 사용자 ID를 포함해 **해당 게시글에서 본인이 쓴 댓글만** 변경하도록 했습니다.

[댓글 삭제 구현 커밋 ↗](https://github.com/doyoung1011/Flower_team_dy/commit/6867b49a8befb291a963c6fc83a710e3fdb4d2ac)　·　[삭제 함수 보기 ↗](https://github.com/doyoung1011/Flower_team_dy/blob/HEAD/router/board_router.py#L2273-L2350)

---

**사용 기술**　Python · FastAPI · MariaDB · SQLModel · SQLAlchemy  
**더 보기**　[여행 일정과 후기 연동, 추천 상태 처리 등 전체 기여 내역](https://github.com/doyoung1011/Flower_team_dy#readme)

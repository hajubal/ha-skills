# <제품 이름> — issue-run 프로젝트 전제

두 곳 중 하나에 둔다. 팀이 공식 채택했으면 대상 레포의 `.claude/issue-run/project.md`, 개인용이면 이 플러그인 저장소의 `plugins/ha-skills/projects/<owner>/<repo>/project.md`(플러그인과 함께 모든 장비에 배포되고, 팀 레포에는 아무것도 남지 않는다). Codex 리뷰 기준 `AGENTS.md` 도 같은 디렉터리에 두면 pr 단계에서 worktree 에 임시 복사된다. `/ha-skills:issue-run` 과 그 에이전트(issue-triage, plan-writer, plan-reviewer, verifier)가 시작할 때 읽는다. 이 파일이 없어도 스킬은 돈다 — 기본값은 기본 브랜치 = `gh repo view` 결과, 계획서는 레포 밖 `~/issue-runs/<owner>/<repo>/<N>/` 에, 검증 명령은 계획서 태스크의 `검증:` 과 매니페스트에서 추정. 제품 전제가 없으니 심사·검증의 깊이가 얕아진다. 레포의 본체 루트에서 읽으므로 worktree 로 분기한 브랜치에 아직 없어도 된다.

## 설정

- 기본 브랜치: `<develop | main>` (PR 대상)
- 브랜치 이름 접두사: `<user>/`
- 계획서 위치: `docs/temp/` (레포 상대 경로. 비우면 레포 밖 산출물 디렉터리에 쓴다)
- 산출물 보고서 위치: (비우면 `~/issue-runs/<owner>/<repo>/<N>/`)
- 이슈 생성: `<스크립트 또는 gh issue create 규칙>`
- 커밋 메시지: `<형식>`

## 제품 전제 — 판단할 때 항상 깔고 간다

- 배포 모델(SaaS / 설치형 / 에어갭), 롤백에 걸리는 시간, 고객 로그를 볼 수 있는지
- 호환성 약속(공개 API·설정 키·env 를 고객이 직접 쓰는지)
- 위협 모델(인터넷 노출 / 내부망), 기본 시크릿 처리
- 외부 호출·의존성 추가 제약
- 절대 수정하면 안 되는 파일(머지된 DB 마이그레이션 등)
- 디렉터리별 함정 목록이 있는 위치

## 검증 명령 (verify 단계 — 바뀐 디렉터리별, 해당하는 것 전부 실행)

| 변경 디렉터리 | 명령 | 성공 기준 |
|---|---|---|
| `<dir>/` | `<명령>` | exit 0 |

## 실측 (e2e 단계 — PR 뒤 로컬 독립 스택)

스킬이 레포 compose 파일에서 필요한 서비스만 옮겨 `$runs/e2e-<part>/stack/compose.yaml` 을 만든다(`container_name`·고정 포트·external 리소스 제거, 127.0.0.1 빈 포트, 실행마다 새 시크릿). 이 절에는 그때 필요한 레포별 사실만 적는다.

- 원본 compose 파일: `<docker-compose.yml>`
- 기본으로 띄울 서비스: `<db, mq, app …>` (관측·GPU 등 실측에 필요 없는 것은 빼라고 적는다)
- 바뀐 서비스를 worktree 빌드물로 바꿔 끼우는 방법: `<예: ./gradlew bootJar 후 이미지의 /app/app.jar 위에 읽기 전용 마운트>`
- 바뀌지 않은 서비스의 이미지: `<태그 고르는 규칙>`
- 라이선스·모델 등 필요한 파일: `<경로>`
- 헬스체크·로그인: `<URL, 초기 계정 만드는 법>`
- 시나리오에 자주 쓰는 확인 방법: `<API 호출, DB 조회, 로그 grep>`

## 코드 리뷰 관점 (review·pr 단계)

이 제품에서 Blocker 로 치는 것들을 적는다. `AGENTS.md`(Codex 가 읽는 파일)와 같은 내용이어야 한다.

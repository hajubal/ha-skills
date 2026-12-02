# LearnLoop — issue-run 프로젝트 전제

ha-skills 플러그인의 `/ha-skills:issue-run` 과 그 에이전트(issue-triage, plan-writer, plan-reviewer, verifier)가 시작할 때 읽는 파일이다. 개인 레포라 레포 안(`.claude/issue-run/`)에 둬도 되지만, 다른 프로젝트와 같은 자리에서 관리하려고 플러그인 저장소의 `projects/hajubal/learning-platform/` 에 둔다.

## 설정

- 기본 브랜치: `main` (트렁크 기반, PR 대상도 `main`)
- 브랜치 이름 접두사: `hajubal/`
- 계획서 위치: (비움 — 레포 밖 `~/issue-runs/hajubal/learning-platform/<N>/` 에 쓴다)
- 산출물 보고서 위치: `~/issue-runs/hajubal/learning-platform/<N>/`
- 이슈 생성: `gh issue create`. 라벨은 `enhancement`·`bug`·`documentation`·`ops`·`experiment`, 우선순위 `P0`–`P2`. 제목은 `type(scope): 요약`.
- 커밋 메시지: 한국어, `type(scope): 요약` (이슈 번호를 scope 에 넣기도 한다: `test(#213): …`). 본문 마지막 줄 `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- 작업 상태 문서: `docs/ROADMAP.md`(분기 테마·이슈 번호·완료 기준 한 줄), `docs/ISSUE-LOG.md`(이슈별 계획·결과 기록). 같은 레포에 여러 Claude 세션이 동시에 돌 수 있으니 시작 전에 이 두 문서와 열린 PR 로 이미 끝난 작업인지 확인한다.
- 설계 문서: `docs/ARCHITECTURE.md`(코드 구조·데이터 모델·상태 머신), `docs/RUNTIME.md`(env·배포·운영), `docs/PRD.md`. 동작이 바뀌면 해당 절도 같이 고친다.

## 제품 전제 — 판단할 때 항상 깔고 간다

- **개인용 학습 코치 웹앱, 운영 중.** Next.js 16(App Router) + TypeScript + SQLite(better-sqlite3). OCI(aarch64) 단일 노드 k3s 에 Helm 릴리즈 `learnloop` 로 돈다. 공인 도메인은 Cloudflare Tunnel 경유. 배포·롤백은 `/release` 스킬이 한다 — issue-run 은 배포하지 않는다.
- **파드 1개·프로세스 1개 전제.** 스케줄러가 프로세스 안에 있고 DB 가 SQLite 파일(PVC)이다. 다중 인스턴스·외부 큐를 전제하는 설계는 받지 않는다.
- **스키마 변경은 `src/lib/schema.mjs`.** `CREATE TABLE IF NOT EXISTS` 와 마이그레이션 목록(`{table, column, ddl, backfill}` — 기동 시 컬럼이 없으면 `ALTER TABLE ADD COLUMN`)으로만 한다. 운영 DB 에 데이터가 있으니 컬럼 삭제·이름 변경·NOT NULL 추가(기본값 없이)는 Blocker. 기존 행이 어떻게 보이는지(backfill 또는 NULL 의미)를 주석으로 남기는 것이 관례다.
- **LLM 호출은 종량제 과금.** 생성·채점은 Claude API 를 앱이 직접 부른다. 호출을 늘리는 변경은 사용량 기록·상한(`LLM_*` env, `docs/RUNTIME.md` "LLM 사용량·상한")을 거치는지 본다. 테스트는 실제 API 를 부르지 않는다(`LLM_STUB=1`, `GENERATION_DISABLED=1`).
- **보안 경계.** 공인 `/api/*` 는 엣지에서 403(#28, 예외 2개) — 새 API 경로를 만들면 `tests/public-api-boundary.test.mjs` 가 지켜야 한다. 서버 액션은 origin 검증(#17), 로그인은 무차별 대입 방어(#29). 사용자 데이터는 `projects.user_id` 조인으로 소유를 판정한다(#182) — 소유 검사 없는 조회는 다른 사용자 데이터 노출이다.
- **시간은 KST.** 날짜 계산은 `src/lib/` 의 시간 헬퍼를 쓴다(#27). 테스트에는 고정 시각을 넘긴다(날짜가 지나면 깨지는 테스트 금지, #213).
- **UI 톤.** "종이와 잉크" 디자인 시스템(`src/app/globals.css` 토큰, 라이트·다크 둘 다). 색은 토큰으로 쓰고 하드코딩하지 않는다. 화면 문구는 한국어.
- 레포에 `CLAUDE.md` 는 없다. 함정은 위 docs 와 코드 주석에 있다.

## 검증 명령 (verify 단계 — 바뀐 디렉터리별, 해당하는 것 전부 실행)

worktree 에는 `.env` 가 없다(gitignore). E2E 전에 본체의 `.env` 를 worktree 루트로 복사한다(untracked, 절대 커밋하지 않는다). `node_modules` 가 없으면 먼저 `npm ci`.

| 변경 디렉터리 | 명령 (레포 루트에서) | 성공 기준 |
|---|---|---|
| `src/`, `scripts/`, `tests/` | `npm run test:unit` | exit 0 |
| `src/` | `npx tsc --noEmit` | exit 0 |
| `src/` | `npm run build` | exit 0 |
| `src/app/`, `src/lib/`(동작 변경) | `npm run build` 뒤 `E2E_PORT=<빈 포트> python3 tests/e2e.py` | exit 0, 실패 0건. 기본 포트 3001 은 다른 체크아웃과 겹칠 수 있으니 빈 포트를 준다 |
| `deploy/helm/` | `helm template learnloop deploy/helm/learnloop -f deploy/helm/learnloop/values-oci.yaml > /dev/null` | exit 0 |
| `Dockerfile`, `package*.json` | `docker build -t learnloop-verify .` (끝나면 이미지 삭제) | exit 0 |

## 실측 (e2e 단계 — PR 뒤 로컬 독립 스택)

레포에 compose 파일이 없다. 서비스는 앱 하나뿐이라 `$runs/e2e-<part>/stack/compose.yaml` 을 직접 쓴다.

- 원본 compose 파일: 없음 — worktree 의 `Dockerfile` 로 빌드하는 서비스 1개(`app`, `build: <worktree 경로>`, 이미지 태그 `learnloop-e2e-<N><part>`)
- 기본으로 띄울 서비스: `app` 하나. 컨테이너 포트 23000 → `127.0.0.1:<빈 포트>`. DB 는 이름 있는 볼륨을 `/data` 에(실행마다 새 DB).
- 환경변수(.env): `API_KEY`·`ADMIN_PASSWORD` 는 `openssl rand -hex 16`, `ADMIN_USERNAME=admin`, `BASE_URL=http://localhost:<포트>`, `SCHEDULER_DISABLED=1`, `MAIL_OUTBOX=/data/outbox.jsonl`, `LLM_STUB=1`, `ANTHROPIC_API_KEY=`·`RESEND_API_KEY=` 빈 값. 실제 LLM·메일은 부르지 않는다.
- 바뀐 서비스를 worktree 빌드물로: 이미지를 worktree 에서 새로 빌드한다(빌드 안에서 `next build` 가 돈다, 수 분).
- 바뀌지 않은 서비스의 이미지: 해당 없음.
- 헬스체크·로그인: `curl -fsS http://127.0.0.1:<포트>/healthz`. 빈 DB 로 기동하면 `ADMIN_USERNAME`/`ADMIN_PASSWORD` 로 첫 계정이 만들어진다. 세션 쿠키 `ll_session` 은 Secure 라 http 에서는 브라우저가 저장하지 않는다 — curl 로 로그인 응답의 `Set-Cookie` 를 받아 `Cookie` 헤더로 직접 보낸다. 서버 액션은 SSR HTML 의 `<form>` hidden 필드(`$ACTION_ID_*` 등)를 multipart 로 POST 해 부른다(`tests/e2e.py` 참고).
- 시나리오에 자주 쓰는 확인: 페이지 SSR HTML grep(`<!-- -->` 주석을 지우고 매칭), 기계용 API(`x-api-key: $API_KEY`, 컨테이너 안 loopback 이 아니면 403 일 수 있으니 `docker compose exec app` 안에서 `curl localhost:23000/api/...`), DB 조회 `docker compose -p <이름> exec app node -e "const d=require('better-sqlite3')('/data/learnloop.db');console.log(d.prepare('…').all())"`, 메일 `exec app cat /data/outbox.jsonl`, 로그 `logs app | grep …`.
- UI 만 바뀐 변경(CSS·문구)은 HTML 응답으로 확인할 수 있는 것만 본다. 눈으로 볼 부분은 PR 확인 포인트에 적는다.

## 코드 리뷰 관점 (review·pr 단계)

다음이 걸리면 Blocker 다: 운영 DB 데이터를 잃거나 기동을 막는 스키마 변경, 소유 검사(`user_id`) 누락으로 다른 사용자 데이터 노출, 공인 `/api/*` 경계·서버 액션 origin 검증 우회, 상한을 거치지 않는 LLM 호출 추가, 단일 프로세스 전제(스케줄러·SQLite)를 깨는 변경, 날짜가 지나면 깨지는 테스트.

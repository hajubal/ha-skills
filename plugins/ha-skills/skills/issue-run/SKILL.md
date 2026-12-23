---
name: issue-run
description: GitHub 이슈 1건을 상태 머신으로 처리한다 — triage → 계획 → 계획 심사 → GATE 1(사용자 승인) → 구현·검증·리뷰·draft PR·Codex 리뷰·로컬 실측 → GATE 2(머지 승인, 3차) → 보고서·종료(3차). 사람은 게이트에서만 개입한다. 사용법 /ha-skills:issue-run <이슈번호> [resume|abort|status]
argument-hint: "<issue-number> [resume|abort|status]"
arguments: [issue, action]
disable-model-invocation: true
---

# /ha-skills:issue-run $issue $action

이슈 **#$issue** 를 처리한다. 동작: `$action` (비어 있으면 `resume` 과 같다 — 상태 파일이 없으면 처음부터, 있으면 `phase` 에서 이어간다).
단계별 계약은 `references/phases.md`, 프로젝트별 설정·전제·검증 명령은 아래 `$project_md`(레포 안 또는 플러그인 `projects/<owner>/<repo>/`). 이 문서는 **메인 컨텍스트에서** 실행한다 — 게이트 질문(`AskUserQuestion`)은 서브에이전트가 못 하기 때문이다.

## 어느 레포를 다루는가 — 시작할 때 한 번 구한다

이 스킬은 **지금 작업 디렉터리가 속한 git 레포**의 이슈를 처리한다. 레포 이름을 어디에도 하드코딩하지 않는다.

- `root` = `dirname $(git rev-parse --path-format=absolute --git-common-dir)` — 레포의 본체 루트. worktree(`.claude/worktrees/…`) 안에서 실행해도 같은 값이 나온다. 이 명령이 실패하면(git 레포가 아님) "git 레포 안에서 실행해 주세요" 라고 알리고 멈춘다.
- `key` = `gh repo view --json nameWithOwner -q .nameWithOwner` (예: `ininext/sgt`). 실패하면 `git remote get-url origin` 에서 마지막 두 경로 조각(`.git` 제거). 그것도 없으면 `basename $root`. 상태·산출물을 레포별로 격리하는 열쇠다 — 이름이 같은 레포가 다른 조직에 있어도 섞이지 않는다.
- `project_md` = 다음 중 **처음 존재하는 것**: ① `$root/.claude/issue-run/project.md`(팀이 레포에 공식으로 둔 경우) ② `${CLAUDE_PLUGIN_ROOT}/projects/$key/project.md`(개인 설정 — 이 플러그인 저장소의 `plugins/ha-skills/projects/<owner>/<repo>/` 에 두면 플러그인과 함께 모든 장비에 배포된다). 둘 다 없으면 `references/project-template.md` 를 안내하고 기본값으로 진행. 서브에이전트에는 이 **절대 경로**를 넘긴다 — 팀 공용 레포에 개인 스킬용 파일을 커밋하지 않기 위한 장치다.
- `base` = `$project_md` 의 `기본 브랜치`, 없으면 `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
- `runs` = `~/issue-runs/$key/$issue/`, 상태 파일 = `~/issue-runs/$key/$issue.json`. 레포 밖에 두므로 레포에 흔적을 남기지 않는다.
- `plan_dir` = `$project_md` 의 `계획서 위치`(레포 상대 경로, 예: `docs/temp/`). **비어 있거나 없으면 `$runs/`** — 레포에 계획서 관례가 없거나 개인 작업이면 레포 안에 파일을 만들지 않는다.

`$project_md` 는 레포 안 경로(①)일 때도 **항상 `$root`(본체) 기준**으로 읽는다. worktree 는 기본 브랜치에서 분기하므로 아직 머지되지 않은 파일이 worktree 에는 없을 수 있다.

## 불변 규칙

1. **단계 작업은 서브에이전트에, 상태는 메인에.** 메인은 상태 파일과 산출물 경로만 들고 있고, 산출물 본문을 컨텍스트에 길게 싣지 않는다(요약만). 예외는 impl — 코드는 메인이 ponytail 모드로 직접 쓴다.
2. **리뷰어·검증자는 fresh 컨텍스트.** `subagent_type: "fork"` 금지. 리뷰어·검증자에게는 산출물 **파일 경로만** 준다 — 작성 과정·대화 내용을 주지 않는다.
3. **루프 상한 2회 + 수렴 감지.** 같은 지적이 반복되면 중단하고 잔여 항목을 다음 게이트에 올린다.
4. **GitHub 에 쓰는 행위(댓글·PR·머지·close)는 게이트 승인 뒤에만.** 읽기는 자유. GATE 1 승인은 "정정안 댓글 + 구현 + draft PR + Codex 리뷰 지적별 댓글·반영 커밋·답글·resolve + 로컬 실측과 그 수정 커밋·결과 댓글 + 이슈 작업 요약 댓글"까지를 승인한 것이다. 머지는 절대 자동으로 하지 않는다.
5. 각 단계 진입·종료 시 상태 파일을 갱신한다. 중간에 죽어도 `resume` 으로 이어가야 한다.
6. 단계가 끝날 때마다 사용자에게 **한 줄**로 진행을 알린다(산출물 경로 포함). 설명은 게이트에서만 길게.
7. **사용자가 읽는 글은 전부 처음 읽는 사람이 한 번에 이해하는 문장으로 쓴다.** 진행 알림, 게이트 설명, `AskUserQuestion` 의 질문·선택지·설명, 상태 표, 종료 보고, 이슈 댓글, PR 본문 모두 해당한다. phase 값·훅 이름·도구 이름 같은 내부 식별자를 설명 없이 쓰지 않고, 무엇이 끝났고(또는 무엇을 기다리고) 사용자가 지금 무엇을 결정하면 되는지를 주어와 동사가 있는 문장으로 적는다. 선택지에는 그걸 고르면 다음에 무슨 일이 일어나는지를 붙인다. PR 본문·PR 댓글·이슈 댓글은 `ha-skills:pr` 의 `references/writing-guide.md` "읽히는 문장" 규칙도 따른다.
8. **에이전트 보고는 주장이다.** 파일이 생겼다는 말은 `ls` 로, 테스트가 통과했다는 말은 verifier 의 실행 로그로, PR 이 생겼다는 말은 `gh pr view` 로 확인한다.

## 상태 파일

처음이면 `mkdir -p $runs` 후 생성:

```json
{ "issue": $issue, "repo": "<key>", "root": "<root>", "base": "<base>", "phase": "triage", "lane": "full",
  "plan": null, "parts": null, "part": null,
  "worktree": null, "branch": null, "pr": null,
  "loops": {"plan-rev": 0, "verify": 0, "review": 0, "e2e": 0},
  "e2e": null,
  "unresolved": [], "history": [] }
```

`history` 에는 `{"phase","at","result"}` 를 단계마다 추가. `phase` 값: `triage` → `plan` → `plan-rev` → `awaiting-plan-approval` → `impl` → `verify` → `review` → `pr` → `e2e` → (다음 PR 몫이 있으면 `impl` 로) → `awaiting-merge-approval` → `close` → `done` | `aborted` | `held`.
분할 PR 이면 `parts` 에 몫 목록을, `part` 에 지금 도는 몫의 label 을 둔다(`references/phases.md` "분할 PR").

## $action 분기

- `status`: 상태 파일을 읽어 단계·반복 횟수·남은 지적·산출물 경로·PR 을 표로 보여주고 끝낸다. 표 머리글은 내부 키가 아니라 한국어 설명으로.
- `abort`: 사용자에게 한 번 확인(`AskUserQuestion`) 후 — 상태 파일 `e2e` 에 실측 스택이 남아 있으면 e2e-6 의 정리를 먼저 하고, worktree 가 있으면 `ExitWorktree(remove)`(미커밋 변경이 있으면 보고하고 다시 확인), draft PR 이 있으면 닫을지 묻고, `phase: aborted` 로 마감. 이슈·브랜치는 건드리지 않는다.
- `resume`/빈값: 먼저 `ListAgents` 로 돌고 있는 서브에이전트가 있는지 본다 — 있으면 그 결과를 기다리거나 `TaskStop` 한 뒤, 아래 단계를 `phase` 부터 실행. `worktree` 가 적혀 있으면 그 디렉터리가 실제로 있는지 확인하고, 없으면 impl 을 처음부터 다시 한다고 알린다. `phase` 가 `e2e` 가 아닌데 상태 파일 `e2e` 에 스택이 남아 있으면(정리 전에 죽음) e2e-6 의 정리부터 한다.

## 단계

### triage  (`phase: triage`)
1. `gh issue view $issue --json state,title` 로 열린 이슈인지 확인. 닫혀 있으면 멈추고 보고.
2. `Agent(subagent_type: "ha-skills:issue-triage")` 에 다음만 준다: 이슈 번호, `$root`, `$project_md` 절대 경로(없으면 "없음"). 반환 본문을 `$runs/triage.md` 에 **그대로** 저장한다(에이전트는 Write 가 없다).
3. 판정을 읽는다.
   - `진행` + 복잡도 `단순` → **경량 경로 후보.** plan·plan-rev 를 건너뛴다: 메인이 `$runs/plan-lite.md` 를 직접 쓴다(서브에이전트 없이, 5줄 안팎 — triage 의 예상 변경 파일 목록 그대로, 파일별 바꿀 내용 한 줄, 실행할 검증 명령). 상태 파일 `plan` 에 그 경로를 적고 `phase: awaiting-plan-approval`.
   - `진행`(복잡도 `일반`) → `phase: plan`.
   - `보류`/`닫기` → `phase: awaiting-plan-approval` 로 바로 가서 GATE 1 에서 사용자가 결정한다(계획은 쓰지 않는다). 사용자가 "범위를 바꿔 진행"을 고르면 결정을 `$runs/user-decisions.md` 에 적고 `phase: plan` 으로 — 이 경로에서는 GATE 1 이 **두 번** 열린다(한 번은 진행 여부, 한 번은 계획 승인).

### plan  (`phase: plan`)
1. `Agent(subagent_type: "ha-skills:plan-writer")` 에 준다: 이슈 번호, `$root`, `$project_md`, `$runs/triage.md` 경로, 있으면 `$runs/user-decisions.md` 경로, 저장 위치(`$plan_dir/$issue-<slug>-plan.md` 를 절대 경로로).
2. 반환된 저장 경로를 상태 파일 `plan` 에 기록. 파일이 실제로 있는지 `ls` 로 확인. → `phase: plan-rev`.

### plan-rev  (`phase: plan-rev`, 최대 2회)
1. `loops.plan-rev += 1`. `Agent(subagent_type: "ha-skills:plan-reviewer")` 에 **계획서 경로·이슈 번호·`$root`·`$project_md` 만** 준다(2회차면 1회차 리뷰 파일 경로도 — 수렴 판정용). 결과를 `$runs/plan-review-<n>.md` 에 저장.
2. 판정 `승인` → `phase: awaiting-plan-approval`.
3. `수정 필요` 이고 `loops.plan-rev < 2` → `Agent(subagent_type: "ha-skills:plan-writer")` 에 계획서 경로 + 리뷰 파일 경로를 주고 **Blocker/Important 만 반영해 같은 파일을 갱신**하게 한 뒤 1 로.
4. 2회째도 `수정 필요`, 또는 2회의 Blocker 목록이 동일(수렴) → 잔여 지적을 `unresolved` 에 넣고 `phase: awaiting-plan-approval`.

### GATE 1  (`phase: awaiting-plan-approval`)
`AskUserQuestion` 을 부르기 **전에, 같은 턴의 화면 텍스트로** 아래 요약을 먼저 출력한다. **파일 링크만 주고 끝내는 것은 금지** — 요약만 읽어도 승인 여부를 결정할 수 있어야 하고, 경로는 더 깊이 검토할 사람을 위한 부록이다. 문서 본문 전체를 붙여 넣지는 않는다(문서당 몇 줄의 요약 + 경로):
- **triage 요약** (`$runs/triage.md`): 판정(진행/보류/닫기)과, 이슈의 주장 중 코드와 달랐던 것 — 건수와 가장 중요한 1–2건을 문장으로.
- **계획서 요약** (계획서 경로): 어떤 종류의 변경인지 한 줄, 변경 파일 목록(많으면 디렉터리 단위로 묶어서), 태스크 목록(번호 + 제목 한 줄씩 전부), PR 을 몇 개로 나누는지.
- **계획 심사 결과** (`$runs/plan-review-<n>.md`): 최종 판정과, 안 풀린 지적(`unresolved`)이 있으면 각각이 무엇을 뜻하고 왜 안 풀렸는지 한 줄씩.
- **정정안 초안 전문**(triage 의 사실·범위 정정을 요약한 3–8줄) — 승인 후 이슈 댓글로 그대로 게시될 글이므로 요약이 아니라 본문을 보여 준다.
- 사용자가 정해야 할 **결정 포인트 목록**(각 권장값과 그 이유 한 줄).

**경량 경로 후보면**(triage 복잡도 `단순`): 계획서·심사 요약 대신 `plan-lite.md` 전문(5줄 안팎)과 triage 가 "왜 단순"이라 봤는지를 보여 주고, 첫 두 선택지를 `경량 경로로 승인 — 계획 심사·검증자·코드 리뷰·Codex 를 생략하고, 구현 후 검증 명령만 돌려 draft PR 을 만든다` / `정식 경로로 진행 — 계획서를 쓰고 전체 절차를 돈다` 로 바꾼다(보류·닫기는 그대로). 경량 승인 → `lane: "fast"` 를 기록하고 아래 "승인" 처리와 동일하게 진행. 정식 선택 → `lane: "full"`, `phase: plan`.

그다음 `AskUserQuestion` 한 번:
- `승인 — 구현을 시작하고 draft PR 까지 자동으로 만든다` / `수정 지시 — 계획서를 고친 뒤 다시 보여 준다` / `보류 — 여기서 멈추고 나중에 재개한다` / `닫기 — 이슈를 닫는다`
- 결정 포인트가 있으면 같은 호출에 질문으로 함께 묻는다(최대 4개, 넘으면 중요한 순). 선택지마다 그걸 고르면 무엇이 달라지는지 한 줄.

처리:
- 승인 → 결정 내용을 `$runs/user-decisions.md` 에 추가. 결정 포인트 값이 계획서의 자리표시자를 채워야 하면 plan-writer 에게 계획서 갱신을 한 번 더 시키고 `ls`·`grep` 으로 자리표시자가 남지 않았는지 확인. 정정안이 있으면 `gh issue comment $issue --body-file` 로 게시(사용자가 "댓글은 빼라"고 하면 생략). 계획서가 PR 을 나눴으면 `parts` 를 채우고 `part` 를 첫 몫으로. `phase: impl`.
- 수정 지시 → 지시 내용을 `$runs/user-feedback-<n>.md` 에 저장하고 `loops.plan-rev = 0` 으로 리셋한 뒤 `phase: plan` 의 갱신 경로(plan-writer 에 계획서 + 피드백 파일)로 돌아간다.
- 보류 → `phase: held`, 이유를 history 에 기록.
- 닫기 → 사유를 묻고 `gh issue close $issue -c "<사유>"` 전에 한 번 더 확인. `phase: done`.

### impl  (`phase: impl`) — 메인이 ponytail 모드로 직접 구현
1. **worktree.** `worktree` 가 비어 있으면: 이미 다른 worktree 안이면(앞 PR 몫) 먼저 `ExitWorktree(action: "keep")` — worktree 안에서는 새 worktree 를 만들 수 없다. `git fetch origin $base --quiet` 후 `EnterWorktree(name: "issue-$issue<-part 소문자>")`. **`EnterWorktree` 는 레포 기본 브랜치가 아니라 `origin/HEAD`(보통 main)에서 분기한다.** 들어간 뒤 `git merge-base --is-ancestor origin/$base HEAD` 가 실패하면 커밋이 없으므로 `git reset --hard origin/$base` 로 맞춘다(커밋이 있으면 `git rebase origin/$base`). 브랜치를 `<접두사>issue-$issue<-part>-<slug>` 로 `git branch -m` 하고, worktree 경로와 브랜치를 상태 파일에 기록한다.
   - worktree 세션에서는 Bash 가드가 "복잡한 명령"(heredoc 스크립트, 변수로 만든 PATH, 긴 `gh` 인자)을 거부한다. 상태 파일 갱신은 작은 스크립트 파일을 `python3 -I <파일> …` 로 부르고, 명령은 단순하게 쪼갠다. 본체 레포의 파일(project.md, 계획서)은 worktree 안에서 Edit 할 수 없다 — 계획서 자리표시자 갱신은 `ExitWorktree` 뒤에 한다.
2. **구현.** 계획서를 Read 하고 이번 몫의 태스크를 순서대로 구현한다. 규칙:
   - 계획서의 "변경 파일 목록" 밖의 파일은 건드리지 않는다. 꼭 필요하면 왜 필요한지 커밋 메시지에 적고 verifier 가 Extra 로 잡을 것을 감수한다.
   - 테스트는 계획서가 지정한 파일·케이스를 추가한다. 기존 테스트의 단언을 지우거나 비활성화하지 않는다.
   - 태스크마다 계획서의 `검증:` 명령을 실행해 통과를 본 뒤 **태스크 단위로 커밋**한다. 메시지 형식은 project.md 를 따른다.
   - 계획서가 Spike(확인 후 결정) 를 남겼으면 그 자리에서 확인하고 결과를 계획서의 자리표시자에 채워 넣는다(계획서 수정 커밋 포함).
   - **경량 경로 승격:** `lane: "fast"` 인데 `plan-lite.md` 의 파일 목록 밖을 건드려야 하거나 프로덕션 로직 수정이 필요해지면 멈춘다 — 사용자에게 알리고 `lane: "full"`, `phase: plan` 으로 돌아간다(worktree 는 유지, 한 일은 커밋해 둔다).
   - 막히면(계획서와 코드가 다름, 계획대로 하면 테스트가 깨짐) 임의로 설계를 바꾸지 말고 `AskUserQuestion` 으로 묻는다. 질문에는 "계획서는 A 라고 했는데 코드는 B 다. 선택지 1/2 를 고르면 각각 이렇게 된다"를 쓴다.
3. 끝나면 `git status --short` 가 비어 있는지 확인(남은 변경은 커밋하거나 버린다). → `phase: verify`.

### verify  (`phase: verify`, 몫당 최대 2회)
`lane: "fast"` 면 verifier 를 띄우지 않는다: 메인이 `$project_md` 의 검증 명령(없으면 plan-lite 의 명령)을 직접 실행한다. 전부 exit 0 → `phase: pr`(review 생략). 실패 → 고치고 재실행(최대 2회), 그래도 실패면 아래 4 의 질문으로. 정식 경로는:
1. `loops.verify += 1`. `Agent(subagent_type: "ha-skills:verifier")` 에 준다: worktree 경로, `$root`, `$project_md`(검증 명령 표는 여기), 계획서 경로, 이번 몫 label 과 태스크 범위, `$base`. 2회차면 1회차 verify 파일 경로도. 결과를 `$runs/verify-<part>-<n>.md` 에 저장.
2. `PASS` → `loops.verify = 0`, `phase: review`.
3. `FAIL` 이고 `loops.verify < 2` → "구현자에게" 목록을 메인이 ponytail 로 고치고(원인 분석 → 최소 수정 → 해당 검증 명령 재실행 → 커밋) 1 로.
4. 2회째도 `FAIL` → 멈추고 `AskUserQuestion`: 남은 실패를 요약하고 `한 번 더 고친다(실패 목록을 보여 주고 지시를 받는다)` / `이대로 PR 을 만든다(실패를 PR 본문에 적는다)` / `보류`. 선택대로 진행.

### review  (`phase: review`, 몫당 최대 2회)
1. `loops.review += 1`. worktree 에서 `Skill(skill: "code-review", args: "--fix")` 를 실행한다. 리뷰어는 fresh 컨텍스트라 불변 규칙 2 를 만족한다.
2. 적용된 수정이 있으면(`git status --short` 비어 있지 않음): 바뀐 디렉터리의 project.md 검증 명령(없으면 계획서 태스크의 `검증:` 명령)을 **메인이 직접** 다시 실행해 통과를 확인하고 `review: <한 줄>` 커밋. 통과하지 않으면 수정을 되돌리고(`git checkout -- .`) 그 finding 을 `unresolved` 에 적는다.
3. finding 0 → `phase: pr`. finding 이 있었고 `loops.review < 2` → 1 로. 2회째 finding 의 과반이 1회째와 같으면(수렴) 잔여를 `unresolved` 에 넣고 `phase: pr`. 리뷰어는 계획서를 모르므로 "계획서가 이미 결정한 것"(범위 밖, 수용한 리스크, pre-existing)을 매번 다시 지적한다 — 라운드마다 `$runs/code-review-<part>-<n>.md` 에 지적별 처리(적용 / 계획 결정 / pre-existing / 사실과 다름)를 표로 남기고, 진짜 미해결만 `unresolved` 로 올린다. 이 표가 PR 확인 포인트의 재료다.

### pr  (`phase: pr`)
1. `git push -u origin <branch>`.
2. `Skill(skill: "ha-skills:pr")` 로 draft PR 을 만든다. 넘길 정보: 이슈 번호(마지막 몫이면 `Closes #$issue`, 아니면 `Refs #$issue` 와 "PR <label>/<몫 수>"), 계획서 경로, verify 결과 파일 경로, `unresolved`(있으면 "확인 포인트"에 적는다). verify·측정 결과의 세부(명령 출력, 스캔 표, 근거 나열)는 넘기지 말고 결과 한 줄씩만 넘긴다 — 세부는 실측 댓글·접기 몫이고, 본문은 `ha-skills:pr` 의 읽기 규칙과 검수를 그대로 따른다. 제목은 project.md 의 이슈 제목 규칙을 따른다. PR URL 을 `gh pr view --json url -q .url` 로 확인해 상태 파일 `pr`(분할이면 `parts[].pr`)에 기록.
3. **Codex 리뷰.** `lane: "fast"` 면 생략하고 PR 본문에 "경량 경로로 처리(계획 심사·검증자·코드 리뷰·Codex 생략, 검증 명령은 실행)" 를 적는다. Codex 는 worktree 루트(와 상위 디렉터리)의 `AGENTS.md` 를 기준으로 삼는다. 레포에 없고 `${CLAUDE_PLUGIN_ROOT}/projects/$key/AGENTS.md` 가 있으면 **worktree 루트에 복사해 두고(untracked, 절대 `git add` 하지 않는다 — 커밋은 항상 파일을 지정해서)** 리뷰가 끝나면 `rm` 한다. 그다음 worktree 에서 `codex review --base origin/$base > $runs/codex-review-<part>.md 2>&1` (타임아웃 10분, 백그라운드 가능). 출력에는 진행 로그(수백 KB)가 섞여 있다 — **마지막 `\ncodex\n` 마커 뒤의 본문만** 뽑아 `$runs/codex-review-<part>-final.md` 에 저장. 실패하면 게시하지 않고 PR 본문 끝에 "Codex 리뷰 실행 실패: <이유 한 줄>" 을 `gh pr edit --body` 로 덧붙인다.
   - **3a. 지적마다 댓글 하나로 게시.** 본문은 총평 문단 + `- [P<n>] 제목 — 경로:시작-끝` 항목(다음 항목 전까지의 들여쓴 설명 포함)으로 되어 있다(굵게·백틱으로 감싸져 있을 수 있다). 총평은 머리말 "Codex 자동 리뷰(`codex review --base origin/$base`, 기준: 레포 루트 AGENTS.md)" 를 붙여 `gh pr comment <pr> --body-file` 로 하나 게시(지적이 없으면 이것만). 지적은 **하나씩 PR 인라인 리뷰 댓글**로 건다 — resolve 는 리뷰 스레드에만 되기 때문이다. 먼저 `sha=$(gh pr view <pr> --json headRefOid -q .headRefOid)` 를 잡아 두고(수정 커밋 전에 전부 게시), 지적마다 본문 파일(머리말 "Codex 자동 리뷰 [P<n>] 제목" + 설명)을 써서 `gh api repos/{owner}/{repo}/pulls/<pr>/comments -f commit_id=$sha -f path=<경로> -F line=<끝> -F start_line=<시작> -f side=RIGHT -F body=@<파일>`(한 줄짜리면 `start_line` 생략). 줄이 diff 밖이라 422 면 `line`·`start_line`·`side` 를 빼고 `-f subject_type=file` 로 파일 단위 댓글로 다시 건다. 위치가 없는 지적만 `gh pr comment` 일반 댓글로. 응답의 `id` 를 `$runs/codex-review-<part>-threads.md` 표(댓글 id · P · 위치 · 처리 · 커밋)에 적는다.
   - **3b. 지적마다 처리하고 답글 + resolve.** 각 지적을 코드와 대조해 판정한다.
     - 실제 결함 → 메인이 고치고, 바뀐 디렉터리의 검증 명령(review-2 와 같은 기준)을 다시 돌려 통과하면 `codex: <한 줄>` 커밋·푸시. 답글: "커밋 <sha> 에서 반영: <무엇을 어떻게 바꿨는지 1–2문장>".
     - 처리 불필요(사실과 다름 / 계획에서 결정·수용한 리스크 / 이 PR 이전부터 있던 동작 / 범위 밖) → 고치지 않고 답글: "반영하지 않음: <근거가 되는 코드·계획서 결정을 짚은 이유 1–2문장>".
     - 고쳐야 하지만 계획 범위를 넘거나 검증이 통과하지 않음 → 수정을 되돌리고 답글: "이 PR 에서 반영하지 않음: <이유>. PR 확인 포인트에 올렸습니다." 그 지적을 `unresolved` 와 PR 본문 확인 포인트에 질문 형태의 일반 불릿으로 추가(체크박스 아님).
     - 답글은 `gh api repos/{owner}/{repo}/pulls/<pr>/comments/<id>/replies -F body=@<파일>`. 그다음 resolve: `gh api graphql -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{id isResolved comments(first:1){nodes{databaseId}}}}}}}' -f o=<owner> -f r=<repo> -F n=<pr>` 에서 첫 댓글 `databaseId` 가 그 id 인 스레드를 찾아 `gh api graphql -f query='mutation($t:ID!){resolveReviewThread(input:{threadId:$t}){thread{isResolved}}}' -f t=<thread id>`. 일반 댓글로 건 지적은 스레드가 없으니 같은 내용을 "> 원 지적 첫 줄" 인용과 함께 `gh pr comment` 로 답만 남긴다.
     - 끝나면 표의 모든 행에 처리가 채워졌는지, GraphQL 재조회로 게시한 스레드가 전부 `isResolved: true` 인지 확인한다.
4. → `phase: e2e`.

### e2e — 로컬 실측  (`phase: e2e`, 몫당 수정 최대 2회)
PR 에 올라간 코드를 **로컬에 독립된 스택으로 띄워 실제로 돌려 본다.** 단위 테스트가 못 잡는 기동·설정·서비스 간 연동 문제를 잡는 단계다. 스택 구성법(서비스 목록, 바뀐 서비스를 worktree 빌드물로 바꿔 끼우는 방법, 시크릿·라이선스, 헬스체크, 로그인)은 `$project_md` 의 "실측" 절을 따른다.

**생략:** `lane: "fast"` 이거나, 바뀐 것이 문서·테스트뿐이라 실행할 동작이 없으면 실측하지 않고 PR 댓글로 "로컬 실측 생략: <이유>" 만 남긴다. `docker info` 가 실패하거나 `$project_md` 에 "실측" 절이 없고 레포의 compose 파일로도 아래 격리 규칙을 지키는 스택을 만들 수 없으면, 생략하고 PR 본문 끝에 "로컬 실측 생략: <이유 한 줄>" 을 적는다.

**격리 규칙 — 다른 컨테이너·스택과 절대 충돌하지 않는다.**
- 이름: compose 프로젝트 이름 `<repo>-issue$issue<part 소문자>-e2e`(예: `sgt-issue1838a-e2e`)를 compose 파일 `name:` 과 `-p` 에 둘 다 쓴다. 네트워크·볼륨·컨테이너 이름이 전부 이 접두사로 갈린다.
- 레포의 compose 파일을 그대로 `up` 하지 않는다. `container_name`, 고정 호스트 포트, `external` 네트워크·볼륨, 호스트 공용 디렉터리 쓰기 마운트가 있으면 남의 스택과 부딪친다. `$runs/e2e-<part>/stack/compose.yaml` 에 필요한 서비스만 옮겨 쓰고 이것들을 뺀다(읽기 전용 마운트는 허용).
- 포트: 밖에서 접근할 포트만 `127.0.0.1:<빈 포트>:<컨테이너 포트>` 로 연다. 빈 포트는 20000–29999 에서 고르고, `lsof -nP -iTCP:<포트> -sTCP:LISTEN` 와 `docker ps --format '{{.Ports}}'` 둘 다에 안 걸리는 것만 쓴다. 고른 포트는 상태 파일 `e2e.ports` 에 적는다.
- 시크릿은 실행마다 `openssl rand -hex 16` 으로 만들어 `$runs/e2e-<part>/stack/.env`(권한 600)에 둔다. 개발 기본 시크릿을 쓰지 않는다.
- 시작 전에 `docker ps -a --format '{{.Names}}' | sort > $runs/e2e-<part>/before.txt` 로 다른 컨테이너 목록을 찍어 둔다. 정리 후 같은 목록과 비교한다.
- 정리·재시작은 **오직 `-p <이 프로젝트 이름>` 로만** 한다. `docker rm`·`docker system prune`·`docker volume prune`·이름 패턴으로 지우기는 쓰지 않는다.

1. **시나리오.** 이슈의 재현 절차·계획서의 수용 기준·이번 몫의 변경에서 "고쳐졌다면 이렇게 보여야 한다"를 3–8개로 뽑아 `$runs/e2e-<part>/scenarios.md` 에 쓴다. 각 항목: 무엇을 확인하는지, 실행할 명령(curl·CLI·DB 조회·로그 grep), 기대 결과. 고친 것 하나당 회귀 확인 하나를 같이 둔다(예: 고친 경로 옆의 기존 정상 경로).
2. **스택 올리기.** worktree HEAD 기준으로 바뀐 서비스를 빌드하고(`$project_md` 의 방법), 위 규칙대로 compose 파일·`.env` 를 쓴 뒤 `docker compose -p <이름> -f <compose> --env-file <.env> up -d --wait`(타임아웃 10분). 올리자마자 상태 파일 `e2e` 에 `{"project","dir","ports","up": true}` 를 기록한다 — 중간에 죽어도 정리할 수 있게. 기동 실패면 `docker compose -p <이름> logs --tail 200` 을 `$runs/e2e-<part>/up-<n>.log` 에 저장한다.
3. **실행.** 시나리오를 차례로 실행하고 명령·출력 요지·판정(통과/실패)을 `$runs/e2e-<part>/result-<n>.md` 표에 적는다. 출력은 실제로 받은 것만 적는다(불변 규칙 8).
4. **실패하면 고치고 다시.** 실패(기동 실패 포함)마다 원인을 가른다.
   - 제품 코드 결함 → `loops.e2e += 1`. 메인이 worktree 에서 최소 수정 → 바뀐 디렉터리의 검증 명령 통과 → `e2e: <한 줄>` 커밋·푸시 → 바뀐 서비스만 다시 빌드해 `docker compose -p <이름> up -d --wait --force-recreate <서비스>` → **시나리오 전체**를 다시 실행(새 `result-<n>.md`).
   - 실측 스택·시나리오의 잘못(포트·환경변수·명령 오타, 기대값을 잘못 적음) → 고쳐서 다시 실행한다. 이건 `loops.e2e` 에 세지 않지만, 같은 원인으로 세 번 막히면 제품 결함과 같이 취급한다.
   - `loops.e2e` 가 2 를 넘으려 하면 멈추고 `AskUserQuestion`: 남은 실패와 원인 추정을 적고 `한 번 더 고친다` / `실패를 PR 에 적고 넘어간다` / `보류(스택은 정리한다)`.
5. **결과를 PR 에 남긴다.** `$runs/e2e-<part>/comment.md` 를 써서 `gh pr comment <pr> --body-file` 로 게시한다. 형식:
   - 첫 줄 제목 `## 로컬 실측 결과 (YYYY-MM-DD)`, 바로 아래 **결론 한 문장**(통과했는지, 무엇을 확인했는지).
   - **조건:** 띄운 서비스와 각각의 출처(worktree 빌드 / 기존 이미지 태그), 커밋 sha, 생략한 서비스.
   - **시나리오 표:** 확인 항목 · 방법 · 기대 · 결과.
   - **실측 중 고친 것:** 커밋 sha 와 무엇이 왜 실패했는지 한 줄씩(없으면 "없음").
   - **확인하지 못한 것:** 로컬에서 재현할 수 없었던 조건(실제 클러스터·GPU 모델·고객 연동 등).
   - 시크릿·토큰·고객 데이터는 적지 않는다.
6. **정리.** 결과와 상관없이(실패·보류여도) 반드시: `docker compose -p <이름> down -v --remove-orphans` → `docker ps -a --filter label=com.docker.compose.project=<이름> -q` 와 `docker volume ls --filter label=com.docker.compose.project=<이름> -q` 가 비었는지 확인 → 이 단계에서 빌드한 로컬 이미지 태그 `docker image rm` → `$runs/e2e-<part>/stack/` 삭제(시크릿 포함; 시나리오·결과·로그는 남긴다) → `before.txt` 와 지금 목록을 비교해 **다른 컨테이너가 사라지거나 바뀌지 않았는지** 확인하고 결과를 `$runs/e2e-<part>/teardown.md` 에 적는다. 상태 파일 `e2e` 를 `null` 로.
7. **이슈에 작업 요약 댓글.** PR 몫 하나가 끝날 때마다(draft PR·Codex 처리·실측까지 끝난 뒤) 이슈를 지켜보는 사람이 PR 을 열지 않고도 무슨 일이 있었는지 알 수 있게 `$runs/issue-summary-<part>.md` 를 써서 `gh issue comment $issue --body-file` 로 게시한다. 재료는 계획서·`verify-*`·`codex-review-*-threads.md`·`e2e-<part>/comment.md`·`unresolved` 이고, 사실은 그 파일과 `git log origin/$base..HEAD` 에 있는 것만 쓴다. 형식(전체 20–40줄):
   - 제목 `## 작업 내용 — PR #<번호> (draft, 머지 전)`. 분할이면 `## 작업 내용 — PR <label>/<몫 수> #<번호> (draft, 머지 전)`.
   - **한두 문장 요약:** 무엇이 문제였고 무엇을 바꿔서 어떻게 달라지는지. 사용자·운영자가 체감하는 동작으로 쓴다(클래스·함수 이름이 아니라).
   - **바꾼 것:** 3–6개 글머리표. 파일 단위가 아니라 동작 단위로, 각 줄 끝에 대표 파일 하나를 괄호로. 이슈 본문과 달라진 범위(정정안에서 뺀 것·추가한 것)가 있으면 여기 한 줄.
   - **확인한 것:** 테스트·검증 명령 결과 한 줄, 코드 리뷰·Codex 지적 처리 한 줄(건수와 반영/미반영), 로컬 실측 한 줄(통과 여부 + PR 의 실측 댓글 링크). 생략한 단계는 생략했다고 적는다.
   - **남은 것:** 리뷰어가 봐 주면 좋을 확인 포인트(`unresolved`), 다음 PR 몫, 머지 후 할 일. 없으면 "없음".
   - 마지막 줄에 PR 링크.
   - 불변 규칙 7 을 지킨다: 단계 이름·상태 값·도구 이름(`phase`, `verifier`, `e2e` 같은 것)을 쓰지 않는다. 시크릿·내부 경로(`~/issue-runs/…`)·로그 원문을 넣지 않는다. 사용자가 이슈 댓글을 빼라고 했으면 생략한다.
8. 사용자에게 알린다(한 문단): PR 주소, verify·review 결과 한 줄, Codex 지적 처리 한 줄(예: "Codex 지적 3건 — 2건 반영, 1건 반영하지 않음(이유는 PR 스레드에), 모두 resolve"), 실측 결과 한 줄(예: "로컬 실측 5개 시나리오 통과, 실측 중 1건 수정(커밋 abc123), 스택 정리 완료"), 이슈 요약 댓글 링크, 그리고 **"이 PR 에 대해 `/autofix-pr` 을 직접 입력해 주세요. 이 명령은 자동화에서 호출할 수 없어 사람이 한 번 실행해야 합니다."**
9. 다음 몫이 남아 있으면 `part` 를 다음으로, `worktree`/`branch` 를 비우고 `loops` 를 0 으로 → `phase: impl`. 남은 몫이 없으면 → `phase: awaiting-merge-approval`.

### GATE 2 · close  (`phase: awaiting-merge-approval` 이후)
**3차에서 구현.** 이 단계에 도달하면 "모든 PR 이 만들어졌습니다. 리뷰 승인과 CI 통과 뒤 머지는 아직 사람이 합니다. 머지 후 `/ha-skills:issue-run $issue` 를 다시 실행하면 보고서와 이슈 종료를 진행합니다(3차 구현 후)." 라고 알리고 멈춘다. 계약은 `references/phases.md` 에 미리 적혀 있다.

## 실패 처리

- 서브에이전트가 형식에 안 맞는 출력을 내면 한 번 재요청(형식 위반 부분을 지적해서). 두 번째도 실패하면 원문을 저장하고 사용자에게 보고.
- `gh`·`git push`·`codex` 실패(인증·네트워크)는 즉시 멈추고 보고. 재시도 루프를 돌리지 않는다. codex 만은 PR 생성 자체를 막지 않는다(위 pr-3) — `codex` 가 설치돼 있지 않으면 "Codex 리뷰 생략(미설치)" 으로 PR 본문에 적는다.
- `code-review` 스킬이 없으면(공식 `code-review` 플러그인 미설치) review 단계를 건너뛰고 그 사실을 PR 본문과 사용자 알림에 적는다.
- 실측 중 어떤 이유로든 멈추면(오류·보류·abort) 멈추기 전에 e2e-6 의 정리를 한다. 정리 자체가 실패하면 남은 컨테이너·볼륨 목록과 수동 정리 명령(`docker compose -p <이름> down -v`)을 사용자에게 보여 준다.
- 상태 파일이 손상되어 있으면 사용자에게 보여주고 `triage` 부터 다시 할지 묻는다.
- worktree 가 상태 파일에는 있는데 디스크에 없으면 impl 을 처음부터 다시 한다고 알리고 진행한다(브랜치가 원격에 있으면 그 브랜치로 worktree 를 다시 만든다).

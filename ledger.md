# AI-SCOUT 장부

## 판정
판정: 추천 · 채택 · 기각 · 보류 · 판정 없음 · 도입됨. 2026-11-04 ~ 11-09 줄은 옛 스카우트(harness-kit `scout` 브랜치)에서 옮겼다 — 그 보고서는 `reports/legacy/`.

| 이름 | 종류 | 원천 | 점수 | 판정 | 판정자 | 이유 | 다시 볼 조건 | 마지막 확인 |
|---|---|---|---|---|---|---|---|---|
| Ghostty | 터미널 | 옛 스카우트 | — | 보류 | 옛 스카우트 | Windows 공식판 없음(비공식 포크만) | Windows 정식판 출시 | 2026-11-04 |
| ego(lite) | 에이전트 브라우저 | 옛 스카우트 | — | 보류 | 옛 스카우트 | 로그인 · 비밀번호 공유 · Windows 베타 · E2E 는 Playwright 가 맞음 | 로그인이 필요한 웹 읽기 작업이 생김 · Windows 정식 | 2026-11-04 |
| File Tree | mod | 옛 스카우트 | — | 보류 | 옛 스카우트 | 파일 열기에 tmux 필요 — Windows 에서 막힘 | tmux 없이 동작 | 2026-11-04 |
| Replay Theater | mod | 옛 스카우트 | — | 보류 | 옛 스카우트 | 수정 요청 기록뿐 — git diff · final-gate 로 충분 | 실제 반영 결과까지 보여 줄 때 | 2026-11-04 |
| Savvy Progress | mod | 옛 스카우트 | — | 추천 | 옛 스카우트 | 서브에이전트 진행 · 모델 · 예상 비용 패널 — 사용자 결정 대기 | — | 2026-11-04 |
| herdr Claude 연동 | 연동 | 옛 스카우트 | — | 기각 | 옛 스카우트 | 데스크톱 앱(`hc`)에 연동 명령 없음 · 상태 표시는 화면 감지 그대로 | 앱에 연동이 생기고 상태를 직접 보고할 때 | 2026-11-04 |
| ponytail 5.x | 플러그인 | 옛 스카우트 | — | 보류 | 옛 스카우트 | 리뷰가 정확성 · 보안까지 보는 영어 리뷰 · band 모듈(5.3 부터 `/ponytail band` 로 숨김, 완전 끄기 미확인) | 하네스 docs/plan.md 7차 조건 | 2026-11-05 |
| superpowers 7.0.2 | 플러그인 | 옛 스카우트 | — | 도입됨 | 사용자 | Windows 훅 기동 수정 · 전체 스위트 TDD — 사전 시험 뒤 하네스 마켓에 고정(11-05) | — | 2026-11-09 |
| Claude Code 내장 /verify | 구조 | 옛 스카우트 | — | 보류 | 옛 스카우트 | 앱 실행 확인 스킬 — 하네스 verify(결정론 checks)와 보완 관계로 보이며 대체 불가. 이름 혼동만 확인 | 샘플 프로젝트에서 한 번 돌려 본 뒤 | 2026-11-05 |
| CodeGraph | 도구 | 옛 스카우트 | — | 보류 | 옛 스카우트 | 코드 구조 그래프 MCP(Win 지원 · 자체 측정 수치) — 하네스 graph 와 영역 다름, 설치기가 ~/.claude.json · 권한 변경, 최근 커밋 · 라이선스 미확인 | 코드 탐색 반복 사례가 생김 | 2026-11-09 |
| CLI 2.1.319 권한 수정 | 구조 | 옛 스카우트 | — | 추천 | 옛 스카우트 | Bash deny 우회 3건 수정 — 하네스 deny 정책의 실효성. 주 PC 는 이미 2.1.319(11-09 확인) · 보조 PC 미확인 | 보조 PC 버전 확인 | 2026-11-09 |
| denyInsteadOfPrompting | 구조 | 옛 스카우트 | — | 보류 | 옛 스카우트 | 새 설정 키 · 우리 문제와 연결 기록 없음 | 승인 대기로 멈추는 사례가 생김 | 2026-11-09 |
| Claude Code 2.1.325 | 구조 | cc-changelog | 9 | 판정 없음 | — | worktree 샌드박스 · 스킬 로딩 · 예약 작업 확인 — plan.md:73 와 닿음 | — | 2026-12-21 |
| Claude Code 2.1.323 | 구조 | cc-changelog | 9 | 판정 없음 | — | Bash 권한 검사 수정 · `--settings` 시작 중단 — deny 정책 실효성 | — | 2026-12-21 |
| Claude Code 2.1.321 | 구조 | cc-changelog | 9 | 판정 없음 | — | Windows 시작 속도 · 권한 검사 수정 | — | 2026-12-21 |
| Claude Code 2.1.329 | 구조 | cc-changelog | 9 | 추천 | — | 신뢰 대화상자가 훅 선언 위치를 알림(plan.md:73) · 저장된 예약 작업 재등록 | — | 2026-11-23 |
| Claude Code 2.1.327 | 구조 | cc-changelog | 9 | 추천 | — | Windows 시작 속도 · `--disallowedTools` 괄호 규칙 수정(plan.md:420) | — | 2026-11-23 |
| Claude Code 2.1.326 | 구조 | cc-changelog | 9 | 추천 | — | `--allowedTools` 값 경고(plan.md:420) · 훅 exit 127 안내(plan.md:265) | — | 2026-11-23 |
| Claude Code 2.1.330 | 구조 | cc-changelog | 8 | 추천 | — | SessionStart 환경 변수 수정(plan.md:264·265) · 예약 작업 30일 | — | 2026-11-23 |
| Claude Code 2.1.332 | 구조 | cc-changelog | 9 | 도입됨 | JSeungHyun | 11-30 이미 2.1.332 — 실세션에서 프롬프트 훅 주입 · 압축 정상, 훅 오류 0 · PreSkillShellCommand 는 쓸 곳이 없어 켜지 않음 | — | 2026-12-07 |
| Claude Code 2.1.331 | 구조 | cc-changelog | 8 | 도입됨 | JSeungHyun | 2.1.332 에 포함 — 따로 할 일 없음 | — | 2026-12-07 |
| Claude Code 2.1.337 | 구조 | cc-changelog | 9 | 추천 | — | Windows Git Bash 긴 명령 · 플러그인 즉시 로드(plan.md:253·264·265) | — | 2026-12-07 |
| Claude Code 2.1.336 | 구조 | cc-changelog | 9 | 추천 | — | 플러그인 훅 /reload-plugins 뒤 유지 · Windows 프로세스 정리(plan.md:264·265) | — | 2026-12-07 |
| Claude Code 2.1.335 | 구조 | cc-changelog | 9 | 추천 | — | `Interrupt` 훅 이벤트(plan.md:265 검토) · Windows 긴 Bash 명령 | — | 2026-12-07 |
| Claude Code 2.1.334 | 구조 | cc-changelog | 9 | 추천 | — | 플러그인 SessionStart 훅 누락 수정 · 컴팩션 요약(plan.md:264) | — | 2026-12-07 |
| Claude Code 2.1.333 | 구조 | cc-changelog | 9 | 추천 | — | asyncRewake 상한 · 훅 출력 메모리 폭주 수정(plan.md:265·331) | — | 2026-12-07 |
| Claude Code 2.1.346 | 구조 | cc-changelog | 9 | 추천 | — | Windows PowerShell 5.1 파이프 · 자동 모드가 훅 스크립트 편집 검사(plan.md:265·525) | — | 2026-12-14 |
| Claude Code 2.1.345 | 구조 | cc-changelog | 9 | 추천 | — | 훅 입력 `model` · 비동기 훅 실패 표시 · SessionStart 가 만든 CLAUDE.md(plan.md:264·265) | — | 2026-12-14 |
| Claude Code 2.1.341 | 구조 | cc-changelog | 9 | 추천 | — | Windows PreToolUse 훅 역슬래시 규칙 · 플러그인 로딩 속도(plan.md:265) | — | 2026-12-14 |
| Claude Code 2.1.340 | 구조 | cc-changelog | 9 | 추천 | — | Windows Bash 역슬래시를 Git Bash 에 맞춤 · 훅 기동 속도(plan.md:264·265) | — | 2026-12-14 |
| Claude Code 2.1.339 | 구조 | cc-changelog | 9 | 추천 | — | 플러그인 즉시 로드 · Windows worktree · 임시 경로 긴 이름(plan.md:73) | — | 2026-12-14 |

## 원천 수확
개인 원천(`sources.local.json`)만 — 공통 원천의 수확은 공통 소식지 장부 `digest/ledger.md` 에 있다(2026-11-09 의 공통 원천 줄은 두 층으로 나누며 그리로 옮겼다). 고정 점검을 뺀 개인 원천이 4주 동안 추천 0건이면 보고서가 「빼기」를 제안한다.

| 원천 | 후보 | 추천 | 채택 | 마지막 수확 |
|---|---|---|---|---|
| pinned | 2 | 0 | 0 | 2026-12-21 |

## 개념
개념은 판정하지 않는다(추천이 아니다). 개념은 공통 소식지에서 온다 — 같은 용어를 다시 올리지 않는 기록은 `digest/ledger.md` 이고, 여기는 소식지 개념마다 「내 환경의 어느 자리」(메모)를 남긴다. 근거 등급: 원문 2 · 해설 글 1 · 검색 요약 · 벤더 글 0(⚠️).

| 용어 | 층 | 처음 본 날 | 원문 | 근거 등급 | 메모 |
|---|---|---|---|---|---|
| 하네스 엔지니어링 | 하네스 | 2026-11-09 | 원문 미확인(martinfowler.com 차단) | 1 | 증거=피드백 루프 · graph=컨텍스트 구분을 문서에 적을지 |
| always-on agent(상시 에이전트) | 루프 | 2026-11-16 | https://claude.com/resources/articles/building-always-on-agents | 2 | 하네스 `⏸`(structure.md:169) · 관문 Stop 훅이 「실행 사이에 이어지는 것」 질문을 받음 |
| generator–verifier gap(생성–검증 격차) | 루프 | 2026-11-30 | https://www.anthropic.com/research/migrating-api-to-rust | 2 | 증거 모듈(verify · final-gate · 관문 Stop 훅)이 「검증기」 자리 |
| rule accumulation(규칙 누적) | 하네스 | 2026-12-14 | https://www.anthropic.com/research/multi-agent-governance | 2 | 정본 통합 규칙(plan.md:22) · 기각 목록(plan.md:265)이 규칙 증식을 어떻게 막는지 묻는 자리 |
| information cascade(정보 폭포) | 루프 | 2026-12-14 | https://www.anthropic.com/research/multi-agent-governance | 2 | 증거 모듈(verify · final-gate · 관문 Stop 훅)이 앞선 주장을 결과로 확인하는 자리 |

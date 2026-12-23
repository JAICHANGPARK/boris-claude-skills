<div align="center">

<img src="assets/logo.svg" alt="Boris Workflow Skills logo" width="96" height="96" />

# boris-claude-skills

**Boris Cherny(`@bcherny`)의 Claude Code 사용법 12가지 원칙을 모두 구현한 Claude Code · Google Antigravity · OpenAI Codex 3사 겸용 플러그인 · 스킬 모음.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-orange.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin-4285F4.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![OpenAI Codex Plugin](https://img.shields.io/badge/OpenAI%20Codex-Plugin-10A37F.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Unofficial Community Project](https://img.shields.io/badge/Status-Unofficial-lightgrey.svg)](#-출처-및-면책-조항)

[English](README.md) · **한국어** · [简体中文](README.zh.md) · [日本語](README.ja.md)

</div>

---

> **비공식 커뮤니티 플러그인:** 이 저장소는 Anthropic, Google, OpenAI 또는 Boris Cherny와 공식적으로 제휴·승인·관리되지 않는 오픈소스 커뮤니티 구현체입니다. 2026년 12월 23일 공개된 Boris Cherny(`@bcherny`)의 Claude Code 사용법 스레드에서 영감을 받아 제작했습니다.

---

## 왜 만들었나요?

많은 개발자가 여전히 1년 전 방식으로 에이전트를 사용합니다. 여러 터미널 탭에 체크아웃을 띄워두고 탭을 전환하고, 단계별 체크리스트로 세세하게 지시하고, 명령어 승인마다 *"예, 예, 예"*를 누르고, end-to-end 검증을 건너뜁니다.

`boris-claude-skills`는 **Boris Cherny의 12가지 원칙 전부를 누락 없이** **스킬(Skills)**, **서브에이전트(Agents)**, **상시 규칙(Rules)**, **즉시 사용 가능한 템플릿(Templates)**으로 패키징했습니다. **Claude Code**, **Google Antigravity**, **OpenAI Codex** 세 플랫폼에서 동일하게 사용할 수 있습니다.

- **12/12 원칙 완전 커버:** Projects/Tag 위임, 클라우드 실행, Auto mode, 중첩 `verify` 스킬, 7가지 주간 Routines, 고수준 프롬프팅, MCP 컨텍스트, 원칙/위협 모델 문서, 자동 코드 리뷰·PR stewarding, 최적화 루프, 설명용 아티팩트/영상, 도전적 스코프 및 재시도 로그까지 모두 포함.
- **트리플 플랫폼 네이티브:** `.claude-plugin/`(Claude Code 플러그인 + 마켓플레이스), 루트 `plugin.json` + `rules/AGENTS.md`(Antigravity 네이티브 플러그인), `.codex-plugin/plugin.json` + `.agents/plugins/marketplace.json`(OpenAI Codex 플러그인 + 마켓플레이스)를 모두 지원하며, 13개의 `skills/`, 2개의 `agents/`, `templates/`를 100% 공유합니다.
- **다국어 지원:** 모든 스킬은 사용자의 언어(한국어, 영어, 중국어, 일본어 등)로 응답하며, 문서는 4개 국어로 제공됩니다.

---

## 설치 방법

### 1. Claude Code (플러그인 & 마켓플레이스)

```bash
# 방법 A: Claude Code 내부 마켓플레이스 명령어로 설치
/plugin marketplace add JAICHANGPARK/boris-claude-skills
/plugin install boris-claude-skills@boris-claude-skills-marketplace

# 방법 B: 로컬 클론으로 테스트 실행
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
claude --plugin-dir ./boris-claude-skills
```

### 2. Google Antigravity (네이티브 플러그인)

```bash
# 방법 A: 전역 설치 (모든 워크스페이스에서 사용)
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  ~/.gemini/config/plugins/boris-claude-skills

# 방법 B: 워크스페이스 단위 설치 (팀과 Git으로 공유)
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  .agents/plugins/boris-claude-skills

# 방법 C: 로컬 클론 후 agy CLI로 설치
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
agy plugin install ./boris-claude-skills
```

Antigravity의 **Customizations / Plugins** 화면 또는 아래 CLI 명령어로 언제든 켜고 끌 수 있습니다.

```bash
agy plugin enable boris-claude-skills
agy plugin disable boris-claude-skills
```

### 3. OpenAI Codex (플러그인 & 스킬)

```bash
# 방법 A: Codex Plugin Marketplace CLI로 설치 (추천)
codex plugin marketplace add JAICHANGPARK/boris-claude-skills --ref main
codex plugin add boris-claude-skills@boris-claude-skills-marketplace

# 방법 B: 독립 스킬만 복사해서 설치 (전역 또는 단일 레포)
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
cp -R boris-claude-skills/skills/* ~/.agents/skills/
# (특정 레포에만 적용하려면 ./.agents/skills/ 로 복사)
```

Codex에서는 `$` 접두사로 각 스킬을 바로 호출하거나(`$boris-audit`, `$verify`, `$routines`, `$principles-docs`, `$code-review-steward`, `$optimize-loop`), Codex Desktop의 Plugins Directory에서 설치·관리할 수 있습니다.

### 4. 범용 Skills CLI (`npx skills`)

호환되는 에이전트 도구에 `skills/`만 독립적으로 추가하려면:

```bash
npx skills add JAICHANGPARK/boris-claude-skills
```

### 업데이트

- **Claude Code:** `/plugin update boris-claude-skills`
- **Antigravity (Git 클론):** `git -C ~/.gemini/config/plugins/boris-claude-skills pull` (또는 `.agents/plugins/boris-claude-skills` 경로에서 `git pull`)
- **OpenAI Codex:** `codex plugin marketplace upgrade boris-claude-skills-marketplace`

---

## 12가지 원칙 전체 매핑

| # | Boris Cherny 원칙 | 스킬 (`skills/`) | 함께 제공되는 자산 |
| --- | --- | --- | --- |
| **1** | **95% Projects, 5% Tag** (CLI는 선택) | [`project-delegation`](skills/project-delegation/SKILL.md) | Project 브리프 템플릿 & 병렬 충돌 점검 |
| **2** | **모든 작업을 클라우드에서 실행** (시간/일/주 단위) | [`cloud-readiness`](skills/cloud-readiness/SKILL.md) | 클라우드 마이그레이션 체크리스트 & 로컬 예외 가이드 |
| **3** | **모든 것에 Auto mode 사용** (`/permissions` 학습 루프) | [`auto-permissions`](skills/auto-permissions/SKILL.md) | 최소 권한 `.claude/settings.json` 가이드 |
| **4** | **E2E 자체 검증 수단 제공** (중첩 `verify`) | [`verify`](skills/verify/SKILL.md) | [`web-chrome`](templates/verify/web-chrome-verify.md), [`ios-simulator`](templates/verify/ios-simulator-verify.md), [`docker-service`](templates/verify/docker-service-verify.md) |
| **5** | **Routines 적극 활용** (7가지 주간 유지보수 전부) | [`routines`](skills/routines/SKILL.md) | [`routine-catalog.md`](skills/routines/references/routine-catalog.md), [`routine-runner`](agents/routine-runner.md) |
| **6** | **원하는 것만 말하고 세세하게 지시하지 않기** | [`high-level-prompt`](skills/high-level-prompt/SKILL.md) | 마이크로매니징 진단 & 고수준 프롬프트 리라이팅 |
| **7** | **내 도구와 MCP 연결하기** | [`mcp-context`](skills/mcp-context/SKILL.md) | [`mcp-stack.example.json`](templates/mcp/mcp-stack.example.json) (GitHub, Datadog, Slack, BigQuery, Google Docs) |
| **8** | **제품·디자인 원칙 및 위협 모델 코드 문서화** | [`principles-docs`](skills/principles-docs/SKILL.md) | [`PRODUCT.md`](templates/docs/PRODUCT.md), [`DESIGN.md`](templates/docs/DESIGN.md), [`SECURITY.md`](templates/docs/SECURITY.md) |
| **9** | **코드 리뷰, Stewarding, 승인 자동화** | [`code-review-steward`](skills/code-review-steward/SKILL.md) | [`pr-steward`](agents/pr-steward.md), [`claude-code-review.yml`](templates/ci/claude-code-review.yml) |
| **10** | **Claude로 모든 것 최적화** (CI, 번들, 지연시간) | [`optimize-loop`](skills/optimize-loop/SKILL.md) | [`routine-runner`](agents/routine-runner.md), `verify`(#4) 결합 |
| **11** | **설명용 영상과 아티팩트 자주 요청하기** | [`explain-artifact`](skills/explain-artifact/SKILL.md) | 단일 파일 인터랙티브 HTML 탐색기 & 영상 스토리보드 |
| **12** | **너무 어렵다고 생각하는 일 시키기** | [`ambitious-scope`](skills/ambitious-scope/SKILL.md) | 스코프 확장 사다리 & `docs/FRONTIER-RETRY-LOG.md` 패턴 |

**기본 포함 진단 스킬 & 상시 규칙:**
- **진단 스킬 (3사 공통):** [`skills/boris-audit/SKILL.md`](skills/boris-audit/SKILL.md) — 현재 저장소를 12가지 원칙으로 감사(`✅ Ready` / `⚠️ Partial` / `❌ Missing`)하고 우선순위 Top 3 액션을 제시합니다. Claude Code에서는 `/boris-claude-skills:boris-audit`, Codex에서는 `$boris-audit`, Antigravity에서는 자연어로 호출합니다.
- **상시 규칙 (Antigravity):** [`rules/AGENTS.md`](rules/AGENTS.md) — 원칙 문서 우선 참조, E2E 검증, 근본 원인 수정, MCP 컨텍스트 질문, 측정 기반 최적화 습관을 기본 적용합니다.

---

## 빠른 시작 및 사용 예시

### 1. 현재 레포를 12가지 원칙으로 진단하기

**Claude Code:**
```text
/boris-claude-skills:boris-audit
```

**OpenAI Codex:**
```text
$boris-audit
```

**Antigravity (또는 모든 환경 공통 자연어 요청):**
```text
이 저장소를 Boris Cherny의 12가지 워크플로우 원칙 기준으로 진단해줘.
```

### 2. 중첩 E2E `verify` 스킬 세팅 (#4)

```text
우리 웹 프론트엔드(Chrome 확장/브라우저), iOS 앱(시뮬레이터), API 서버(Docker Compose)용
중첩 .claude/skills/verify/SKILL.md 파일들을 생성해줘.
```

### 3. `PRODUCT.md`, `DESIGN.md`, 위협 모델 `SECURITY.md` 생성 (#8)

```text
이 코드베이스를 바탕으로 docs/PRODUCT.md, docs/DESIGN.md, docs/SECURITY.md(위협 모델과
허용 가능한 리스크 섹션 포함)를 작성하고 CLAUDE.md에 연결해줘.
```

### 4. 7가지 주간 유지보수 Routines 설계 (#5)

`routines` 스킬에는 원문의 7가지 루틴이 모두 들어 있습니다:
1. 죽은 코드 삭제
2. 앱 퍼징으로 크래시 찾기
3. 출시된 실험 / 완료된 피처 플래그 인라인화
4. flaky 테스트 수정 (CI 데이터 기반)
5. CI 속도 최적화
6. 번들 크기 줄이기
7. 문서 최신 상태 유지

요청 예시:
```text
이 레포에 맞는 주간 Routine 스케줄을 요일별로 분산 설계해줘.
Boris 스타일의 고수준 프롬프트와 E2E verify 검증 기준까지 같이 정리해줘.
```

### 5. 노력 수준별 코드 리뷰 & PR Stewarding (#9)

```text
PR #42에 대해 docs/SECURITY.md 기준으로 /code-review high를 돌리고,
CI 실패와 리뷰 코멘트가 모두 해결될 때까지 stewarding 해줘.
```

### 6. 측정 기반 최적화 루프 (#10)

```text
90 percentile CI 시간을 5분 미만으로 최적화하고 빠지는 테스트가 없는지 검증해줘.
목표를 달성할 때까지 측정-수정-검증을 반복하고, 이후 주간 Routine으로 등록할 수 있게 정리해줘.
```

### 7. 마이크로매니징 프롬프트 개선 및 스코프 확장 (#6 & #12)

```text
아래 프롬프트를 고수준의 결과 중심 프롬프트로 바꾸고,
핵심 아키텍처 결정만 내가 검토하는 전체 시스템 스코프로 확장해줘:
"tests/unit/ 테스트를 5번 실행해서 results.txt에 저장하고..."
```

---

## 디렉터리 구조

```text
boris-claude-skills/
├── plugin.json                              # Antigravity 네이티브 플러그인 매니페스트
├── .claude-plugin/
│   ├── plugin.json                          # Claude Code 플러그인 매니페스트
│   └── marketplace.json                     # Claude Code 마켓플레이스 카탈로그
├── .codex-plugin/
│   └── plugin.json                          # OpenAI Codex 플러그인 오버레이 매니페스트
├── .agents/
│   └── plugins/
│       └── marketplace.json                 # OpenAI Codex 마켓플레이스 카탈로그
├── assets/
│   └── logo.svg                             # 플러그인 아이콘 (라이트/다크 겸용)
├── rules/
│   └── AGENTS.md                            # Antigravity 상시 운영 규칙
├── agents/
│   ├── pr-steward.md                        # 자율 PR steward 서브에이전트 (#9)
│   └── routine-runner.md                    # 유지보수 & 최적화 실행 서브에이전트 (#5, #10)
├── skills/
│   ├── boris-audit/SKILL.md                 # 12원칙 저장소 진단 & 온보딩 스킬
│   ├── project-delegation/SKILL.md          # #1  95% Projects, 5% Tag
│   ├── cloud-readiness/SKILL.md             # #2  클라우드 실행 준비
│   ├── auto-permissions/SKILL.md            # #3  Auto mode & /permissions
│   ├── verify/SKILL.md                      # #4  중첩 E2E 검증
│   ├── routines/
│   │   ├── SKILL.md                         # #5  주간 Routines
│   │   └── references/routine-catalog.md    #     7가지 표준 루틴 카탈로그
│   ├── high-level-prompt/SKILL.md           # #6  결과 중심 프롬프팅
│   ├── mcp-context/SKILL.md                 # #7  도구 & MCP 컨텍스트
│   ├── principles-docs/SKILL.md             # #8  PRODUCT / DESIGN / SECURITY 문서
│   ├── code-review-steward/SKILL.md         # #9  리뷰, Stewarding & 승인
│   ├── optimize-loop/SKILL.md               # #10 측정 기반 최적화 루프
│   ├── explain-artifact/SKILL.md            # #11 설명용 영상 & 아티팩트
│   └── ambitious-scope/SKILL.md             # #12 도전적 스코프 & 재시도 로그
├── templates/
│   ├── docs/                                # PRODUCT.md, DESIGN.md, SECURITY.md
│   ├── verify/                              # web-chrome, ios-simulator, docker-service
│   ├── mcp/mcp-stack.example.json           # 플레이스홀더 전용 MCP 설정 (${ENV_VAR})
│   └── ci/claude-code-review.yml            # GitHub Actions 코드 리뷰 워크플로우
├── README.md                                # 영문 문서
├── README.ko.md                             # 한국어 문서
├── README.zh.md                             # 중국어 간체 문서
├── README.ja.md                             # 일본어 문서
└── LICENSE                                  # MIT 라이선스
```

---

## 로컬 검증

수정 후 아래 명령어로 세 플랫폼의 매니페스트를 모두 검증할 수 있습니다.

```bash
# JSON 문법 검증
jq . plugin.json .claude-plugin/plugin.json .claude-plugin/marketplace.json .codex-plugin/plugin.json .agents/plugins/marketplace.json templates/mcp/mcp-stack.example.json > /dev/null

# Claude Code 플러그인 & 마켓플레이스 검증
claude plugin validate .
claude plugin validate .claude-plugin/plugin.json
claude plugin validate .claude-plugin/marketplace.json

# Antigravity 네이티브 플러그인 검증 (strict — 경고/에러 0건)
agy plugin validate . --strict

# OpenAI Codex 검증 (격리된 임시 CODEX_HOME 사용)
TMP_CODEX_HOME=$(mktemp -d)
CODEX_HOME="$TMP_CODEX_HOME" codex plugin marketplace add "$(pwd)"
CODEX_HOME="$TMP_CODEX_HOME" codex plugin list
CODEX_HOME="$TMP_CODEX_HOME" codex plugin add boris-claude-skills@boris-claude-skills-marketplace
rm -rf "$TMP_CODEX_HOME"
```

> **참고:** `agy plugin validate . --strict`는 **경고 0건 / 에러 0건**으로 통과하며, Codex도 격리된 `CODEX_HOME`에서 정상 설치됩니다. `claude plugin validate`는 플러그인 이름에 `claude`가 포함된 것에 대한 예상 가능한 경고 1건만 표시하고 종료 코드 `0`으로 통과합니다.

---

## 보안 안내

- `templates/mcp/mcp-stack.example.json`에는 **실제 토큰이 없는 `${ENV_VAR}` 플레이스홀더**만 포함되어 있습니다.
- 어떤 스킬도 보안 제어, 권한 검사, CI 가드레일을 우회하도록 지시하지 않습니다.

---

## 출처 및 면책 조항

- **원문 스레드:** Boris Cherny(`@bcherny`), 2026년 12월 23일 — [x.com/bcherny/status/2135821781680509089](https://x.com/bcherny/status/2135821781680509089)
- **자동 코드 리뷰 & Stewarding 참고 글:** [t.co/qozYphSZ5k](https://t.co/qozYphSZ5k)
- 본 프로젝트는 학습 및 생산성 향상을 위한 **비공식 커뮤니티 플러그인**이며, Anthropic, Google, OpenAI, Boris Cherny와 공식적인 관련이 없습니다.

## 기여하기

개선 제안, 버그 리포트, 추가 E2E 검증 템플릿 PR은 언제든 환영합니다!

## 라이선스

[MIT License](LICENSE) © 2026 [JAICHANGPARK](https://github.com/JAICHANGPARK)

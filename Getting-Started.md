# Getting Started: 새로운 개발 시작하기

환영합니다! 이 가이드는 AI Orchestrator Framework를 처음 접하는 개발자를 위한 종합 온보딩 문서입니다.

---

## 목차

1. [프레임워크 개요](#1-프레임워크-개요)
2. [핵심 원칙 (4가지)](#2-핵심-원칙-4가지)
3. [3단계 에이전트 시스템](#3-3단계-에이전트-시스템)
4. [스킬 시스템](#4-스킬-시스템)
5. [워크플로우](#5-워크플로우)
6. [프로젝트 디렉토리 구조](#6-프로젝트-디렉토리-구조)
7. [신규 프로젝트 시작 방법](#7-신규-프로젝트-시작-방법)
8. [문서 읽는 순서](#8-문서-읽는-순서)
9. [템플릿 파일 설명](#9-템플릿-파일-설명)
10. [승인 레벨 (L1-L4)](#10-승인-레벨-l1-l4)
11. [신규 개발자 온보딩 체크리스트](#11-신규-개발자-온보딩-체크리스트)
12. [실제 사용 시나리오](#12-실제-사용-시나리오)
13. [주요 파일 위치 정리](#13-주요-파일-위치-정리)
14. [핵심 요약](#14-핵심-요약)

---

## 1. 프레임워크 개요

**AI Orchestrator Framework**는 AI가 개발의 전 과정을 수행하고, 사용자(개발자)가 오케스트레이터로서 감독하는 협업 체계입니다.

### 왜 필요한가?

- AI가 코드를 작성하되, **모든 단계에서 사용자 승인이 필수**
- 자동 테스트와 Self-healing을 통한 **품질 보증**
- 모든 규칙을 문서로 명시해 AI가 **일관되게 따를 수 있도록 구조화**
- 맥락 중심 설계로 **AI가 전체 시스템을 이해**

### 어떻게 작동하는가?

```
사용자 요청
    ↓
Planner Agent (계획 수립)
    ↓
[사용자 승인 대기]
    ↓
Coder Agent (구현)
    ↓
자동 검증 (타입/린트/테스트)
    ↓
Reviewer Agent (리뷰)
    ↓
커밋/PR 생성
```

---

## 2. 핵심 원칙 (4가지)

| # | 원칙 | 설명 | 실제 적용 |
|---|------|------|---------|
| 1 | **명확한 규칙** | 모호한 명령 금지, 모든 규칙을 문서화 | [[CLAUDE]] 및 [[Conventions]]에 규칙 기록 |
| 2 | **자동화된 검증** | AI 결과물은 자동 테스트로 검증 | [[CI-Pipeline]]이 타입체크, 린트, 테스트 자동 실행 |
| 3 | **승인 기반 실행** | AI 계획 → 사용자 승인 → 실행 | 모든 계획 단계에서 사용자 승인 필수 |
| 4 | **맥락 중심** | AI가 전체 시스템을 이해할 수 있는 구조 | docs/ 폴더와 CLAUDE.md로 시스템 전체 맥락 제공 |

---

## 3. 3단계 에이전트 시스템

프레임워크는 전문화된 3개의 AI 에이전트가 순차적으로 협력합니다.

### 3.1 Planner Agent (계획가)

상세: [[Planner-Agent]]

- **모델**: Claude Opus (최강력)
- **역할**: 사용자 요청 분석 → 코드베이스 탐색 → 영향 범위 파악 → 단계별 계획 수립
- **입력**: 사용자의 자연어 요청
- **출력**: 구조화된 계획 ([[PLAN-TEMPLATE]] 참고)
- **제약**: 읽기 전용, 코드 작성 불가
- **트리거**: `/plan` 명령 또는 새 기능 요청

**출력 형식 예시**:
```markdown
## 작업 계획: 프로필 페이지 추가

### 목표
사용자가 자신의 프로필을 조회하고 수정할 수 있는 페이지 구현

### 영향 파일
| 파일 | 변경 유형 | 설명 |
|------|----------|------|
| src/pages/profile.tsx | 신규 | 프로필 페이지 컴포넌트 |
| src/routes/index.ts | 수정 | 라우트 추가 |

### 단계별 계획
1. Phase 1: 기본 구조 설계
2. Phase 2: 기능 구현
3. Phase 3: 테스트 및 검증

### 승인 요청
위 계획을 진행해도 될까요? (Y/N)
```

### 3.2 Coder Agent (개발자)

상세: [[Coder-Agent]]

- **모델**: Claude Sonnet (균형잡힌)
- **역할**: 승인된 계획에 따라 코드 작성 → 테스트 포함 → 자동 검증
- **입력**: 승인된 계획
- **출력**: 구현된 코드 + 테스트 코드 + 검증 결과
- **제약**: 계획 범위 내만 구현, 테스트 필수
- **Self-healing**: 테스트 실패 시 자동으로 최대 3회까지 수정 시도

**검증 항목**:
- 타입 체크 (TypeScript)
- 린트 검사
- 단위 테스트
- 커버리지 80% 이상

### 3.3 Reviewer Agent (코드 리뷰어)

상세: [[Reviewer-Agent]]

- **모델**: Claude Sonnet
- **역할**: 코드 품질 검증 → 보안 검사 → 성능 분석 → 개선 제안
- **입력**: 변경된 코드
- **출력**: 리뷰 리포트 (승인/조건부 승인/재작업 필요)
- **검사 항목**:
  - 코드 가독성 및 구조
  - 보안 취약점 (SQL Injection, XSS, CSRF, 인증/인가)
  - 성능 이슈 (N+1 쿼리, 메모리 누수)
  - 테스트 커버리지

---

## 4. 스킬 시스템

재사용 가능한 작업 명령어들:

| 스킬 | 명령어 | 용도 | Wiki |
|------|--------|------|------|
| **Interview** | `/interview` | 요구사항 수집 및 명확화 | [[Interview-Skill]] |
| **Commit** | `/commit` | Git 커밋 메시지 작성 및 커밋 | [[Commit-Skill]] |
| **Test** | `/test` | 테스트 실행 및 결과 분석 | [[Test-Skill]] |
| **Review-PR** | `/review-pr` | Pull Request 생성 및 리뷰 | [[Review-PR-Skill]] |
| **Deploy** | `/deploy` | 배포 프로세스 (staging/production) | [[Deploy-Skill]] |
| **Docs** | `/docs` | 문서 자동 생성 | [[Docs-Skill]] |

---

## 5. 워크플로우

상세: [[Feature-Development-Workflow]]

### 기본 흐름

```
사용자 요청
    ↓
[Phase 1] /interview (요구사항 수집) - 선택사항
    ↓
[Phase 2] Planner Agent (계획 수립)
    ↓
[Phase 3] 사용자 승인 대기
    ├─ 승인 → Phase 4
    ├─ 수정 요청 → Phase 2로 복귀
    └─ 거부 → 종료
    ↓
[Phase 4] Coder Agent (구현)
    ↓
[Phase 5] /test (자동 검증)
    ├─ 실패 → Self-healing (최대 3회)
    └─ 성공 → Phase 6
    ↓
[Phase 6] Reviewer Agent (코드 리뷰)
    ├─ 승인 → Phase 7
    ├─ 조건부 승인 → Coder 수정 후 재리뷰
    └─ 재작업 필요 → Coder 수정 후 재리뷰
    ↓
[Phase 7] /commit (커밋)
    ↓
[Phase 8] /review-pr (PR 생성)
    ↓
[Phase 9] /deploy (배포) - 선택사항
```

---

## 6. 프로젝트 디렉토리 구조

```
claude-code-auto/
├── CLAUDE.md                    # ★ 가장 먼저 읽어야 할 파일 (AI 진입점)
├── README.md                    # 프로젝트 개요
│
├── agents/                      # 에이전트 정의
│   ├── planner/AGENT.md        # Planner 에이전트
│   ├── coder/AGENT.md          # Coder 에이전트
│   └── reviewer/AGENT.md       # Reviewer 에이전트
│
├── skills/                      # 스킬(작업 명령어) 정의
│   ├── interview/SKILL.md
│   ├── commit/SKILL.md
│   ├── test/SKILL.md
│   ├── review-pr/SKILL.md
│   ├── deploy/SKILL.md
│   └── docs/SKILL.md
│
├── workflows/                   # 워크플로우 정의
│   ├── feature-development.md  # 기능 개발 워크플로우
│   └── approval-flow.md        # 승인 체계
│
├── docs/                        # 문서 (모든 규칙과 가이드)
│   ├── ai-orchestrator.md      # 4대 역할 상세
│   ├── architecture.md         # 시스템 구조
│   ├── conventions.md          # 코딩 규칙
│   ├── workflow.md             # 워크플로우 상세
│   ├── FAQ.md                  # 초보 개발자 FAQ
│   └── templates/              # 문서 템플릿
│       ├── PLAN-TEMPLATE.md    # 계획 템플릿
│       ├── SKILL-TEMPLATE.md   # 스킬 정의 템플릿
│       └── AGENT-TEMPLATE.md   # 에이전트 정의 템플릿
│
├── .github/                     # GitHub 자동화
│   ├── workflows/              # CI/CD 파이프라인
│   │   ├── ci.yml             # 코드 품질, 테스트, 빌드, 보안
│   │   ├── self-healing.yml    # 테스트 실패 시 자동 수정
│   │   ├── pr-validation.yml   # PR 검증
│   │   └── release.yml         # 자동 버전 관리
│   └── PULL_REQUEST_TEMPLATE.md
│
├── src/                        # 소스 코드
├── tests/                      # 테스트 코드
└── package.json               # 개발 명령어 정의
```

---

## 7. 신규 프로젝트 시작 방법

### 방법 1: 이 프로젝트 자체로 개발 (CLI 도구로 사용)

```bash
# 1. 저장소 클론
git clone https://github.com/krdn/claude-code-auto.git
cd claude-code-auto

# 2. 의존성 설치
npm install

# 3. 빌드
npm run build

# 4. CLI로 작업 시작
npx ai-orchestrator run "새 기능 추가"
```

**사용 시나리오:**
- 이 프레임워크 자체를 개선하거나 확장
- CLI 도구로 다른 프로젝트를 관리

### 방법 2: 새 프로젝트에 프레임워크 적용 ⭐ (권장)

이 방법은 **기존 또는 신규 프로젝트**에 AI Orchestrator의 방법론을 적용하는 것입니다.

#### Step 1: 필수 파일 복사

```
your-project/
├── CLAUDE.md                    # ★ 가장 중요 - 복사 후 커스터마이징
├── docs/
│   ├── ai-orchestrator.md       # 프레임워크 가이드 (그대로 복사)
│   ├── architecture.md          # 프로젝트에 맞게 수정 필요
│   ├── conventions.md           # 프로젝트에 맞게 수정 필요
│   ├── workflow.md              # 그대로 복사
│   ├── FAQ.md                   # 그대로 복사
│   └── templates/               # 그대로 복사
├── agents/                      # 그대로 복사
├── skills/                      # 그대로 복사
├── workflows/                   # 그대로 복사
└── .github/workflows/           # CI/CD - 프로젝트에 맞게 조정
```

#### Step 2: CLAUDE.md 커스터마이징 (필수!)

**CLAUDE.md는 AI가 가장 먼저 읽는 파일**이므로 프로젝트에 맞게 수정:

```markdown
# CLAUDE.md

> [프로젝트 이름] - AI Orchestrator Framework 기반

## Quick Start

```bash
# 프로젝트별 초기 설정 명령어
npm install
npm run dev
```

## Core Principles

1. **명확한 규칙** - [프로젝트 특성 반영]
2. **자동화된 검증** - [프로젝트의 테스트 전략]
3. **승인 기반 실행** - [승인 레벨 정의]
4. **맥락 중심** - [프로젝트 도메인 지식]

## Development Commands

```bash
npm test              # 테스트
npm run lint          # 린트
npm run type-check    # 타입 체크
npm run build         # 빌드
```

## Constraints (제약 조건)

### 금지 사항
- [프로젝트별 금지사항]
- 예: "직접 DB 프로덕션 접근 금지"

### 필수 사항
- [프로젝트별 필수사항]
- 예: "모든 API는 인증 미들웨어 필수"
```

#### Step 3: architecture.md 수정

**프로젝트의 실제 구조를 반영**

#### Step 4: conventions.md 수정

**프로젝트의 코딩 규칙 정의**

#### Step 5: Claude Code에서 사용

```bash
# Claude Code 시작
claude

# 첫 작업 시작
"사용자 인증 기능을 추가해줘"

# Claude Code가 자동으로:
# 1. CLAUDE.md 읽기
# 2. Planner Agent로 계획 수립
# 3. 승인 대기
# 4. Coder Agent로 구현
# 5. Reviewer Agent로 리뷰
```

---

## 8. 문서 읽는 순서

### 초보자 경로 (필수 문서, 약 1.5-2시간)

```
[[CLAUDE]] (5분)
   ↓
[[AI-Orchestrator]] (15분) - 4대 역할 이해
   ↓
[[Architecture]] (10분) - 시스템 구조
   ↓
[[Planner-Agent]] (10분)
   ↓
[[Coder-Agent]] (10분)
   ↓
[[Reviewer-Agent]] (10분)
   ↓
[[Conventions]] (20분) - 코딩 규칙
   ↓
[[Feature-Development-Workflow]] (20분) - 작업 흐름
```

**총 필독 시간: 약 1.5-2시간**

### 고급 사용자 경로

필수 문서를 완료한 후:
- [[Approval-Flow]] - 승인 체계 상세
- [[CI-Pipeline]] - CI/CD 구성
- [[Self-Healing]] - 자동 복구 시스템
- [[Verification-Scripts]] - 검증 스크립트
- 개별 스킬 상세 문서

---

## 9. 템플릿 파일 설명

### 9.1 PLAN-TEMPLATE

[[PLAN-TEMPLATE]] - Planner Agent가 생성하는 계획의 표준 형식

### 9.2 SKILL-TEMPLATE

[[SKILL-TEMPLATE]] - 새로운 스킬(작업 명령어) 정의 시 사용하는 템플릿

### 9.3 AGENT-TEMPLATE

[[AGENT-TEMPLATE]] - 새로운 에이전트 추가 시 사용하는 템플릿

---

## 10. 승인 레벨 (L1-L4)

상세: [[Approval-Flow]]

변경의 중요도에 따라 다른 승인 절차:

| 레벨 | 대상 | 승인 방식 | 예시 |
|------|------|----------|------|
| **L1** | 일반 코드 변경 | 자동 승인 (테스트 통과 시) | 버그 수정, 단순 기능 추가 |
| **L2** | 아키텍처 변경 | 사용자 명시적 승인 필요 | DB 스키마 변경, API 구조 변경 |
| **L3** | 보안 관련 변경 | 사용자 + 리뷰어 승인 | 인증/인가 로직 변경 |
| **L4** | 프로덕션 배포 | 사용자 + 관리자 승인 | 프로덕션 배포 |

---

## 11. 신규 개발자 온보딩 체크리스트

### 1단계: 프레임워크 이해 (1-2시간)
- [ ] CLAUDE.md 읽기 (5분)
- [ ] [[AI-Orchestrator]] 읽기 (15분)
- [ ] [[Architecture]] 읽기 (15분)
- [ ] 핵심 개념 정리 (30분)

### 2단계: 에이전트와 스킬 이해 (1시간)
- [ ] [[Planner-Agent]] 읽기
- [ ] [[Coder-Agent]] 읽기
- [ ] [[Reviewer-Agent]] 읽기
- [ ] skills/ 폴더 구경 (간단히)

### 3단계: 규칙과 컨벤션 숙지 (1시간)
- [ ] [[Conventions]] 읽기
- [ ] [[Workflow]] 읽기
- [ ] [[Feature-Development-Workflow]] 읽기

### 4단계: 프로젝트 설정 (1-2시간)
- [ ] 프로젝트 구조 파악
- [ ] CLAUDE.md 커스터마이징
- [ ] 초기 코드베이스 분석

### 5단계: 첫 작업 실행 (1-2시간)
- [ ] 간단한 기능 추가 계획 수립
- [ ] `/interview` 명령 실행 (선택)
- [ ] Planner Agent 워크플로우 경험
- [ ] 계획 리뷰 및 승인
- [ ] Coder Agent 실행 관찰
- [ ] 테스트 및 리뷰 완료

### 6단계: 팀 워크플로우 이해
- [ ] 팀의 CLAUDE.md 규칙 리뷰
- [ ] 팀의 코딩 컨벤션 확인
- [ ] 승인 레벨 및 프로세스 이해
- [ ] CI/CD 파이프라인 이해

---

## 12. 실제 사용 시나리오

### 시나리오: "사용자 프로필 페이지를 추가해주세요"

**Step 1: 요구사항 명확화**
```bash
/interview
# → 필요한 정보를 AI가 질문
# → "프로필에서 수정할 수 있어야 하나?", "권한 체크 필요?" 등
```

**Step 2: 계획 수립**
```bash
# Claude Code에서
"사용자 프로필 페이지 추가"
# → Planner Agent가 계획 수립
# → 영향 파일, 단계별 작업, 리스크 분석 제시
```

**Step 3: 계획 검토 및 승인**
```
사용자가 계획을 검토
- 목표가 명확한가?
- 범위가 적절한가?
- 리스크가 관리 가능한가?

승인 선택:
Y: 계획 확정, 다음 단계로
N: 계획 수정 요청
X: 작업 취소
```

**Step 4: 구현**
```
Coder Agent가 자동으로:
1. 프로필 페이지 컴포넌트 생성
2. API 함수 작성
3. 라우트 등록
4. 테스트 코드 작성
5. 타입 체크, 린트, 테스트 실행
6. 실패 시 자동 수정 시도 (최대 3회)
```

**Step 5: 코드 리뷰**
```
Reviewer Agent가:
- 코드 품질 검사 (85/100 점수)
- 보안 검사 (통과)
- 성능 검사 (통과)
- 개선 제안 (스켈레톤 UI 추가 권장)

결론: ✅ 승인
```

**Step 6: 커밋 및 PR**
```bash
/commit
# → Conventional Commits 형식 메시지 작성
# → feat(profile): 사용자 프로필 페이지 추가

/review-pr
# → PR 생성, 요약 자동 작성
```

**Step 7: 배포 (선택)**
```bash
/deploy staging
# → Staging 환경에 배포

/deploy production
# → Production 환경에 배포
```

---

## 13. 주요 파일 위치 정리

| 문서 | Wiki | 우선순위 | 읽는 시간 |
|------|------|---------|---------|
| CLAUDE.md | [[CLAUDE]] | ★★★ 필독 | 5분 |
| AI Orchestrator Guide | [[AI-Orchestrator]] | ★★★ 필독 | 15분 |
| Architecture | [[Architecture]] | ★★★ 필독 | 20분 |
| Conventions | [[Conventions]] | ★★ 중요 | 20분 |
| Workflow | [[Workflow]] | ★★ 중요 | 15분 |
| Planner Agent | [[Planner-Agent]] | ★★ 중요 | 10분 |
| Coder Agent | [[Coder-Agent]] | ★★ 중요 | 10분 |
| Reviewer Agent | [[Reviewer-Agent]] | ★★ 중요 | 10분 |
| Feature Development Workflow | [[Feature-Development-Workflow]] | ★ 참고 | 15분 |
| Plan Template | [[PLAN-TEMPLATE]] | ★ 참고 | 5분 |
| Skill Template | [[SKILL-TEMPLATE]] | ★ 참고 | 5분 |
| Agent Template | [[AGENT-TEMPLATE]] | ★ 참고 | 5분 |

**총 학습 시간: 약 3-4시간 (예제 및 실습 포함)**

---

## 14. 핵심 요약

이 프레임워크는 **매우 잘 설계된 AI 협업 개발 시스템**입니다.

### 장점
1. 명확하고 체계적인 아키텍처
2. 높은 수준의 문서화
3. 실제로 바로 적용 가능한 템플릿
4. 자동화된 품질 보증 ([[Self-Healing]])
5. 사용자(개발자) 중심의 승인 프로세스

### 3가지만 기억하세요

1. **CLAUDE.md를 먼저 읽기** - AI가 이 파일을 읽고 프로젝트를 이해합니다
2. **계획 → 승인 → 실행 순서 지키기** - 모든 작업은 사용자 승인 후 실행됩니다
3. **테스트 없는 코드 금지** - 품질을 보장하기 위해 테스트는 필수입니다

### 신규 개발자 추천 학습 경로

```
[[CLAUDE]] (5분)
    ↓
[[AI-Orchestrator]] (15분)
    ↓
[[Architecture]] (20분)
    ↓
agents/ 폴더 (30분)
    ↓
[[Conventions]] & [[Workflow]] (35분)
    ↓
실제 프로젝트 적용 (1-2시간)
```

**전체 소요 시간: 약 2-3시간**

---

## 다음 단계

### 필독 문서
- [[CLAUDE]] - 핵심 규칙 및 진입점
- [[AI-Orchestrator]] - 4대 역할 상세
- [[Architecture]] - 시스템 구조

### 실습
1. 간단한 기능 추가 계획 수립
2. Planner → Coder → Reviewer 워크플로우 경험
3. 첫 커밋 및 PR 생성

### 도움이 필요하신가요?
- [GitHub Repository](https://github.com/krdn/claude-code-auto)
- [Issues](https://github.com/krdn/claude-code-auto/issues)
- [Discussions](https://github.com/krdn/claude-code-auto/discussions)

---

**이 시스템을 마스터하면, AI를 효과적인 개발 팀원으로 활용하면서도 품질과 안정성을 동시에 확보할 수 있습니다.** 🚀

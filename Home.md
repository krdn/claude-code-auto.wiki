# AI Orchestrator Framework

> Claude Code 중심의 AI 워크플로우 프레임워크

이 프레임워크는 AI가 개발의 전 과정을 수행하고, 사용자가 오케스트레이터로서 감독하는 협업 체계입니다.

---

## Quick Navigation

### Core Documents
- [[CLAUDE]] - 핵심 규칙 (진입점)
- [[AI-Orchestrator]] - 4대 역할 정의

### Architecture & Design
- [[Architecture]] - 시스템 구조
- [[Conventions]] - 코딩 규칙
- [[Workflow]] - 작업 흐름 가이드

### Templates
- [[SKILL-TEMPLATE]] - Skill 정의 템플릿
- [[AGENT-TEMPLATE]] - Agent 정의 템플릿
- [[PLAN-TEMPLATE]] - 계획 문서 템플릿

---

## Core Principles

| # | 원칙 | 설명 |
|---|------|------|
| 1 | **명확한 규칙** | 모호한 명령 금지, 모든 규칙을 문서화 |
| 2 | **자동화된 검증** | AI 결과물은 자동 테스트로 검증 |
| 3 | **승인 기반 실행** | AI 계획 → 사용자 승인 → 실행 |
| 4 | **맥락 중심** | AI가 전체 시스템을 이해할 수 있는 구조 |

---

## Workflow Overview

```
사용자 요청
    ↓
Planner Agent (계획 수립)
    ↓
[사용자 승인]
    ↓
Coder Agent (구현)
    ↓
자동 검증 (테스트/린트)
    ↓
Reviewer Agent (리뷰)
    ↓
커밋/PR 생성
```

---

## Getting Started

1. 이 저장소를 복사하여 새 프로젝트에 적용
2. `CLAUDE.md`를 프로젝트에 맞게 커스터마이징
3. Agent와 Skill 정의 추가
4. CI/CD 파이프라인 설정

---

## Project Structure

```
├── CLAUDE.md                 # 핵심 규칙 (진입점)
├── docs/
│   ├── ai-orchestrator.md    # 4대 역할 정의
│   ├── architecture.md       # 시스템 구조
│   ├── conventions.md        # 코딩 규칙
│   ├── workflow.md           # 워크플로우 가이드
│   └── templates/            # 문서 템플릿
├── agents/                   # Agent 정의
├── skills/                   # Skill 정의
├── workflows/                # 워크플로우 정의
├── verification/             # 검증 스크립트
└── .github/workflows/        # CI/CD 파이프라인
```

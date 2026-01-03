# AI Orchestrator Framework

> Claude Code 중심의 AI 워크플로우 프레임워크

이 프레임워크는 AI가 개발의 전 과정을 수행하고, 사용자가 오케스트레이터로서 감독하는 협업 체계입니다.

---

## Quick Navigation

### 🚀 Getting Started
- [[Getting-Started]] - 새로운 개발을 시작하는 방법 (필독!)

### Core Documents
- [[CLAUDE]] - 핵심 규칙 (진입점)
- [[AI-Orchestrator]] - 4대 역할 정의

### Architecture & Design
- [[Architecture]] - 시스템 구조
- [[Conventions]] - 코딩 규칙
- [[Workflow]] - 작업 흐름 가이드

### Agents
- [[Planner-Agent]] - 계획 수립 에이전트
- [[Coder-Agent]] - 코드 작성 에이전트
- [[Reviewer-Agent]] - 코드 리뷰 에이전트

### Skills
- [[Interview-Skill]] - 기획 인터뷰
- [[Commit-Skill]] - Git 커밋
- [[Test-Skill]] - 테스트 실행
- [[Review-PR-Skill]] - PR 생성 및 리뷰
- [[Deploy-Skill]] - 배포
- [[Docs-Skill]] - 문서 생성

### Workflows
- [[Feature-Development-Workflow]] - 기능 개발 워크플로우
- [[Approval-Flow]] - 승인 체계

### Templates
- [[SKILL-TEMPLATE]] - Skill 정의 템플릿
- [[AGENT-TEMPLATE]] - Agent 정의 템플릿
- [[PLAN-TEMPLATE]] - 계획 문서 템플릿

### CI/CD & Verification
- [[CI-Pipeline]] - CI 파이프라인 구성
- [[Self-Healing]] - 자동 복구 시스템
- [[Verification-Scripts]] - 검증 스크립트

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
┌─────────────────────────────────────────────────────────┐
│                    Feature Development                   │
├─────────────────────────────────────────────────────────┤
│  /interview  →  Planner  →  [승인]  →  Coder            │
│                                           ↓              │
│                                        /test             │
│                                           ↓              │
│                                       Reviewer           │
│                                           ↓              │
│                                       /commit            │
│                                           ↓              │
│                                      /review-pr          │
│                                           ↓              │
│                                       /deploy            │
└─────────────────────────────────────────────────────────┘
```

---

## Getting Started

**새로 시작하시나요?** [[Getting-Started|상세 온보딩 가이드]]를 먼저 읽어보세요! 🎓

Quick Steps:
1. 이 저장소를 복사하여 새 프로젝트에 적용
2. `CLAUDE.md`를 프로젝트에 맞게 커스터마이징
3. Agent와 Skill 정의 추가
4. CI/CD 파이프라인 설정

---

## Commands Reference

| 명령어 | 용도 |
|--------|------|
| `/interview` | 요구사항 수집 인터뷰 |
| `/plan` | 작업 계획 수립 |
| `/test` | 테스트 실행 |
| `/commit` | Git 커밋 |
| `/review-pr` | PR 생성/리뷰 |
| `/deploy` | 배포 |
| `/docs` | 문서 생성 |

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
├── agents/
│   ├── planner/              # 계획 수립 Agent
│   ├── coder/                # 코드 작성 Agent
│   └── reviewer/             # 코드 리뷰 Agent
├── skills/
│   ├── interview/            # 기획 인터뷰
│   ├── commit/               # Git 커밋
│   ├── test/                 # 테스트 실행
│   ├── review-pr/            # PR 생성/리뷰
│   ├── deploy/               # 배포
│   └── docs/                 # 문서 생성
├── workflows/                # 워크플로우 정의
├── verification/             # 검증 스크립트
└── .github/workflows/        # CI/CD 파이프라인
```

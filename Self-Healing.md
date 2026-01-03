# Self-Healing

> CI 실패 시 자동 복구 시스템

---

## Overview

Self-Healing 시스템은 CI 파이프라인 실패 시 자동으로 문제를 분석하고 수정을 시도합니다.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Self-Healing Flow                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   CI Pipeline 실패                                                       │
│        ↓                                                                 │
│   ┌─────────────┐                                                       │
│   │ 에러 분석   │ → 실패한 Job/Step 식별                                │
│   └──────┬──────┘                                                       │
│          ↓                                                               │
│   ┌─────────────────────────────────────┐                               │
│   │          자동 수정 가능?             │                               │
│   ├──────────────┬──────────────────────┤                               │
│   │     Yes      │         No           │                               │
│   │      ↓       │          ↓           │                               │
│   │  자동 수정   │     이슈 생성        │                               │
│   │      ↓       │                      │                               │
│   │    커밋      │                      │                               │
│   │      ↓       │                      │                               │
│   │  CI 재실행  │                      │                               │
│   └──────────────┴──────────────────────┘                               │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 트리거

```yaml
on:
  # CI 실패 시 자동 트리거
  workflow_run:
    workflows: ["CI Pipeline"]
    types: [completed]

  # 수동 트리거
  workflow_dispatch:
    inputs:
      issue_number:
        description: 'Issue number to fix'
        required: false
```

---

## 에러 유형별 처리

### 자동 수정 가능

| 에러 유형 | 수정 명령 | 처리 |
|-----------|----------|------|
| Lint | `npm run lint:fix` | 자동 수정 후 커밋 |
| Format | `npm run format` | 자동 수정 후 커밋 |

### 자동 수정 불가

| 에러 유형 | 처리 |
|-----------|------|
| Type | 이슈 생성, 사용자 개입 필요 |
| Test | 이슈 생성, 사용자 개입 필요 |
| Build | 이슈 생성, 사용자 개입 필요 |

---

## Jobs

### 1. analyze-failure

**목적:** CI 실패 원인 분석

**조건:** `workflow_run.conclusion == 'failure'`

**출력:**
- `should_fix`: 자동 수정 시도 여부
- `error_type`: 에러 유형 (lint/type/test/unknown)
- `error_details`: 상세 정보

---

### 2. auto-fix

**목적:** 자동 수정 시도

**조건:** `should_fix == 'true'`

**단계:**
1. Checkout (실패한 브랜치)
2. Install dependencies
3. Run lint:fix
4. Commit and push

---

### 3. notify

**목적:** 결과 알림

**조건:** 항상 실행 (분석 성공 시)

**출력:** GitHub Step Summary

---

## 재시도 정책

```yaml
env:
  MAX_RETRIES: 3
```

| 설정 | 값 |
|------|-----|
| 최대 재시도 | 3회 |
| 재시도 대상 | lint 에러만 |

---

## 자동 생성 이슈

수정 실패 시 이슈가 자동 생성됩니다:

```markdown
## Self-healing 실패

자동 수정을 시도했으나 해결되지 않았습니다.

### 에러 유형
`lint`

### 상세 정보
```json
[{"name": "Lint", "steps": ["Run ESLint"]}]
```

### 필요 조치
- [ ] 에러 원인 분석
- [ ] 수동 수정 적용
- [ ] 재테스트
```

**라벨:** `bug`, `self-healing-failed`

---

## 수동 트리거

### GitHub Actions UI

1. Actions 탭 → Self-healing Loop
2. Run workflow 클릭
3. (선택) 이슈 번호 입력

### CLI

```bash
gh workflow run self-healing.yml
```

---

## 성공 지표

| 지표 | 목표 |
|------|------|
| Self-healing 성공률 | > 80% |
| 평균 수정 시간 | < 2분 |
| 평균 재시도 횟수 | < 1.5회 |

---

## 관련 문서

- [[CI-Pipeline]] - CI 파이프라인
- [[Verification-Scripts]] - 검증 스크립트
- [[Feature-Development-Workflow]] - 기능 개발 워크플로우

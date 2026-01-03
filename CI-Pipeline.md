# CI Pipeline

> GitHub Actions 기반 CI 파이프라인

---

## Overview

CI 파이프라인은 코드 변경 시 자동으로 품질을 검증합니다.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CI Pipeline                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   push/PR                                                                │
│      ↓                                                                   │
│   ┌─────────────┐                                                       │
│   │   Quality   │ → Type check, Lint, Format                            │
│   └──────┬──────┘                                                       │
│          ↓                                                               │
│   ┌─────────────┐                                                       │
│   │    Test     │ → Unit tests, Coverage                                │
│   └──────┬──────┘                                                       │
│          ↓                                                               │
│   ┌─────────────┐                                                       │
│   │    Build    │ → Production build                                    │
│   └──────┬──────┘                                                       │
│          ↓                                                               │
│   ┌─────────────┐                                                       │
│   │  Security   │ → Audit, Secret scan                                  │
│   └──────┬──────┘                                                       │
│          ↓                                                               │
│   ┌─────────────┐                                                       │
│   │   Summary   │ → 결과 종합                                           │
│   └─────────────┘                                                       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 트리거

```yaml
on:
  push:
    branches: [main, develop, 'feat/**']
  pull_request:
    branches: [main, develop]
```

| 이벤트 | 브랜치 | 실행 |
|--------|--------|------|
| Push | main, develop, feat/* | 전체 파이프라인 |
| PR | main, develop | 전체 파이프라인 |

---

## Jobs

### 1. Quality (코드 품질)

**목적:** 코드 품질 기본 검사

**단계:**
1. Checkout
2. Setup Node.js
3. Install dependencies
4. Type check
5. Lint
6. Format check

**실패 시:** 파이프라인 중단

---

### 2. Test (테스트)

**목적:** 테스트 실행 및 커버리지 측정

**의존성:** Quality 통과 필요

**단계:**
1. Run tests with coverage
2. Upload coverage to Codecov
3. Check coverage threshold (80%)

**커버리지 기준:**
- 목표: 80% 이상
- 미달 시: 경고 출력 (실패 아님)

---

### 3. Build (빌드)

**목적:** 프로덕션 빌드 검증

**의존성:** Test 통과 필요

**단계:**
1. Build
2. Upload artifacts (7일 보관)

---

### 4. Security (보안)

**목적:** 보안 취약점 검사

**단계:**
1. npm audit (high 이상)
2. TruffleHog secret scan

**특징:** 병렬 실행 (Quality와 독립)

---

### 5. Summary (요약)

**목적:** 전체 결과 종합

**실행:** 항상 (always)

**출력:**
| Job | Status |
|-----|--------|
| Quality | ✅/❌ |
| Test | ✅/❌ |
| Build | ✅/❌ |
| Security | ✅/❌ |

---

## 환경 변수

```yaml
env:
  NODE_VERSION: '20'
```

---

## 실패 처리

| Job | 실패 시 |
|-----|---------|
| Quality | 파이프라인 중단 |
| Test | 파이프라인 중단 |
| Build | 파이프라인 중단 |
| Security | 경고 출력 (계속 진행) |

---

## Self-Healing 연동

CI 실패 시 [[Self-Healing]] 워크플로우가 자동 트리거됩니다.

```yaml
# self-healing.yml
on:
  workflow_run:
    workflows: ["CI Pipeline"]
    types: [completed]
```

---

## 로컬 실행

```bash
# 전체 검증
./verification/test-runner.sh

# 린트만
./verification/lint-check.sh

# 자동 수정 포함
./verification/lint-check.sh --fix
```

---

## 관련 문서

- [[Self-Healing]] - 자동 복구 시스템
- [[Verification-Scripts]] - 검증 스크립트
- [[Workflow]] - 전체 워크플로우

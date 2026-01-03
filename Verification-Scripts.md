# Verification Scripts

> 로컬 검증 스크립트 가이드

---

## Overview

검증 스크립트는 로컬에서 CI와 동일한 검증을 수행합니다.

```
verification/
├── test-runner.sh          # 전체 테스트 실행
├── lint-check.sh           # 린트 검사
└── self-healing/
    └── auto-fix.md         # Self-healing 가이드
```

---

## test-runner.sh

### 용도

전체 테스트 파이프라인을 로컬에서 실행합니다.

### 실행

```bash
./verification/test-runner.sh
```

### 검사 항목

| 순서 | 검사 | 설명 |
|------|------|------|
| 1 | Dependencies | node_modules 확인 |
| 2 | Type Check | TypeScript 검사 |
| 3 | Lint | ESLint 검사 |
| 4 | Tests | 테스트 실행 + 커버리지 |
| 5 | Coverage | 80% 이상 확인 |
| 6 | Build | 빌드 검증 |

### 환경 변수

```bash
# 커버리지 기준 (기본: 80)
COVERAGE_THRESHOLD=90 ./verification/test-runner.sh

# 재시도 횟수 (기본: 3)
MAX_RETRIES=5 ./verification/test-runner.sh
```

### 출력 예시

```
========================================
AI Orchestrator - Test Runner
========================================

✅ Dependencies ready

========================================
Running Type Check
========================================
✅ Type check passed

========================================
Running Lint
========================================
✅ Lint passed

========================================
Running Tests
========================================
✅ All tests passed

========================================
Checking Coverage
========================================
ℹ️  Current coverage: 85%
ℹ️  Threshold: 80%
✅ Coverage threshold met

========================================
Running Build
========================================
✅ Build successful

========================================
Test Summary
========================================
| Check | Status |
|-------|--------|
| Type Check | ✅ Pass |
| Lint | ✅ Pass |
| Tests | ✅ Pass |
| Coverage | ✅ Pass |
| Build | ✅ Pass |

✅ All checks passed!
```

---

## lint-check.sh

### 용도

린트 및 포맷 검사를 실행합니다.

### 실행

```bash
# 검사만
./verification/lint-check.sh

# 자동 수정 포함
./verification/lint-check.sh --fix

# 환경 변수로 자동 수정
AUTO_FIX=true ./verification/lint-check.sh
```

### 검사 항목

| 순서 | 검사 | 설명 |
|------|------|------|
| 1 | ESLint | 코드 규칙 검사 |
| 2 | Prettier | 포맷 검사 |
| 3 | TypeScript | 타입 검사 |
| 4 | Commit Message | 컨벤션 확인 (경고만) |
| 5 | File Headers | 코드 스타일 확인 (경고만) |

### 옵션

| 옵션 | 설명 |
|------|------|
| `--fix` | 자동 수정 모드 |
| `-h`, `--help` | 도움말 출력 |

### 출력 예시

```
========================================
AI Orchestrator - Lint Check
========================================

✅ Dependencies ready

========================================
Running ESLint
========================================
✅ ESLint passed

========================================
Running Prettier Check
========================================
✅ Prettier check passed

========================================
Running TypeScript Check
========================================
✅ TypeScript check passed

========================================
Checking Commit Message Format
========================================
✅ Commit message follows Conventional Commits format

========================================
Lint Check Summary
========================================
| Check | Status |
|-------|--------|
| ESLint | ✅ Pass |
| Prettier | ✅ Pass |
| TypeScript | ✅ Pass |

✅ All lint checks passed!
```

---

## 사용 시나리오

### 커밋 전 검증

```bash
# 전체 검증
./verification/test-runner.sh

# 빠른 린트 검사만
./verification/lint-check.sh
```

### 린트 에러 수정

```bash
# 자동 수정
./verification/lint-check.sh --fix

# 재검증
./verification/lint-check.sh
```

### PR 전 최종 확인

```bash
./verification/test-runner.sh
```

---

## 스크립트 확장

### 새 검사 추가

```bash
# test-runner.sh에 새 함수 추가
run_new_check() {
    print_header "Running New Check"

    if some_command; then
        print_success "New check passed"
        return 0
    else
        print_error "New check failed"
        return 1
    fi
}

# main()에서 호출
run_new_check || new_check_result=1
```

---

## 트러블슈팅

### 권한 오류

```bash
chmod +x verification/*.sh
```

### node_modules 없음

```bash
npm ci
```

### 특정 테스트 실패

```bash
npm test -- --testPathPattern="특정테스트"
```

---

## 관련 문서

- [[CI-Pipeline]] - CI 파이프라인
- [[Self-Healing]] - 자동 복구 시스템
- [[Test-Skill]] - 테스트 스킬

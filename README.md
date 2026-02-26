## 3분 퀵스타트

### 1. 복사

```bash
# macOS / Linux / Git Bash
cp -r .claude/ /path/to/your-project/.claude/
cp CLAUDE.md /path/to/your-project/CLAUDE.md
```

```powershell
# Windows (PowerShell)
Copy-Item -Recurse .claude\ \path\to\your-project\.claude\
Copy-Item CLAUDE.md \path\to\your-project\CLAUDE.md
```

### 2. CLAUDE.md 수정

`CLAUDE.md`를 열어 프로젝트명, 사용 언어, 테스트 명령어 등을 입력하세요.

### 3. 실행해보기

```bash
# Claude Code 실행 후 스킬 호출
/bug-triage "TypeError: Cannot read properties of undefined"
/pr-write
/security-quick src/
```

이제 바로 사용 가능합니다.

---

## 시작용 5가지

| 스킬                | 기능                          | 사용 예                                  |
| ------------------- | ----------------------------- | ---------------------------------------- |
| `/bug-triage`     | 에러 로그 기반 원인 후보 분석 | `/bug-triage 에러로그.txt`             |
| `/test-add`       | 단위 테스트 추가              | `/test-add src/utils/validator.ts`     |
| `/pr-write`       | PR 설명문 자동 생성           | `/pr-write`                            |
| `/security-quick` | 기본 보안 점검                | `/security-quick src/`                 |
| `/refactor-plan`  | 리팩토링 계획 수립            | `/refactor-plan src/legacy/payment.js` |

자세한 내용은 [.claude/skills/_starter/README.md](.claude/skills/_starter/README.md)을 참고합니다.

---

## 총 40가지 스킬

### 버그 분석 스킬 (2개)

| 스킬               | 설명                                       |
| ------------------ | ------------------------------------------ |
| `/bug-triage`    | 에러 로그 기반 원인 후보 및 분석 절차 정리 |
| `/bug-reproduce` | 최소 재현 단계 수립                        |

### 테스트 스킬 (1개)

| 스킬          | 설명                              |
| ------------- | --------------------------------- |
| `/test-add` | 기존 패턴에 맞춘 유닛 테스트 추가 |

### PR 및 코드 리뷰 스킬 (3개)

| 스킬                 | 설명                                  |
| -------------------- | ------------------------------------- |
| `/pr-write`        | 변경 diff 기반 PR 설명문 생성         |
| `/pr-review`       | PR 변경 사항 리뷰 및 개선 포인트 도출 |
| `/pr-quality-gate` | PR 전 품질 점검 일괄 실행             |

### 보안 스킬 (2개)

| 스킬                  | 설명                                |
| --------------------- | ----------------------------------- |
| `/security-quick`   | OWASP Top 10 기준 기본 보안 점검    |
| `/security-secrets` | API 키·토큰 등 민감 정보 노출 탐지 |

### 리팩토링 스킬 (1개)

| 스킬               | 설명                                        |
| ------------------ | ------------------------------------------- |
| `/refactor-plan` | 영향 범위·리스크 포함 리팩토링 계획서 작성 |

### 장애 대응 스킬 (1개)

| 스킬                | 설명                            |
| ------------------- | ------------------------------- |
| `/incident-debug` | 운영 환경 장애 종합 분석 플로우 |

### API 설계 및 리뷰 스킬 (7개)

| 스킬                         | 설명                                           |
| ---------------------------- | ---------------------------------------------- |
| `/api-auth-review`         | 인증·인가 설계 리뷰                           |
| `/api-client-sdk-notes`    | SDK 사용자용 변경 사항 및 주의사항 문서 생성   |
| `/api-endpoint-design`     | REST API 엔드포인트 설계 리뷰                  |
| `/api-error-contract`      | API 에러 응답 규격 정의                        |
| `/api-openapi-diff`        | OpenAPI 변경 diff 분석 및 브레이킹 체인지 경고 |
| `/api-pagination-standard` | 페이지네이션 방식 표준화 리뷰                  |
| `/api-versioning-plan`     | API 버저닝 전략 수립                           |

### CI/CD 스킬 (5개)

| 스킬                  | 설명                                    |
| --------------------- | --------------------------------------- |
| `/ci-coverage-gate` | 테스트 커버리지 기준 설정               |
| `/ci-flaky-triage`  | 불안정 테스트(Flaky Test) 원인 분석     |
| `/ci-test-matrix`   | OS·언어 버전별 테스트 매트릭스 설계    |
| `/ci-workflow-add`  | GitHub Actions 등 CI 워크플로 신규 작성 |
| `/ci-workflow-fix`  | CI 오류 수정 및 최적화                  |

### 데이터베이스 스킬 (7개)

| 스킬                     | 설명                                  |
| ------------------------ | ------------------------------------- |
| `/db-backfill-plan`    | 기존 데이터 일괄 수정(백필) 계획 수립 |
| `/db-index-suggest`    | 쿼리 패턴 기반 인덱스 제안            |
| `/db-migration-draft`  | 마이그레이션 파일 초안 작성           |
| `/db-migration-review` | 마이그레이션 안전성 점검              |
| `/db-query-review`     | SQL/ORM 성능·보안 리뷰               |
| `/db-schema-review`    | DB 스키마 설계 검토                   |
| `/db-seed-data-plan`   | 개발·테스트용 시드 데이터 설계       |

### 운영 및 모니터링 스킬 (3개)

| 스킬                  | 설명                                 |
| --------------------- | ------------------------------------ |
| `/ops-alert-design` | 알림 기준·임계값·에스컬레이션 설계 |
| `/ops-log-sift`     | 로그 이상 패턴 분석                  |
| `/ops-metric-plan`  | 메트릭 수집 및 대시보드 설계         |

### 프론트엔드 스킬 (2개)

| 스킬                       | 설명                           |
| -------------------------- | ------------------------------ |
| `/fe-a11y-audit`         | 접근성(WCAG) 점검              |
| `/fe-performance-review` | Core Web Vitals 기반 성능 리뷰 |

### 기타 스킬 (6개)

| 스킬                        | 설명                                |
| --------------------------- | ----------------------------------- |
| `/dependency-update-plan` | 의존 패키지 업데이트 전략 수립      |
| `/deploy-script-review`   | 배포 스크립트 안전성·멱등성 검토   |
| `/postmortem-write`       | 장애 회고(Postmortem) 문서 작성     |
| `/quality-checklist-gen`  | 프로젝트 맞춤 품질 체크리스트 생성  |
| `/release-tag-plan`       | 릴리즈 태그·버전 정책 수립         |
| `/team-adoption-plan`     | 팀 내 도구·프로세스 도입 전략 수립 |

---

## Git Hooks (3개)

`hooks/` 디렉터리에 바로 사용할 수 있는 Git Hooks가 포함되어 있습니다.

| Hook           | 설명                                         |
| -------------- | -------------------------------------------- |
| `pre-commit` | 커밋 전 lint·format·타입 체크 자동 실행    |
| `pre-push`   | 푸시 전 시크릿 스캔 + 테스트 실행            |
| `commit-msg` | Conventional Commits 형식 검증 (경고만 표시) |

### Hooks 적용 방법

```bash
# 프로젝트의 .git/hooks/에 복사
cp hooks/* /path/to/your-project/.git/hooks/
chmod +x /path/to/your-project/.git/hooks/*
```

```powershell
# Windows (PowerShell) — chmod는 필요하지 않습니다 (Git Bash가 Chevan을 인식)
Copy-Item hooks\* \path\to\your-project\.git\hooks\
```

**안전 사용을 위해 [HOOKS_SAFETY.md](HOOKS_SAFETY.md)를 반드시 확인하세요.**

---

## 문제 해결 플로우

```
버그 발생 → /bug-triage → /bug-reproduce → 수정 → /test-add

PR 작성 → /pr-quality-gate → /pr-write

리뷰 요청받음 → /pr-review

보안 점검 필요 → /security-quick → /security-secrets

리팩토링 → /refactor-plan → 실행 → /test-add

운영 장애 발생 → /incident-debug → /postmortem-write

API 설계 → /api-endpoint-design → /api-auth-review → /api-error-contract

DB 변경 → /db-schema-review → /db-migration-draft → /db-migration-review

CI 구축 → /ci-workflow-add → /ci-test-matrix → /ci-coverage-gate

릴리즈 준비 → /release-tag-plan → /deploy-script-review
```

---

## 보안 설계

### permissions.deny(1차 방어선)

`settings.json` 으로 설정되었습니다.
Claude Code가 `.env` 또는 `secrets/`를 읽는 것을 금지합니다.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)", "Read(**/.env)", "Read(**/.env.*)",
      "Read(./secrets/**)", "Read(**/secrets/**)",
      "Edit(./.env)", "Edit(**/.env)", "Edit(**/.env.*)",
      "Edit(./secrets/**)", "Edit(**/secrets/**)"
    ]
  }
}
```

### rules (행동 규칙)

| 규칙            | 내용                                 |
| --------------- | ------------------------------------ |
| security.md     | 민감 정보 열람·노출 금지            |
| git-workflow.md | feature 브랜치 필수, force push 금지 |
| coding-style.md | 기존 코드 스타일 준수                |

---

## 커스터마이징

### CLAUDE.md 수정

`CLAUDE.md`는 프로젝트의 설명서입니다. 언어, 프레임워크, 테스트 명령 등을 기입하면 모든 스킬의 출력 품질이 향상됩니다.

### rules 수정

`.claude/rules/`의 파일을 편집하여 팀의 규칙에 맞추십시오.

### settings.json 수정

`permissions.deny`에 추가 패턴을 추가하여 보호 대상을 확장할 수 있습니다.

---

## 호환 정보

- **대상**: Claude Code (CLI)
- **동작확인**: 2026년 2월 기준
- **필요조건**: Claude Code 설치 환경

---

## FAQ

### 스킬이 동작하지 않음

`.claude/skills/`가 프로젝트 루트에 있는지 확인하세요.

### 권한 확인 팝업이 뜸

`allowed-tools`가 설정되어 있지 않은 스킬(test-add, refactor-plan 등)은 파일 편집시에 권한 확인이 표시됩니다. 이것은 정상적인 동작입니다. "허가"를 선택하십시오.

### 출력이 영어로 나옴

SKILL.md의 지침은 한국어로 작성되었지만 Claude가 영어로 답변하는 경우 프롬프트에 "한국어로 답변하십시오"/라고 추가합니다.

### settings.json의 deny 설정이 완벽하지 않음

Claude Code의 `permissions.deny`는 알려진 불안정한 동작을 보고합니다. deny는 보조 방어 수단으로서 사용해, 민감 정보는 `.gitignore`로 관리해, 환경 변수로 관리하는 것을 추천합니다.

### hooks 동작 문제

[HOOKS_SAFETY.md](HOOKS_SAFETY.md)의 '문제 해결'섹션을 확인하십시오. Windows 환경에서는 `chmod +x` 가 불필요한 경우가 있습니다.

---

## 라이선스

[LICENSE](LICENSE) 참고

# Git Hooks 보안 가이드

본 문서는 본 패키지에 포함된 Git Hooks의 동작 내용과 보안성을 설명합니다.
팀 도입 시 기술 리더 또는 관리자 검토 및 승인 판단 자료로 사용하는 것을 전제로 합니다.

---

## 실행 명령어 목록

| Hook 이름      | 실행 시점             | 실행되는 명령어                                          | 예상 실행 시간       |
| ------------ | ----------------- | ------------------------------------------------- | -------------- |
| `pre-commit` | `git commit` 실행 시 | ESLint / Prettier / TypeScript tsc (Node.js 프로젝트) | 5~15초          |
|              |                   | ruff check / ruff format / mypy (Python 프로젝트)     | 3~10초          |
|              |                   | gofmt / go vet (Go 프로젝트)                          | 2~5초           |
| `pre-push`   | `git push` 실행 시   | 시크릿 스캔 (grep 기반 문자열 검색)                           | 1~3초           |
|              |                   | npm test / pytest / go test (테스트 실행)              | 프로젝트 규모에 따라 상이 |
| `commit-msg` | `git commit` 실행 시 | 커밋 메시지 정규식 검증 (grep 사용)                           | 1초 미만          |


| Hook 名 | 実行タイミング | 実行されるコマンド | 推定実行時間 |
|---------|--------------|------------------|-------------|
| `pre-commit` | `git commit` 実行時 | ESLint / Prettier / TypeScript tsc（Node.js の場合） | 5〜15 秒 |
| | | ruff check / ruff format / mypy（Python の場合） | 3〜10 秒 |
| | | gofmt / go vet（Go の場合） | 2〜5 秒 |
| `pre-push` | `git push` 実行時 | シークレットスキャン（grep による文字列検索） | 1〜3 秒 |
| | | npm test / pytest / go test（テスト実行） | プロジェクト依存 |
| `commit-msg` | `git commit` 実行時 | コミットメッセージの正規表現チェック（grep のみ） | 1 秒未満 |

**참고**: 각 Hook은 해당 도구가 설치되어 있는 경우에만 실행됩니다.
도구가 존재하지 않으면 아무 작업도 하지 않고 정상 종료합니다 (`exit 0`).

---

## 네트워크 접근: 없음

모든 Hook 스크립트는 네트워크 접근을 전혀 수행하지 않습니다.

- `npm install`、`pip install`、`go get` 등 패키지 다운로드 실행하지 않음
- 외부 API 호출 없음
- 텔레메트리 및 데이터 전송 없음
- 실행되는 명령은 모두 로컬에 이미 설치된 도구만 사용

---

## 비활성화 방법

### 방법 1: 전체 Hook 일시 스킵

```bash
SKIP_HOOKS=1 git commit -m "message"
SKIP_HOOKS=1 git push
```

### 방법 2: 특정 Hook만 일시 스킵

```bash
SKIP_PRE_COMMIT=1 git commit -m "message"
SKIP_PRE_PUSH=1 git push
SKIP_COMMIT_MSG=1 git commit -m "message"
```

### 방법 3: 특정 Hook 영구 비활성화

```bash
# 실행 권한 제거
chmod -x .git/hooks/pre-commit

# 또는 파일 삭제
rm .git/hooks/pre-commit
```

### 방법 4: 전체 Hook 제거

```bash
rm .git/hooks/pre-commit .git/hooks/pre-push .git/hooks/commit-msg
```

### 방법 5: Git --no-verify 옵션 사용

```bash
git commit --no-verify -m "message"
git push --no-verify
```

---

## 감사(보안 점검) 방법

각 스크립트는 아래 원칙에 따라 설계되어 있어 검토가 용이합니다.

| 감사 항목     | 설계 원칙                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------ |
| **코드 분량** | 각 스크립트 약 100줄 내외. 5분 이내 전체 검토 가능  |
| **의존성**   | bash 기본 명령어(`grep`, `echo`, `exit`)만 사용. 외부 도구는 `command -v`로 존재 확인 후 실행  |
| **부작용**   | 파일 수정·삭제 없음. 읽기 및 검사만 수행  |
| **외부 통신** | 네트워크 접근 전혀 없음 (`curl`, `wget`, `npm install` 등 미사용)  |
| **차단 동작** | `commit-msg`는 규칙 위반 시에도 경고만 출력(`exit 0`). `pre-commit`·`pre-push`는 검사 실패 시 차단하지만 환경 변수로 즉시 우회 가능 |
| **에러 처리** | 도구 미설치 시 정상 종료. 프로젝트 유형이 맞지 않아도 차단하지 않음  |



### 감사 절차 예시

```bash
# 1. 스크립트 내용 확인
cat .git/hooks/pre-commit
cat .git/hooks/pre-push
cat .git/hooks/commit-msg

# 2. 실제 실행 명령어만 추출 확인
grep -E '(npx|npm|pytest|python|go |ruff|flake8|mypy|gofmt|grep)' .git/hooks/*

# 3. 네트워크 관련 명령어가 없는지 확인
grep -E '(curl|wget|fetch|http|https|npm install|pip install|go get)' .git/hooks/*
# → 결과가 없어야 정상
```

---

## FAQ

**Q: CI/CD를 대체하나요?**
A: 아닙니다. Hooks는 로컬 환경에서의 경량 사전 검증 도구입니다.
정식 테스트 및 배포는 CI/CD에서 수행해야 합니다.

**Q: 팀원 모두에게 자동 적용되나요?**
A: 기본적으로 `.git/hooks/`에 개별 복사해야 합니다.
`git config core.hooksPath`를 활용하면 팀 공통 경로로 설정할 수 있습니다.

**Q: Windows 환경에서도 동작하나요?**
A: Git Bash가 설치되어 있으면 동작합니다.
Git for Windows에는 Git Bash가 기본 포함되어 있습니다.

---

v1.0.0 | 2026-02-10

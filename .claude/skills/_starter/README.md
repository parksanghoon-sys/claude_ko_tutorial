# 먼저 이 5가지부터 시작하세요

40개의 스킬에 압도될 필요 없습니다.  
일단 아래 5가지만 익혀도, 일상적인 개발 업무 흐름이 바로 달라집니다.

## 1. `/bug-triage` — 버그가 발생하면 가장 먼저

에러 로그나 에러 메시지를 전달하면,  
가능한 원인 후보와 문제 분리(원인 분석) 절차를 정리해줍니다.

```
/bug-triage 에러로그.txt
/bug-triage "TypeError: Cannot read properties of undefined"
```

## 2. `/test-add` — 테스트를 추가하고 싶을 때

파일이나 함수를 지정하면,  
기존 테스트 패턴에 맞춰 단위 테스트를 자동으로 추가합니다.

```
/test-add src/utils/validator.ts
/test-add UserService 경계값 테스트 중심
```

## 3. `/pr-write` — PR 올리기 전에

현재 변경 사항(diff)을 기준으로  
PR 설명문과 코드 리뷰 체크리스트를 자동 생성합니다.

```
/pr-write
/pr-write 사용자 인증 기능 추가
```

## 4. `/security-quick` — 보안이 걱정될 때

OWASP Top 10 기준으로 코드베이스를 빠르게 점검합니다.

```
/security-quick src/
/security-quick app/controllers/ 인젝션 취약점 중심
```

## 5. `/refactor-plan` — 리팩터링 전에

코드를 바로 수정하지 않고,  
영향 범위와 리스크를 정리한 작업 계획서를 먼저 만듭니다.

```
/refactor-plan src/legacy/payment.js
/refactor-plan UserModel 책임 분리 중심
```

---

## 막히면 이 흐름대로

```
버그가 발생한 경우
  → /bug-triage로 1차 원인 분석
  → /bug-reproduce로 재현 절차 확립
  → 修正後 /test-add로 테스트 추가

PR을 올리고 싶은 경우
  → /pr-quality-gate로 품질 점검
  → /pr-write로 설명문 생성

코드가 불안한 경우
  → /security-quick로 보안 점검
  → /refactor-plan으로 계획 수립 후 착수
```

## 전체 스킬 목록

모든 스킬의 상세 내용은 [README.md](../../README.md)를 참고하세요.

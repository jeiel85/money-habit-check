# 오늘의 돈 습관 체크 (Money Habit Check) — 앱인토스 미니앱 기획

**[소개 페이지](https://jeiel85.github.io/money-habit-check/)** · 지금은 기획·설계 문서 단계이고 앱 코드는 아직 없습니다.

**오늘의 돈 습관 체크**는 하루 30초 동안 돈과 관련된 작은 습관을 체크하고, 연속 달성일과 절약 추정 금액을 기록하는 Apps in Toss 미니앱입니다.

## 프로젝트 코드

```text
MHC
```

## 앱 정보

| 항목 | 값 |
|---|---|
| GitHub Repository | `money-habit-check` |
| Project Code | `MHC` |
| Korean App Name | 오늘의 돈 습관 체크 |
| English App Name | Money Habit Check |
| Target Platform | Apps in Toss Mini App |
| MVP Stack | React, TypeScript, LocalStorage |
| Primary Storage | LocalStorage |
| Backend | 없음 |
| Login | 없음 |
| External API | 없음 |
| Real Ads / Payment | MVP에서는 placeholder만 사용 |

## 핵심 가치

사용자는 복잡한 재무관리 대신 매일 하나의 작은 돈 습관을 실천하고, 연속 달성일과 절약 추정 금액을 확인할 수 있습니다.

```text
오늘 돈 습관 하나만 지켜도 충분해요.
```

## MVP 기능

- 오늘의 돈 습관 미션 표시
- 완료 / 실패 / 건너뛰기 체크
- 오늘 절약 추정 금액 표시
- 연속 달성일 계산
- 총 절약 추정 금액 계산
- 최근 7일 기록 표시
- LocalStorage 저장
- 광고 placeholder
- 프리미엄 placeholder

## MVP에서 제외하는 기능

- 실제 금융 데이터 연동
- 친구 랭킹
- 공유 이미지 생성
- 푸시 알림
- 로그인
- 서버 저장
- 위치/연락처 권한
- 실제 광고 연동
- 실제 인앱 결제 연동

## 문서 구조

```text
AGENTS.md
README.md
CHANGELOG.md
HISTORY.md
docs/
  PRODUCT_SPEC.md
  TECH_SPEC.md
  QA_CHECKLIST.md
  AGENT_PROMPT.md
.agent/
  TASKS.md
  DECISIONS.md
  PROGRESS.md
.github/
  workflows/
    ci.yml
```

## 에이전트 작업 시작 순서

AI 코딩 에이전트는 아래 파일을 순서대로 읽고 작업합니다.

1. `AGENTS.md`
2. `README.md`
3. `docs/PRODUCT_SPEC.md`
4. `docs/TECH_SPEC.md`
5. `.agent/TASKS.md`
6. `.agent/DECISIONS.md`
7. `.agent/PROGRESS.md`
8. `CHANGELOG.md`
9. `HISTORY.md`

## 첫 구현 목표

첫 번째 작업은 **MVP 골격 구현**입니다.

```text
MHC-001: Initialize React TypeScript Apps in Toss project
MHC-002: Add habit domain model
MHC-003: Implement daily mission logic
MHC-004: Implement LocalStorage persistence
MHC-005: Build MVP UI
```

## 개발 원칙

- 작은 단위로 작업합니다.
- 구현 범위는 문서화된 MVP에 한정합니다.
- 실제 광고/결제/로그인/외부 API는 MVP에서 추가하지 않습니다.
- 사용자 데이터는 LocalStorage에만 저장합니다.
- 검증하지 않은 내용을 완료로 기록하지 않습니다.

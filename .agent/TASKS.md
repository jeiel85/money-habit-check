# TASKS.md

이 문서는 `money-habit-check` 프로젝트의 작업 목록입니다.

## Current Milestone

```text
v0.1.0 MVP
```

## Backlog

### MHC-001: 프로젝트 초기화

- [ ] Apps in Toss 미니앱 프로젝트 생성
- [ ] React + TypeScript 설정 확인
- [ ] 기본 폴더 구조 생성
- [x] 문서 세트 추가
- [ ] 초기 빌드 명령 확인

### MHC-002: 도메인 모델 추가

- [ ] `src/features/habit/model.ts` 생성
- [ ] `HabitMission` 타입 정의
- [ ] `HabitRecordStatus` 타입 정의
- [ ] `HabitRecord` 타입 정의
- [ ] `HabitState` 타입 정의
- [ ] `HabitStats` 타입 정의
- [ ] 기본 미션 목록 정의

### MHC-003: 날짜와 미션 로직 구현

- [ ] `src/features/habit/logic.ts` 생성
- [ ] `getTodayKey` 구현
- [ ] `getTodayMission` 구현
- [ ] 최근 7일 날짜 배열 생성 로직 구현
- [ ] 같은 날짜 기록 upsert 구현

### MHC-004: 통계 계산 구현

- [ ] current streak 계산
- [ ] total success count 계산
- [ ] total estimated savings 계산
- [ ] recent 7-day records 계산

### MHC-005: LocalStorage 저장 구현

- [ ] `src/features/habit/storage.ts` 생성
- [ ] `loadHabitState` 구현
- [ ] `saveHabitState` 구현
- [ ] broken JSON fallback 처리
- [ ] 저장 키 `money-habit-check:v1` 사용

### MHC-006: MVP UI 구현

- [ ] `HabitApp.tsx` 생성
- [ ] `TodayMissionCard.tsx` 생성
- [ ] `HabitStatsCard.tsx` 생성
- [ ] `RecentRecords.tsx` 생성
- [ ] `HabitPremiumCard.tsx` 생성
- [ ] `AdPlaceholder.tsx` 생성
- [ ] 모바일 우선 레이아웃 적용

### MHC-007: 사용자 인터랙션 구현

- [ ] 오늘 기록 success 처리
- [ ] 오늘 기록 failed 처리
- [ ] 오늘 기록 skipped 처리
- [ ] 같은 날짜 상태 변경 처리
- [ ] 변경 후 즉시 저장

### MHC-008: 수익화 placeholder 추가

- [ ] 행동 이후 광고 placeholder 표시
- [ ] 광고 제거 상품 placeholder 표시
- [ ] 30일 챌린지팩 placeholder 표시
- [ ] 실제 광고/결제 SDK 미연동 상태 유지

### MHC-009: QA 및 검증

- [ ] `docs/QA_CHECKLIST.md` 기준 수동 검증
- [ ] 타입 체크 실행
- [ ] 빌드 실행
- [ ] 검증 결과 `.agent/PROGRESS.md`에 기록
- [ ] 변경 사항 `HISTORY.md`에 기록
- [ ] 사용자 영향 변경 `CHANGELOG.md`에 기록

## Done

- MHC-000: 저장소 첫 푸시 및 원격 CI 트리거

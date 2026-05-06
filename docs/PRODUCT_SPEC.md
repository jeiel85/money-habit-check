# Product Spec: 오늘의 돈 습관 체크

## One-line Description

하루 30초 동안 돈과 관련된 작은 습관을 체크하고 연속 달성 기록을 쌓는 앱인토스 미니앱.

## Target Users

- 돈 관리를 어렵게 느끼는 사용자
- 가계부보다 가벼운 실천형 앱을 원하는 사용자
- 커피, 배달, 충동구매 같은 일상 소비를 줄이고 싶은 사용자

## Core User Question

```text
오늘 돈 습관 하나만 지켰나?
```

## Core Value

사용자는 복잡한 재무관리 대신 매일 하나의 작은 돈 습관을 실천하고, 연속 달성일과 절약 추정 금액을 확인할 수 있습니다.

## MVP Scope

### Included

- 오늘의 돈 습관 미션 표시
- 완료 / 실패 / 건너뛰기 체크
- 오늘 절약 추정 금액 표시
- 연속 달성일 계산
- 총 절약 추정 금액 계산
- 최근 7일 기록 표시
- LocalStorage 저장
- 미션팩 placeholder
- 광고 placeholder
- 프리미엄 placeholder

### Excluded

- 실제 금융 데이터 연동
- 친구 랭킹
- 공유 이미지 생성
- 푸시 알림
- 로그인
- 서버 저장
- 위치/연락처 권한
- 실제 광고 연동
- 실제 인앱 결제 연동

## Screens

### 1. Today Screen

Elements:

- App title: 오늘의 돈 습관 체크
- Today's mission card
- Expected saving amount
- Success button
- Failed button
- Skipped button
- Current streak

### 2. History / Stats Screen

Elements:

- Recent 7-day records
- Total success count
- Total estimated savings
- Best or current streak

### 3. Premium Area

Placeholder only.

Potential paid features:

- 30-day challenge pack
- Spending reduction mission pack
- Report themes
- Remove ads

## Default Missions

```text
오늘 커피 사 먹지 않기: 4,500원
오늘 배달 대신 집밥 먹기: 12,000원
오늘 충동구매 안 하기: 10,000원
오늘 카드값 한 번 확인하기: 0원
오늘 소비 한 줄 기록하기: 0원
안 쓰는 구독 하나 점검하기: 5,000원
```

## Monetization Design

| Product ID | Name | Price Label | Benefits |
|---|---|---:|---|
| `habit_remove_ads` | 광고 제거 | 2,200원 | 광고 없이 사용 |
| `habit_challenge_pack` | 30일 돈 습관 챌린지팩 | 2,200원 | 추가 미션, 챌린지, 리포트 테마 |

## Recommended MVP Copy

```text
오늘 돈 습관 하나만 지켜도 충분해요.
```

Success message:

```text
좋아요. 오늘의 돈 습관을 지켰어요.
```

Failed message:

```text
괜찮아요. 내일 다시 이어가면 돼요.
```

## UX Principles

- 첫 화면에서 오늘 할 일이 바로 보여야 합니다.
- 사용자는 한 번의 탭으로 오늘 상태를 기록할 수 있어야 합니다.
- 광고는 행동 이후에만 노출합니다.
- 프리미엄 영역은 핵심 사용 흐름을 막지 않습니다.

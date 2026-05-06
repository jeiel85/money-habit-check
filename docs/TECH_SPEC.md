# Technical Spec: 오늘의 돈 습관 체크

## Stack

- React
- TypeScript
- LocalStorage
- Mobile-first CSS
- Apps in Toss WebView SDK or official starter template

## Data Model

```ts
export type HabitMission = {
  id: string;
  title: string;
  savingAmount: number;
};

export type HabitRecordStatus = "success" | "failed" | "skipped";

export type HabitRecord = {
  date: string; // yyyy-mm-dd
  missionId: string;
  status: HabitRecordStatus;
  savingAmount: number;
};

export type Entitlement = {
  removeAds: boolean;
  premium: boolean;
};

export type HabitState = {
  records: HabitRecord[];
  entitlement: Entitlement;
};

export type HabitStats = {
  currentStreak: number;
  totalSuccessCount: number;
  totalEstimatedSavings: number;
  recent7Days: Array<{
    date: string;
    record: HabitRecord | null;
  }>;
};
```

## LocalStorage

Key:

```text
money-habit-check:v1
```

## Default Missions

```ts
export const defaultMissions: HabitMission[] = [
  { id: "no_coffee", title: "오늘 커피 사 먹지 않기", savingAmount: 4500 },
  { id: "no_delivery", title: "오늘 배달 대신 집밥 먹기", savingAmount: 12000 },
  { id: "no_impulse", title: "오늘 충동구매 안 하기", savingAmount: 10000 },
  { id: "check_card", title: "오늘 카드값 한 번 확인하기", savingAmount: 0 },
  { id: "write_one_line", title: "오늘 소비 한 줄 기록하기", savingAmount: 0 },
  { id: "check_subscription", title: "안 쓰는 구독 하나 점검하기", savingAmount: 5000 }
];
```

## Mission Selection Logic

Initial MVP:

```text
todayMissionIndex = day number of date % defaultMissions.length
```

This is deterministic and simple.

## Record Rules

- One record per date.
- If user changes status on the same date, update the existing record.
- `success` adds savingAmount to total estimated savings.
- `failed` and `skipped` do not add saving amount.

## Streak Logic

Current streak:

- Start from today.
- Count consecutive dates with status `success`.
- Stop when a date has no record or non-success status.

MVP rule:

```text
No success today = currentStreak 0
```

## Suggested File Structure

```text
src/
  app/
    App.tsx
  components/
    AdPlaceholder.tsx
    Button.tsx
    Card.tsx
    PaywallCard.tsx
  features/
    habit/
      model.ts
      logic.ts
      storage.ts
      HabitApp.tsx
      TodayMissionCard.tsx
      HabitStatsCard.tsx
      RecentRecords.tsx
      HabitPremiumCard.tsx
  lib/
    format.ts
    date.ts
```

## Required Functions

```ts
getTodayKey(date?: Date): string
getTodayMission(date: Date, missions: HabitMission[]): HabitMission
upsertHabitRecord(state: HabitState, record: HabitRecord): HabitState
calculateHabitStats(records: HabitRecord[], today?: Date): HabitStats
loadHabitState(): HabitState
saveHabitState(state: HabitState): void
formatKRW(amount: number): string
```

## Validation

- `missionId` must exist.
- `status` must be `success`, `failed`, or `skipped`.
- `savingAmount` must be 0 or greater.
- Duplicate date records should be overwritten, not duplicated.
- Broken LocalStorage JSON must not crash the app.

## Monetization Placeholder

MVP에서 실제 SDK를 붙이지 않습니다.

```ts
export const habitProducts = [
  {
    id: "habit_remove_ads",
    name: "광고 제거",
    priceLabel: "2,200원",
    benefits: ["광고 없이 사용"]
  },
  {
    id: "habit_challenge_pack",
    name: "30일 돈 습관 챌린지팩",
    priceLabel: "2,200원",
    benefits: ["추가 미션", "챌린지", "리포트 테마"]
  }
];
```

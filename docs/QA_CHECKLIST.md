# QA Checklist: 오늘의 돈 습관 체크

## Mission

- [ ] Today's mission is displayed
- [ ] Mission is stable during the same day
- [ ] Saving amount is displayed correctly
- [ ] Long mission text does not break layout

## Record

- [ ] Success status saves correctly
- [ ] Failed status saves correctly
- [ ] Skipped status saves correctly
- [ ] Changing status on same day updates existing record
- [ ] Duplicate records for the same date are not created

## Stats

- [ ] Current streak is correct when today is success
- [ ] Current streak is 0 when today is failed
- [ ] Current streak is 0 when today has no record
- [ ] Total success count is correct
- [ ] Total estimated savings only includes success records
- [ ] Recent 7-day records render correctly

## Persistence

- [ ] Records persist after refresh
- [ ] Broken LocalStorage does not crash app

## UI

- [ ] Works on narrow mobile screen
- [ ] Buttons are easy to tap
- [ ] Ad appears after action, not before action
- [ ] Premium card does not block core usage

## Documentation

- [ ] `HISTORY.md` is updated after meaningful work
- [ ] `CHANGELOG.md` is updated for user-visible changes
- [ ] `.agent/TASKS.md` reflects completed and remaining work
- [ ] `.agent/PROGRESS.md` records actual verification results

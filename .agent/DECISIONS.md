# DECISIONS.md

이 문서는 `money-habit-check` 프로젝트의 주요 기술적 판단을 기록합니다.

## 2026-05-06

### Decision: MVP는 서버 없이 LocalStorage 기반으로 구현한다

- Context:
  - 초기 MVP는 Apps in Toss 미니앱으로 빠르게 검증하는 것이 목적이다.
  - 로그인, 서버 저장, 외부 API는 MVP 범위에서 제외되어 있다.
- Decision:
  - 사용자 기록은 `LocalStorage`에 저장한다.
  - 저장 키는 `money-habit-check:v1`을 사용한다.
- Consequences:
  - 구현이 단순하고 빠르다.
  - 기기 간 동기화는 지원하지 않는다.
  - 추후 저장 구조 변경 시 마이그레이션이 필요할 수 있다.

### Decision: 실제 광고/결제 SDK는 MVP에서 연동하지 않는다

- Context:
  - 설계상 광고와 프리미엄 기능은 필요하지만, 초기 구현에서는 UI 흐름 검증이 우선이다.
- Decision:
  - MVP에서는 광고 placeholder와 프리미엄 placeholder만 구현한다.
- Consequences:
  - 심사/정책/사업자/정산 이슈를 MVP 구현과 분리할 수 있다.
  - 실제 수익화 단계에서 SDK 연동 작업이 별도로 필요하다.

### Decision: 같은 날짜 기록은 중복 생성하지 않고 갱신한다

- Context:
  - 사용자가 하루에 success, failed, skipped 상태를 바꿀 수 있다.
- Decision:
  - `date`를 기준으로 기존 기록을 찾아 업데이트한다.
- Consequences:
  - 최근 7일 기록과 streak 계산이 단순해진다.
  - 중복 데이터로 인한 통계 오류를 방지한다.

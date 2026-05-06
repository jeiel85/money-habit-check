# AGENTS.md

이 문서는 AI 코딩 에이전트가 `money-habit-check` 저장소에서 작업할 때 따라야 하는 공통 작업 규칙입니다.

---

## 1. 프로젝트 설정값

```text
Project Name: Money Habit Check
Project Code: MHC
Korean App Name: 오늘의 돈 습관 체크
English App Name: Money Habit Check
Repository: https://github.com/jeiel85/money-habit-check.git
Main Branch: main
Primary Spec: docs/PRODUCT_SPEC.md
Technical Spec: docs/TECH_SPEC.md
History Document: HISTORY.md
Changelog: CHANGELOG.md
Task Document: .agent/TASKS.md
Decision Log: .agent/DECISIONS.md
Progress Log: .agent/PROGRESS.md
Version Files: package.json, README.md, CHANGELOG.md
Build/Test Commands: npm run typecheck, npm run build
Release Trigger: tag push
CI System: GitHub Actions
Expected Assets: ZIP or static web build artifact
Target Platform: Apps in Toss Mini App
MVP Stack: React, TypeScript, LocalStorage
```

원칙적으로 프로젝트 고유 정책은 위 설정값과 `docs/`, `.agent/` 문서에 기록합니다.

---

## 2. Automation First Principle

이 프로젝트의 에이전트는 가능한 한 작업을 끝까지 자동으로 수행합니다.

일반적인 개발 작업에서는 사용자에게 중간 확인을 요구하지 않습니다. 명시된 작업 범위 안에서는 에이전트가 직접 분석, 구현, 문서 갱신, 검증, 커밋, 푸시, CI 확인까지 진행합니다.

사용자 확인 없이 자동 진행하는 항목:

- 최신 소스 동기화
- 작업 범위 분석
- 관련 task 확인
- 코드 수정
- 관련 문서 갱신
- `CHANGELOG.md`, `HISTORY.md`, `.agent/TASKS.md`, `.agent/DECISIONS.md`, `.agent/PROGRESS.md` 갱신
- 가벼운 로컬 검증
- 커밋 생성
- 원격 저장소 푸시
- GitHub Actions 상태 확인
- CI 실패 시 로그 확인 후 수정 커밋 및 재푸시
- 최종 작업 보고

단, 아래 항목은 자동 진행하지 않고 중단 후 보고합니다.

- `git reset --hard`
- `git clean -fd`
- `git push --force`
- 원격 브랜치 삭제
- 원격 태그 삭제
- 사용자 데이터 삭제 가능성이 있는 변경
- 롤백이 어려운 데이터 마이그레이션
- 시크릿, 인증서, API 키, 릴리즈 키 관련 변경
- 유료 서비스, 외부 API, 로그인, 결제, 분석 도구 추가
- 프로젝트 정책과 충돌하는 의존성 추가
- 되돌리기 어려운 배포 또는 릴리즈 조작

기본값은 자동 진행입니다. 중단은 예외이며, 파괴적 변경, 데이터 손실, 보안 위험, 비용 발생, 정책 충돌 가능성이 있을 때만 사용합니다.

---

## 3. 앱 고유 금지사항

MVP에서는 아래 기능을 구현하지 않습니다.

- 실제 금융 데이터 연동
- 계좌/카드/거래내역 연동
- 로그인, 계정, 인증
- 서버 저장
- 외부 API 호출
- 분석/추적 SDK
- 실제 광고 SDK
- 실제 인앱 결제 SDK
- 푸시 알림
- 위치/연락처 권한
- 친구 랭킹
- 공유 이미지 생성
- 사용자를 속이는 다크패턴

광고와 프리미엄 기능은 MVP에서 placeholder만 구현합니다.

---

## 4. 기본 커뮤니케이션 규칙

- 사용자에게 하는 설명, 작업 요약, 커밋 메시지, 이슈 코멘트는 기본적으로 한국어로 작성합니다.
- 기술 용어는 필요하면 원어를 병기하되, 설명의 중심 언어는 한국어로 유지합니다.
- 불확실한 부분은 추측으로 단정하지 않고 근거, 제약, 확인 결과를 명시합니다.
- 사용자가 요청하지 않은 대규모 리팩터링, 디자인 전면 수정, 기능 확장은 하지 않습니다.
- 진행 상황을 보고할 때는 실제로 수행한 작업과 아직 확인하지 못한 작업을 구분합니다.

---

## 5. 작업 시작 전 필수 절차

작업을 시작하기 전에 반드시 최신 소스를 기준으로 상태를 확인합니다.

```bash
git fetch origin
git checkout main
git pull origin main
git status
```

그 다음 아래 문서를 순서대로 확인합니다.

1. `AGENTS.md`
2. `README.md`
3. `docs/PRODUCT_SPEC.md`
4. `docs/TECH_SPEC.md`
5. `.agent/TASKS.md`
6. `.agent/DECISIONS.md`
7. `.agent/PROGRESS.md`
8. `CHANGELOG.md`
9. `HISTORY.md`
10. 관련 CI/CD 설정 파일

작업 전 `git status`가 깨끗하지 않다면 기존 변경 사항을 덮어쓰지 않습니다.

---

## 6. 작업 선택 원칙

- 한 번의 작업 루프에서는 가장 우선순위가 높은 작업 하나만 선택합니다.
- 모든 개발/수정은 가능하면 `.agent/TASKS.md` 또는 GitHub Issue에 먼저 등록하고 시작합니다.
- 작업 ID는 `MHC-001` 형식을 사용합니다.
- 이미 등록된 작업과 중복되는지 먼저 확인합니다.
- 작업 범위가 불명확하면 최소 변경으로 해결 가능한 방향을 선택합니다.
- 관련 없어 보이는 개선점은 즉시 구현하지 말고 후속 작업으로 기록합니다.

---

## 7. 구현 원칙

- 기존 아키텍처, 폴더 구조, 네이밍 규칙, 코드 스타일을 우선합니다.
- 핵심 로직은 UI와 분리하고 재사용 가능한 순수 함수로 작성합니다.
- TypeScript 타입을 모든 도메인 모델에 명확히 정의합니다.
- 사용자 데이터는 LocalStorage에 저장합니다.
- LocalStorage JSON 파싱 실패 시 앱이 크래시되지 않도록 처리합니다.
- 같은 날짜의 습관 기록은 중복 생성하지 않고 갱신합니다.
- 날짜 키는 `yyyy-mm-dd` 형식을 사용합니다.
- 함수와 변수명은 역할이 드러나도록 명확하게 작성합니다.
- 단순 편의를 위한 대형 라이브러리 추가나 기술 스택 변경은 피합니다.

---

## 8. Scope Control Rules

작업 범위는 요청된 task에 한정합니다.

하지 말아야 할 것:

- 관련 없는 리팩터링
- 전체 포맷팅
- 디자인 전면 수정
- 사용하지 않는 파일 대량 정리
- 임의의 기능 추가
- 테스트 구조 전체 변경
- 프로젝트 설정의 대규모 재구성

필요해 보이는 개선 사항은 `.agent/TASKS.md`, GitHub Issue, `.agent/DECISIONS.md` 중 적절한 위치에 후속 작업으로 기록합니다.

---

## 9. Dependency Rules

새 의존성은 꼭 필요한 경우에만 추가합니다.

의존성을 추가하거나 업데이트하기 전에는 아래를 확인합니다.

- 기존 코드나 표준 라이브러리로 해결할 수 없는지
- 라이선스가 프로젝트 배포 정책과 충돌하지 않는지
- 번들 크기, 빌드 시간, 앱 크기에 미치는 영향
- 유지보수 상태와 최근 업데이트 여부
- 보안 취약점 여부
- Apps in Toss 환경과의 호환성

의존성 변경 시 lockfile을 함께 갱신하고, 변경 이유를 `HISTORY.md` 또는 `.agent/DECISIONS.md`에 기록합니다.

---

## 10. Data Migration Rules

사용자 데이터 구조를 변경할 때는 데이터 손실 가능성을 최우선으로 검토합니다.

현재 MVP 저장 키:

```text
money-habit-check:v1
```

저장 구조 변경이 필요한 경우 아래를 기록합니다.

```text
변경 전 구조:
변경 후 구조:
마이그레이션 방법:
실패 시 동작:
롤백 가능 여부:
검증 방법:
```

기존 사용자 데이터 손실 가능성이 있거나 롤백이 어려운 경우에는 구현하지 말고 중단 후 보고합니다.

---

## 11. 테스트 및 품질 확인

변경 후 가능한 범위에서 아래 순서로 검증합니다.

1. 정적 검사 또는 린트
2. 타입 체크
3. 단위 테스트
4. 빌드
5. 앱 실행 또는 핵심 플로우 수동 확인

프로젝트별 명령은 아래를 기본으로 합니다.

```bash
npm run typecheck
npm run build
```

명령이 아직 없으면 실행하지 않은 이유를 작업 보고와 `HISTORY.md`에 기록합니다.

---

## 12. GitHub Actions 중심 검증 원칙

이 프로젝트는 가능한 경우 GitHub Actions 기반 검증을 우선합니다.

운영 기준:

- 로컬에서는 빠른 정적 검사, 타입 체크, 단위 테스트를 우선 실행합니다.
- 전체 빌드와 배포 가능 여부는 GitHub Actions 결과를 우선합니다.
- 로컬에서 무거운 검증을 생략했다면 “로컬 생략, CI에서 검증”처럼 명확히 기록합니다.
- 실제로 실행하지 않은 테스트나 빌드를 성공한 것처럼 기록하지 않습니다.

권장 명령:

```bash
gh run list --limit 10
gh run view <RUN_ID> --log-failed
gh run rerun <RUN_ID> --failed
```

---

## 13. Pre-Commit Review

커밋 전 에이전트는 변경 내용을 직접 확인합니다.

```bash
git status
git diff --stat
git diff
```

확인 항목:

- 요청한 작업 범위 밖의 파일이 수정되지 않았는지
- 개인 정보, API 키, 토큰, 인증서가 포함되지 않았는지
- 빌드 산출물, 캐시, 로그 파일이 실수로 포함되지 않았는지
- 포맷팅만 대량 변경된 파일이 없는지
- 문서와 실제 구현이 서로 모순되지 않는지

---

## 14. 문서화 및 이력 관리

코드가 바뀌면 관련 문서를 함께 갱신합니다.

- 주요 변경 사항: `HISTORY.md`
- 릴리즈 변경 사항: `CHANGELOG.md`
- 기능 명세 변경: `docs/PRODUCT_SPEC.md`
- 기술 명세 변경: `docs/TECH_SPEC.md`
- 작업 목록 변경: `.agent/TASKS.md`
- 중요한 기술적 판단: `.agent/DECISIONS.md`
- 진행 상황: `.agent/PROGRESS.md`

이력 문서에는 최소한 아래 내용을 남깁니다.

```text
날짜:
작업:
변경 파일:
검증:
결과:
후속 작업:
```

---

## 15. CHANGELOG 작성 규칙

`CHANGELOG.md`는 커밋 로그가 아니라 사용자가 이해할 수 있는 변경 요약으로 작성합니다.

권장 버전 형식:

```text
## vX.Y.Z - YYYY-MM-DD
```

권장 섹션:

```md
### Added
### Changed
### Fixed
### Removed
### Security
### Performance
### Documentation
### Build / CI
### Verification
```

검증하지 않은 빌드/테스트 성공을 기록하지 않습니다.

---

## 16. 커밋 및 푸시 규칙

소스 코드 수정 후 검증이 끝나면 즉시 커밋합니다. 원격 저장소 권한이 있으면 커밋 후 푸시까지 수행합니다.

```bash
git status
git add <changed files>
git commit -m "<type>: <변경 요약>"
git push origin <CURRENT_BRANCH>
```

권장 커밋 형식:

```text
feat: 새 기능 추가
fix: 오류 수정
docs: 문서 수정
refactor: 구조 개선
test: 테스트 추가 또는 수정
chore: 설정, 빌드, 정리 작업
```

작업 ID를 포함할 수 있습니다.

```text
feat(MHC-003): 오늘의 미션 선택 로직 추가
```

---

## 17. 브랜치 및 PR 규칙

이슈 기반 작업은 가능하면 별도 브랜치에서 진행합니다.

```bash
git checkout -b feature/MHC-001-init
```

PR 설명에는 아래 내용을 포함합니다.

```text
## 변경 사항
-

## 검증
- [ ] typecheck
- [ ] build
- [ ] CI

## 관련 작업
MHC-001

## 주의 사항
-
```

---

## 18. Generated Files Rules

생성 파일, 빌드 산출물, 캐시 파일은 원칙적으로 커밋하지 않습니다.

예외:

- lockfile
- 프로젝트에서 명시적으로 추적하는 generated file
- 배포용 정적 파일이 정책상 필요한 경우

커밋 전 `.gitignore`와 `git status`를 확인합니다.

---

## 19. 중단 조건

아래 상황에서는 임의로 계속 진행하지 말고 중단 후 보고합니다.

- 프로젝트 명세와 작업 요청이 충돌하는 경우
- 보안, 개인정보, 라이선스, 스토어 정책 위반 가능성이 있는 경우
- 필요한 권한, 시크릿, 인증서, 환경 변수가 없어 검증할 수 없는 경우
- 기존 사용자 데이터 손실 가능성이 있는 경우
- 마이그레이션이 필요하지만 롤백 계획이 없는 경우
- 외부 API 또는 과금 리소스 사용이 필요한 경우
- 파괴적 Git 명령이 필요한 경우

보고 형식:

```text
중단 사유:
확인한 근거:
영향 범위:
안전한 대안:
사용자 결정이 필요한 항목:
```

---

## 20. Final Report Format

작업 완료 후 에이전트는 아래 형식으로 요약합니다.

```text
작업 요약:
-

변경 파일:
-

검증:
- 로컬:
- CI:
- 생략한 검증:

커밋:
-

푸시:
-

후속 작업:
-
```

검증하지 않은 항목은 성공으로 표현하지 않습니다.

---

## 21. 에이전트별 진입 파일

여러 에이전트를 함께 사용하는 경우 `CLAUDE.md`, `GEMINI.md`, `.cursorrules` 등은 중복 규칙을 쓰지 말고 이 파일을 참조하게 만듭니다.

```text
@AGENTS.md
```

규칙의 단일 기준 문서는 항상 `AGENTS.md`입니다.

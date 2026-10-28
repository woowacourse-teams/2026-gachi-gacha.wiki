# [FE] 기술 요구사항 4 ‐ Sentry 기반 프론트엔드 오류 추적 구축

> 배포된 프론트엔드에서 발생한 오류를 실시간으로 수집하고, 발생 환경과 코드 위치를 확인해 재현과 대응까지 이어지는 운영 체계를 구축한 기록입니다.

| 항목                   | 내용                                                                                                                                                                                                                                                                                          |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 문서 상태              | development·production 적용 및 Slack 알림 검증 완료                                                                                                                                                                                                                                           |
| 기준일                 | 2026-10-28                                                                                                                                                                                                                                                                                    |
| 적용 범위              | 가치가챠 프론트엔드 웹                                                                                                                                                                                                                                                                        |
| Sentry 조직 / 프로젝트 | `binggwa` / `gachi-gacha-frontend`                                                                                                                                                                                                                                                            |
| 알림 채널              | Slack `Gacha-dan` 워크스페이스의 `#frontend-sentry-alarm`                                                                                                                                                                                                                                     |
| 관련 PR                | [#460 Sentry 오류 추적 구축](https://github.com/woowacourse-teams/2026-gachi-gacha/pull/460), [#476 핵심 기능 오류 수집과 경로 정규화](https://github.com/woowacourse-teams/2026-gachi-gacha/pull/476), [#491 운영 환경 반영](https://github.com/woowacourse-teams/2026-gachi-gacha/pull/491) |

## 1. 문제 상황

운영 중인 웹 서비스의 오류는 개발 환경과 다른 브라우저, 사용자 상태, 화면 경로에서만 발생할 수 있습니다. 사용자가 “버튼이 동작하지 않는다”고 제보하더라도 아래 정보가 없으면 재현에 많은 시간이 필요했습니다.

- 어떤 배포 버전에서 발생했는가?
- 개발 서버와 운영 서버 중 어디에서 발생했는가?
- 어느 화면과 기능에서 발생했는가?
- 브라우저가 남긴 stack trace는 무엇인가?
- 같은 오류를 겪은 사용자와 발생 횟수는 어느 정도인가?

또한 React 렌더링 오류가 최상위까지 전파되면 사용자는 원인을 알 수 없는 흰 화면만 보게 됩니다. 오류를 수집하는 것뿐 아니라 사용자가 다시 시도할 수 있는 복구 화면도 필요했습니다.

## 2. 목표와 비목표

### 2.1 목표

1. 처리되지 않은 브라우저·React 오류를 자동으로 수집한다.
2. 핵심 기능에서 최종 실패한 오류를 제한적으로 수집한다.
3. `environment`, `release`, `route`를 통해 재현 단서를 확보한다.
4. 난독화된 운영 코드의 stack trace를 source map으로 복원할 수 있게 한다.
5. 신규·재발 오류를 Slack으로 전달해 인지 시간을 줄인다.
6. 수집 전에 인증 정보와 사용자 콘텐츠를 제거한다.
7. 최상위 오류 발생 시 흰 화면 대신 복구 가능한 UI를 제공한다.

### 2.2 이번 범위에서 제외한 항목

- Sentry Session Replay
- Performance Tracing
- Profiling
- Logs
- 기본 개인정보 자동 수집
- 예상 가능한 사용자 입력 오류와 일반적인 4xx 응답
- 백엔드 오류 수집과 백엔드 코드 변경
- 커스텀 대시보드와 Metric Monitor 운영

사용자 행동 분석과 세션 리플레이는 PostHog가 담당합니다. Sentry는 오류, stack trace, 배포 버전, 실행 환경을 중심으로 사용해 도구 간 중복 수집과 비용을 줄였습니다.

## 3. 전체 구조

### 3.1 런타임 오류 수집

```text
사용자 브라우저
  └─ JavaScript / Promise / React / 핵심 기능 최종 오류
       └─ Sentry SDK
            └─ beforeSend·beforeBreadcrumb 개인정보 제거
                 └─ Sentry 프로젝트
                      ├─ environment: development | production
                      ├─ release: Git commit SHA
                      ├─ route: 정규화된 화면 경로
                      └─ Issue grouping
                           └─ Slack #frontend-sentry-alarm
```

### 3.2 빌드와 source map

```text
GitHub Actions
  ├─ Sentry 활성화 여부와 필수 설정 확인
  ├─ hidden source map 생성
  ├─ release를 Git commit SHA로 지정
  ├─ Sentry에 source map 업로드
  ├─ 배포 산출물에서 .map 파일 삭제
  └─ Nginx 정적 파일 배포
```

브라우저에는 source map을 공개하지 않고 Sentry에만 업로드합니다. 사용자가 받는 JavaScript는 난독화 상태를 유지하면서 Sentry에서는 원본 코드 위치를 확인할 수 있도록 설계했습니다.

## 4. 환경 분리

개발과 운영은 Sentry 프로젝트를 나누지 않고 하나의 프로젝트 안에서 `environment`와 `release`로 구분합니다.

| 구분               | 개발                     | 운영                     |
| ------------------ | ------------------------ | ------------------------ |
| GitHub Environment | `frontend-development`   | `frontend-production`    |
| 배포 브랜치        | `frontend-dev`           | `main`                   |
| `APP_ENV`          | `development`            | `production`             |
| Sentry environment | `development`            | `production`             |
| release            | 배포 시점 Git commit SHA | 배포 시점 Git commit SHA |

두 환경에 같은 DSN과 source map 업로드 토큰을 사용해도 이벤트의 `environment`와 `release`가 다르므로 Sentry에서 구분할 수 있습니다. 환경별 알림 규칙도 각각의 environment 필터를 사용합니다.

### 4.1 GitHub Environment 설정

아래 값은 GitHub Environment의 Variables 또는 Secrets로 관리합니다. 실제 값은 저장소와 문서에 기록하지 않습니다.

| 이름                | 용도                           | 분류          |
| ------------------- | ------------------------------ | ------------- |
| `SENTRY_ENABLED`    | 환경별 Sentry 활성화 여부      | Variable      |
| `SENTRY_DSN`        | 브라우저 이벤트 전송 대상      | Variable      |
| `SENTRY_ORG`        | source map 업로드 조직         | Variable      |
| `SENTRY_PROJECT`    | source map 업로드 프로젝트     | Variable      |
| `SENTRY_AUTH_TOKEN` | CI source map 업로드 인증      | Secret        |
| `SENTRY_RELEASE`    | 배포 버전 식별자, Git SHA 사용 | Workflow 주입 |
| `APP_ENV`           | development·production 구분    | Workflow 주입 |

`SENTRY_AUTH_TOKEN`에는 CI가 release와 source map을 업로드하는 데 필요한 최소 권한만 부여합니다. 브라우저 번들에는 이 토큰이 포함되지 않습니다.

## 5. 수집 대상

### 5.1 자동 수집

| 구분                            | 수집 시점                              | 얻는 정보                             |
| ------------------------------- | -------------------------------------- | ------------------------------------- |
| 처리되지 않은 JavaScript 오류   | 전역까지 전파된 예외                   | stack trace, 브라우저, route, release |
| 처리되지 않은 Promise rejection | Promise 오류가 복구되지 않았을 때      | 비동기 실패 위치와 문맥               |
| React `onUncaughtError`         | React 19에서 복구하지 못한 렌더링 오류 | component stack과 오류 위치           |
| React `onRecoverableError`      | React가 자체 복구한 오류               | 사용자에게 드러나기 전 잠재 오류      |
| 최상위 Error Boundary           | 화면 렌더링이 중단될 때                | 오류 이벤트와 복구 UI 노출 여부       |

최상위 렌더링 오류가 발생하면 “문제가 발생했어요” 안내와 새로고침 버튼을 제공해 흰 화면에서 벗어날 수 있게 했습니다.

### 5.2 핵심 기능의 제한적 수집

예상 가능한 실패를 모두 수집하면 알림이 과도해지고 중요한 오류를 놓칠 수 있습니다. 따라서 사용자 입력 오류나 일반 4xx는 제외하고, 재시도와 정상적인 예외 처리를 마친 뒤에도 남는 예상 밖 실패만 수집합니다.

| feature       | operation                  | 수집 조건                  |
| ------------- | -------------------------- | -------------------------- |
| 인증          | `oauth_callback`           | OAuth 콜백 최종 처리 실패  |
| 검색          | `gacha_response_parsing`   | 가챠 응답 계약 파싱 실패   |
| 지도·매장     | `store_response_parsing`   | 매장 응답 계약 파싱 실패   |
| 채팅          | `chat_reconnect_exhausted` | 연결 재시도 3회 연속 실패  |
| 교환글        | `trade_create_server`      | 교환글 작성 최종 5xx       |
| 교환글 이미지 | `trade_image_compression`  | 브라우저 이미지 압축 예외  |
| 채팅 이미지   | `chat_image_compression`   | 채팅 이미지 압축 예외      |
| 채팅 이미지   | `chat_image_upload`        | 업로드 서버·응답 계약 오류 |

Handled error에는 고정된 안전 메시지와 `feature`, `operation`, `error.handled` 태그만 추가합니다. 서버 응답 본문이나 사용자가 입력한 내용은 첨부하지 않습니다.

## 6. 재현 문맥 설계

### 6.1 공통 태그

| 태그            | 예시                       | 활용                                   |
| --------------- | -------------------------- | -------------------------------------- |
| `environment`   | `development`              | 개발·운영 이벤트 분리                  |
| `release`       | `d0c79a955b8f...`          | 어떤 배포에서 오류가 시작됐는지 확인   |
| `route`         | `/trade/:tradeId`          | 오류가 집중되는 화면 확인              |
| `feature`       | `chat`                     | 기능별 오류 필터링                     |
| `operation`     | `chat_reconnect_exhausted` | 실패 동작 식별                         |
| `error.handled` | `true`                     | 자동 수집 오류와 명시적 수집 오류 구분 |

로그인 사용자는 숫자형 내부 `memberId`만 Sentry user ID로 연결합니다. 닉네임, 이름, 이메일은 보내지 않습니다.

### 6.2 route 정규화

동적 ID를 그대로 태그로 보내면 게시글과 채팅방마다 새로운 route 값이 생성됩니다. 대시보드 카디널리티를 낮추고 같은 화면의 오류를 함께 보기 위해 경로를 템플릿으로 정규화합니다.

| 실제 경로            | Sentry route             |
| -------------------- | ------------------------ |
| `/trade/123`         | `/trade/:tradeId`        |
| `/trade/123/edit`    | `/trade/:tradeId/edit`   |
| `/stores/42`         | `/stores/:storeId`       |
| `/chat/88`           | `/chat/:roomId`          |
| `/chat/start/123`    | `/chat/start/:tradeId`   |
| `/oauth/login/kakao` | `/oauth/login/:provider` |

알려지지 않은 숫자 또는 UUID 경로 조각도 `:id`로 치환합니다. Query와 hash는 route에 포함하지 않습니다.

## 7. 개인정보와 민감정보 보호

### 7.1 수집하지 않는 정보

- 이름, 닉네임, 이메일, 전화번호
- access token, refresh token, Authorization, Cookie
- OAuth code와 state
- URL query와 hash
- HTTP request·response body와 header
- 게시글, 댓글, 채팅, 신고 상세 내용
- 업로드 이미지와 로컬 파일명
- stack local variable
- JWT 형태의 문자열

### 7.2 보호 방식

1. `sendDefaultPii=false`로 SDK 기본 개인정보 수집을 끕니다.
2. `beforeSend`에서 URL, 사용자 정보, request payload와 민감 키를 제거합니다.
3. `beforeBreadcrumb`에서 네트워크·내비게이션 문맥의 query와 hash를 제거합니다.
4. Bearer token과 JWT 패턴을 별도로 마스킹합니다.
5. 명시적 오류 수집에는 원본 오류 응답 대신 고정된 안전 메시지를 사용합니다.
6. 개인정보 제거 규칙을 단위 테스트로 검증합니다.

이 정책은 디버깅에 필요한 최소 문맥만 남기는 것을 목표로 합니다. 신규 수집 항목을 추가할 때는 목적, 보존 필요성, 민감정보 포함 가능성을 먼저 검토합니다.

## 8. source map과 release 운영

### 8.1 생성 조건

다음 조건을 모두 만족할 때만 hidden source map을 생성하고 업로드합니다.

- production mode 빌드
- `SENTRY_ENABLED=true`
- `SENTRY_AUTH_TOKEN` 존재
- `SENTRY_ORG` 존재
- `SENTRY_PROJECT` 존재

### 8.2 배포 정책

- release는 Git commit SHA를 사용합니다.
- 업로드 후 배포 디렉터리의 `.map` 파일을 삭제합니다.
- 배포 workflow에서도 `.map` 파일을 한 번 더 제거합니다.
- Sentry 업로드 실패는 경고로 기록하되 서비스 배포를 막지 않습니다.

서비스 제공 가능성을 우선해 source map 업로드 장애가 전체 배포 장애로 이어지지 않게 했습니다. 대신 업로드 실패 시 해당 release의 원본 코드 위치 복원이 제한될 수 있으므로 CI 로그를 확인해야 합니다.

## 9. 알림 구성

### 9.1 현재 운영 중인 Issue Alert

| 규칙                                  | environment   | 트리거                          | 대상                           |
| ------------------------------------- | ------------- | ------------------------------- | ------------------------------ |
| `[DEV] Frontend 신규·재발 오류 알림`  | `development` | 신규 Issue, 해결된 Issue의 재발 | Slack `#frontend-sentry-alarm` |
| `[PROD] Frontend 신규·회귀 오류 알림` | `production`  | 신규 Issue, 해결된 Issue의 재발 | Slack `#frontend-sentry-alarm` |

Slack 연결은 `Gacha-dan` 워크스페이스의 `#frontend-sentry-alarm` 채널로 테스트 알림과 실제 이벤트를 모두 검증했습니다.

### 9.2 같은 Short ID가 반복되는 이유

Sentry는 stack trace와 발생 위치가 같은 이벤트를 하나의 Issue로 그룹화합니다. 동일한 코드 위치에서 다른 메시지로 여러 번 발생해도 같은 Issue에 Events가 누적될 수 있으므로 Slack의 Short ID가 같게 보이는 것은 정상입니다.

새 오류 묶음은 새로운 Short ID를 받고, 기존 Issue를 Resolve한 뒤 같은 오류가 다시 발생하면 `Regressed` 상태로 알림을 보냅니다.

### 9.3 채택하지 않은 구성

초기 운영 과정에서 Errors dataset 기반 Metric Monitor와 기본 Dashboard를 실험했습니다. 하지만 현재 규모에서는 신규·재발 Issue Alert가 실제 대응 목적을 충족했고, Metric Monitor의 집계 기준이 Issue Alert와 달라 운영자가 혼동할 가능성이 있었습니다.

따라서 아래 항목은 현재 운영 기준에서 제외했습니다.

- `[DEV] Frontend 오류` Metric Monitor
- `[PROD] Frontend 오류` Metric Monitor
- Sentry가 자동 생성한 범용 Dashboard를 이용한 별도 운영

오류량 증가나 SLA 기반 경보가 필요해지는 시점에 실제 트래픽 기준선을 확보한 뒤 다시 도입합니다.

## 10. 심각도와 대응 기준

| 우선순위 | 예시                                                  | 최초 대응 목표                     |
| -------- | ----------------------------------------------------- | ---------------------------------- |
| P0       | 전체 진입 불가, 로그인 전체 실패, 핵심 페이지 흰 화면 | 즉시 확인, 롤백·핫픽스 검토        |
| P1       | 검색·지도·교환글·채팅 등 핵심 기능 실패               | 당일 영향 범위와 원인 확인         |
| P2       | 일부 사용자·브라우저·데이터에서만 발생                | 재현 조건 수집 후 스프린트 내 대응 |
| P3       | 비핵심 UI 오류, 사용자가 복구 가능한 일시 오류        | 빈도와 영향에 따라 우선순위 결정   |

### 10.1 오류 대응 절차

1. Slack 알림의 environment, route, release, Short ID를 확인합니다.
2. Sentry Issue에서 첫 발생 시점, 마지막 발생 시점, Events, Users를 확인합니다.
3. stack trace와 breadcrumbs에서 직전 동작을 확인합니다.
4. 같은 release의 Git commit과 배포 시간을 확인합니다.
5. 동일 route와 브라우저 조건으로 재현합니다.
6. 개인정보가 payload에 포함되지 않았는지 함께 점검합니다.
7. 영향도에 따라 롤백, 핫픽스, 일반 수정 중 하나를 선택합니다.
8. 수정 배포 후 Issue를 Resolve하고 같은 오류가 재발하는지 관찰합니다.

## 11. 검증 결과

| 검증 항목                      | 결과                   | 근거                                                                   |
| ------------------------------ | ---------------------- | ---------------------------------------------------------------------- |
| development 이벤트 수집        | 완료                   | `environment=development`, `/trade`, release 태그 확인                 |
| production 이벤트 수집         | 완료                   | `environment=production`, `/trade`, release 태그 확인                  |
| 개발 Slack 알림                | 완료                   | 실제 development 신규 오류 알림 수신                                   |
| 운영 Slack 알림                | 완료                   | 실제 production 신규·회귀 오류 알림 수신                               |
| Issue grouping                 | 완료                   | 같은 발생 위치의 Events가 동일 Short ID에 누적됨을 확인                |
| 회귀 감지                      | 완료                   | Resolve 이후 재발 이벤트가 `Regressed`로 전환됨을 확인                 |
| route 정규화                   | 완료                   | 동적 ID와 query·hash 제거 테스트 통과                                  |
| 개인정보 제거                  | 코드·테스트 완료       | sanitizer 단위 테스트와 SDK 설정 확인                                  |
| source map 업로드·release 연결 | 구성 및 빌드 검증 완료 | Git SHA release와 hidden source map 업로드 구성 확인                   |
| 원본 TypeScript 파일·라인 복원 | 추가 검증 필요         | 콘솔에서 만든 익명 오류가 아닌 실제 애플리케이션 오류로 최종 확인 필요 |

## 12. 주요 의사결정과 트레이드오프

### 12.1 프로젝트 하나에서 환경 분리

- 장점: 설정과 이슈 탐색이 단순하고 무료 사용량을 통합 관리하기 쉽습니다.
- 단점: 필터를 잘못 설정하면 개발 알림이 운영 알림에 섞일 수 있습니다.
- 대응: 모든 이벤트에 environment를 주입하고 알림 규칙도 환경별로 분리했습니다.

### 12.2 Replay·Performance 비활성화

- 장점: PostHog와 중복 수집하지 않고 개인정보·비용 부담을 줄입니다.
- 단점: Sentry Issue 안에서 전체 사용자 세션과 성능 trace를 바로 볼 수 없습니다.
- 대응: 오류 재현에 필요한 route, release, 기능 태그와 안전한 breadcrumbs만 유지합니다.

### 12.3 핵심 기능 오류만 명시적으로 수집

- 장점: 예상 가능한 실패가 알림을 잠식하지 않아 운영 신호가 선명합니다.
- 단점: 명시하지 않은 handled error는 Sentry에 남지 않을 수 있습니다.
- 대응: 사용자 영향이 큰 기능은 최종 실패 지점에만 `captureHandledError`를 연결하고 기능 추가 시 수집 필요성을 검토합니다.

### 12.4 source map 업로드 실패를 배포 실패로 처리하지 않음

- 장점: 외부 모니터링 도구 장애가 서비스 배포를 막지 않습니다.
- 단점: 특정 release의 stack trace 복원 품질이 낮아질 수 있습니다.
- 대응: CI 경고를 확인하고 다음 배포 전에 업로드 설정을 복구합니다.

## 13. 운영 체크리스트

### 배포 전

- [ ] 대상 GitHub Environment의 `SENTRY_ENABLED` 확인
- [ ] DSN, 조직, 프로젝트 설정 존재 확인
- [ ] `SENTRY_AUTH_TOKEN`을 로그나 번들에 출력하지 않는지 확인
- [ ] 신규 handled error에 사용자 입력과 서버 응답 본문을 포함하지 않았는지 확인

### 배포 후

- [ ] Sentry release에 배포 Git SHA가 생성됐는지 확인
- [ ] 이벤트의 environment가 배포 대상과 일치하는지 확인
- [ ] route에 query, hash, 실제 리소스 ID가 남지 않는지 확인
- [ ] Slack 규칙이 올바른 environment만 대상으로 하는지 확인
- [ ] 배포 파일에서 `.map` 파일이 외부에 제공되지 않는지 확인

### 정기 점검

- [ ] 반복 발생하는 P1·P2 Issue의 담당자와 상태 확인
- [ ] 민감정보 제거 규칙에 새 API 필드가 반영됐는지 확인
- [ ] 알림이 지나치게 많거나 중요한 오류를 놓치지 않는지 검토
- [ ] 실제 애플리케이션 오류로 source map 원본 라인 복원을 재검증

## 14. 결과

- 사용자 제보만으로 추측하던 오류를 environment, release, route, stack trace 기준으로 확인할 수 있게 됐습니다.
- 개발과 운영 오류를 하나의 프로젝트에서 분리해 비교할 수 있습니다.
- 신규·회귀 오류를 Slack에서 즉시 인지할 수 있습니다.
- React 최상위 오류 시 흰 화면 대신 복구 UI를 제공합니다.
- OAuth, 검색, 지도, 채팅, 교환글, 이미지 처리의 예상 밖 최종 실패를 같은 기준으로 추적합니다.
- 동적 경로 정규화로 같은 화면의 오류를 일관된 태그로 집계합니다.
- 인증 정보와 사용자 콘텐츠를 제외하는 최소 수집 원칙을 코드와 테스트로 강제합니다.

## 15. 관련 자료

- [Sentry 오류 수집 목적과 대응 기준](https://github.com/woowacourse-teams/2026-gachi-gacha/blob/main/frontend/docs/sentry-data-collection-and-response.md)
- [프론트엔드 오류 추적 운영 가이드](https://github.com/woowacourse-teams/2026-gachi-gacha/blob/main/frontend/docs/error-tracking.md)
- [Sentry Issue 상세 정보 공식 문서](https://docs.sentry.io/product/issues/issue-details/)
- [Sentry 알림 구성 공식 문서](https://docs.sentry.io/api/monitors/create-an-alert-for-an-organization/)
- [Sentry 권한과 CI scope 공식 문서](https://docs.sentry.io/api/permissions/)
- [가치가챠 GitHub Wiki](https://github.com/woowacourse-teams/2026-gachi-gacha/wiki)

---

_Written By gachi-gacha_
# 날씨 알림 계약

기본 경로는 `/api/v1`이다. 알림 토큰·설치 키·로그인 세션은 로그와 오류 메시지에 기록하지 않는다.

| 요청 | 인증과 본문 | 성공 결과 |
| --- | --- | --- |
| `PUT /notifications/subscription` | `X-Installation-Key`에 기기 생성 32바이트 난수의 소문자 16진수. JSON에 `deviceToken`, `environment`, `regionId`와 `morning` 또는 `evening`을 전달한다. | `data.saved = true` |
| `DELETE /notifications/subscription` | 같은 설치 키, 본문 없음 | `data.saved = true` |
| `POST /me/notifications/test` | dev 서버 전용. Bearer 로그인 세션과 JSON의 기기 토큰·환경·지역 ID를 사용한다. | APNs가 접수하면 `data.accepted = true` |

기기 토큰은 소문자 16진수 문자열이다. 환경은 `development` 또는 `production`이다. 시각은 한국 시각 `HH:mm`이고 비활성 회차는 생략한다. 둘 다 끌 때는 DELETE를 호출한다. 테스트는 고정 문구를 사용하고 계정당 1분 제한에 걸리면 429, APNs 미설정은 503, 접수 실패는 502를 반환한다. 인증 오류와 지역 오류는 기존 공통 코드 체계를 따른다.

APNs payload는 `aps.alert.title`, `aps.alert.body`, `aps.sound`와 `regionId`, `regionName`, `targetDate`(한국 날짜 YYYY-MM-DD)를 포함한다. 앱은 알림을 누르면 현재 날씨 홈을 연다. 홈 이동에는 부가 필드를 사용하지 않는다.

# 동네 날씨 알림 설계

앱은 설치별 난수 키를 iOS Keychain에 보관하고 수신 설정을 서버에 저장한다. Apple이 발급한 토큰과 서명 환경은 설치 키와 별개다. 개발 빌드는 sandbox, TestFlight 배포 빌드는 production APNs를 사용한다. 시스템 권한이 꺼진 상태로 앱을 열면 서버 구독을 해지하고, 다시 허용하면 저장한 설정을 동기화한다.

서버는 PostgreSQL에서 한국 날짜의 예약을 찾고 지역·대상 날짜가 같은 발송에 유효한 저장 예보를 재사용한다. 추가 기상청 호출 없이 오전·오후 대표 강수 또는 기온을 선택한다. APNs 호출 전 설치 행을 잠그고 회차를 선점한다. 수신 설정 변경·취소와 발송을 직렬화하고, 일시 오류는 예약 후 30분 이내에 재시도한다. 전송 후 응답이 유실된 경우 재시도가 가능하므로 Apple에도 회차별 collapse ID를 전달한다. Apple의 접수가 잠금화면 표시를 보장하지는 않는다.

개발자 모드의 테스트 버튼은 해당 기기에 고정 문구를 한 번 전송한다. 세션이 없으면 버튼에서 Apple 로그인을 열고 성공한 뒤 원래 발송 요청을 진행한다. 취소하면 전송하지 않는다. 계정당 분당 한 번 제한을 적용하며 테스트로 정기 구독을 생성하거나 변경하지 않는다.

## 참고 및 검증

[API 계약](../../contracts/weather-notifications-api.md) · [Apple의 APNs 전송 요청](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns)

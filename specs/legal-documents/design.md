# 법률 문서 읽기 설계

## 화면 구성
두 문서에 공통 읽기 화면을 사용한다. 정적 비교 시안은 430×932 화면 두 개로 제목·본문·시행일 배치를 비교한다.

- 상단: 44×44 뒤로가기 영역과 문서 제목. 접근성 이름은 `마이로 돌아가기`다.
- 본문: 좌우 20px, 폭 390px의 읽기 영역. 시행일, 절 제목, 문단 순서다. 상단은 유지하고 본문을 세로 스크롤하는 구조다.
- 동의·확인 버튼과 하단 탭은 두지 않는다.

## 제공 방식과 주소
운영자가 관리하는 공개 정적 웹에 승인된 문서를 하나씩 게시하고, 개정 시 주소를 유지한다. 두 주소는 앱이 문서 종류별로 설정한다. Weatherhood 서버의 전용 API나 계정 세션 없이 HTTPS로 제공한다.

| 문서 | 공개 주소 후보 |
| --- | --- |
| 이용약관 | `https://weatherhood.ansandy.co.kr/legal/terms` |
| 개인정보 처리방침 | `https://weatherhood.ansandy.co.kr/legal/privacy` |

기존 Weatherhood 개발 서비스와 같은 관리 도메인 아래 별도 공개 웹 호스트를 주소 후보로 둔다. 실제 호스트와 경로는 공개 승인된 원문을 게시하고 비로그인 HTTPS 접근 및 본문 일치를 확인한 뒤 적용한다. 앱과 App Store Connect에는 동일한 개인정보 처리방침 주소를 사용한다.

## 이동과 상태
마이에서 선택한 문서에 맞춰 상단 제목을 표시하고 본문을 세로로 읽을 수 있게 한다. 원문에 시행일이 있으면 표시하고, 없으면 행을 생략한다. 문서 요청 중에는 로딩을 표시하고, 네트워크·HTTP 실패 또는 빈 본문에서는 재시도로 같은 주소를 다시 연다. 주소 연결 전에는 기존 준비 중 안내를 사용한다. 뒤로가면 마이에 복귀하며 날씨 선택과 재생 상태는 읽기 화면 진입 직전 상태를 유지한다. 진입 기준은 [마이 요구사항](../my-page/requirements.md)을 따른다.

## 참고 및 검증
- Breezy Weather는 앱 정보에서 설정된 HTTPS 개인정보 처리방침 주소를 열고, Apple 날씨는 App Store의 개인정보 섹션에서 공개 정책을 연결한다. Weatherhood는 문서별 고정 주소로 앱 배포와 문서 개정을 분리한다. 같은 개인정보 처리방침 주소를 스토어와 앱에서 사용하면 두 진입점이 동일한 원문을 가리킨다. [Breezy Weather 구현](https://github.com/breezy-weather/breezy-weather/blob/main/app/src/main/kotlin/org/breezyweather/ui/settings/activities/PrivacyPolicyActivity.kt#L101-L116) · [Apple 날씨 공개 페이지](https://apps.apple.com/us/app/weather/id1069513131) · [Apple 심사 지침 5.1.1](https://developer.apple.com/app-store/review/guidelines/#privacy)
- 작업 공간, 관련 GitHub 이슈, 연결된 Google Drive와 공개 웹에서 Weatherhood의 승인 원문·시행일·기존 공개 주소를 확인하지 못했다. 조사 시점에 `weatherhood.ansandy.co.kr`은 DNS에서 조회되지 않았다. 개발 문서 호스트는 인증 보호 용도로 설계되어 있다. [와이어프레임 이슈](https://github.com/kdywjs/weatherhood-specs/issues/2) · [서버 개발 배포 문서](../../../weatherhood-server/docs/dev-deployment.md)
- JSON: 통합 작업 공간 `design/figma/legal-documents-v1.json`.
- 원본: `design/figma/my-page-v1.json`, `design/figma/location-list-v2.json`.
- JSON 파싱, 430×932 프레임 두 개, 동일 레이어 크기·좌표, Noto Sans KR, 자리 표시, 44×44 뒤로가기와 동의·확인 버튼 부재를 구조 검증했다.
- 시안: [마이와 문서 읽기 화면](https://www.figma.com/design/nIUPdpIqFoqtPBCBPwOJ3N?node-id=144-250). sub03 JSON을 root가 기존 Figma 파일에 JSON Import / Export로 가져왔다.
- 마이 포함 비교 보드의 실제 레이어는 FRAME 34개, RECTANGLE 3개, TEXT 39개, VECTOR 34개다. Noto Sans KR과 이미지 채우기 없음을 확인했고 제목·문단·자리 표시·뒤로가기의 글자 잘림과 겹침을 캔버스에서 확인했다.
- 증적: 통합 작업 공간 `design/figma/app-info-v2-import.json`, `app-info-v2-validation.json`, `app-info-v2-preview.png`.
- 앱에서 실제 문서의 로딩·스크롤·재시도·뒤로가기·상태 보존은 공개 주소 연결 후 검증한다.

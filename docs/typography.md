# 웨더후드 타이포그래피

픽셀 디자인의 제목·버튼·짧은 상태 문구에는 **Galmuri11(갈무리11)**, 긴 한글 본문·설명·검색 입력에는 **LINE Seed KR**를 사용한다. 픽셀 느낌을 위해 한글의 가독성이나 Dynamic Type을 희생하지 않는다.

주간 날씨와 날짜별 상세 차트는 전용 Galmuri11 Regular/Bold를 사용하며 최소 12pt와 큰 제목 36pt 기준을 유지한다.

## 사용 기준

- 제목, 탭, 주요 버튼, 강조 문구: Galmuri11 Bold.
- 짧은 보조 라벨, 시간 눈금, 날짜·날씨 정보: Galmuri11 Regular. 기본 픽셀 글자 크기는 최소 14pt로 한다. 사용자가 축소를 요청한 개발자 도구 라벨은 예외적으로 11pt를 사용하고 터치 높이는 44pt 이상 유지한다.
- 긴 본문, 오류 설명, 지역 검색 입력 및 안내: LINE Seed KR Regular. 본문·설명 역할의 `.body`, `.callout`, `.subheadline`에 적용한다.
- 캐릭터의 짧은 말풍선에는 Galmuri11 Regular 17pt를 사용하고 줄바꿈을 허용한다.
- 메인 기온은 별도의 도트 숫자 장식으로 표시하며 접근성에는 원래 기온 문자열을 전달한다.
- 공통 `WeatherhoodTypography`를 통해 역할별 서체를 선택하고 Dynamic Type을 지원한다. `ScaledMetric`으로 확대된 크기는 중복 확대하지 않는다.
- 작은 한글을 억지로 축소하지 않는다. 공간이 부족하면 줄바꿈 또는 접근성 레이아웃을 사용한다.
- SF Symbols와 아이콘 글리프는 텍스트 서체와 분리한다.
- iOS가 관리하는 상태 표시줄, 시스템 경고창·메뉴 등은 OS 기본 서체를 유지한다. 서체 변경을 위해 시스템 UI를 임의 재구현하거나 비공개 API를 사용하지 않는다.
- Figma의 기존 LINE Seed KR 화면은 과거 디자인이며, 픽셀 UI 서체의 Figma 동기화는 별도 작업이다. 앱 적용만으로 Figma가 수정된 것으로 보지 않는다.

## 배포 및 명칭

- 공식 배포본의 수정하지 않은 `Galmuri11.ttf`, `Galmuri11-Bold.ttf`를 사용한다. 앱 적용 배포본은 v2.40.4다.
- iOS PostScript 이름: `Galmuri11-Regular`, `Galmuri11-Bold`.
- 본문용 `LINESeedKR-Rg.ttf`, `LINESeedKR-Bd.ttf`도 유지한다. PostScript 이름: `LINESeedSansKR-Regular`, `LINESeedSansKR-Bold`.
- 폰트 누락 시 다른 서체를 적용 완료로 보고하지 않는다.
- 각 서체의 SIL OFL 1.1 전문과 원저작자 고지를 앱 폰트 리소스에 함께 보관한다.

## 참고 및 검증

- 2026-11-08 LINE Seed KR 통일 합의는 이전 디자인 기준이다.
- 2026-12-05 사용자: “글자도 픽셀 느낌으로 맞춰줘 한글은 읽기 어렵지 않게 하고 시뮬레이터에 반영해줘”. 픽셀 표시용 서체와 읽기용 본문 서체를 구분하는 최신 구현 기준으로 반영한다.
- 갈무리 공식 배포: https://github.com/quiple/galmuri/releases/tag/v2.40.4
- LINE Seed 공식 배포: https://seed.line.me/index_kr.html
- 앱 실행·검증 기록은 `weatherhood-app/DesignReference/pixel-weather/README.md`에 둔다. 실기기·Figma 적용은 별도로 검증한다.

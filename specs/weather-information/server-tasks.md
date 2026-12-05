# weather-information 서버 작업

[요구사항](requirements.md)과 [설계](design.md)를 따른다. 담당·일정·상태는 GitHub Project에서 관리한다.

## 작업과 의존 관계

날씨 공급과 조회 API 구현은 [날씨 데이터 서버 작업](../weather-data/server-tasks.md)에서 관리한다. 화면에 필요한 지표·기간·결측 의미를 API 계약과 교차 확인한다.

주간 목록 연동은 [행정동 주간 조회 계약](../../contracts/weekly-weather-api.md)을 사용한다. 자정 이후 시간별 카드에는 기존 [날짜별 타임라인 계약](../../contracts/weather-timeline-api.md)을 사용한다.

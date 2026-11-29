# 선택 날짜의 날씨 타임라인

`GET /api/v1/weather/timeline?regionId={regionId}&date=YYYY-MM-DD`는 비로그인 공개 조회다. 지역 검색·좌표 변환에서 얻은 행정동 ID와 한국 날짜를 각각 한 번 전달한다. 오늘과 실제 시간별 예보가 제공되는 미래 날짜가 대상이다.

성공 응답은 공통 data/error 구조를 사용한다. data에는 region, date, timezone, daily, hourly가 있으며 각 타입과 단위는 [오늘 날씨](today-weather-api.md)와 같다. daily에는 temperatureMinC, temperatureMaxC, sunriseAt, sunsetAt을 선택 날짜 기준으로 반환한다. 확보하지 못한 개별 값은 null이다. hourly는 한국 시각 00:00부터 23:00까지 24개 키이며 빈 슬롯은 null이다. 미래 미세먼지를 현재 관측으로 채우지 않는다.

| 상황 | HTTP |
| --- | --- |
| 일부 자료 확보 | 200 |
| 잘못된 날짜 형식·존재하지 않는 달력 날짜·잘못된 쿼리 | 400 |
| 미등록 행정동 | 404 |
| 과거 날짜 또는 최신 단기 발표로 시간별 범위 종료가 확인된 날짜 | 422 UNSUPPORTED_FORECAST_DATE |
| 미지원 행정동 | 422 UNSUPPORTED_REGION |
| 공급 장애 등으로 유효한 타임라인을 확보하지 못함 | 503 TIMELINE_UNAVAILABLE |

주간의 중기 반일 요약과 일 기온에서는 시간별 예보나 탐색 가능 여부를 만들지 않는다. 미래 날짜의 일출·일몰은 해당 날짜의 시간별 자료가 확인된 뒤 대표 좌표와 대상 날짜별로 조회·재사용한다.

유효한 저장 자료가 있으면 즉시 응답한다. 최초 수집 시간 초과에 따른 503과 Retry-After는 [공통 수집 정책](../specs/weather-data/requirements.md#요청-시-저장-예보-반환과-재시도)을 따른다.

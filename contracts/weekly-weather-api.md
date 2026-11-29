# 주간 날씨 조회

`GET /api/v1/weather/weekly?regionId={regionId}`는 비로그인 공개 API다. 지역 검색·좌표 변환에서 받은 행정동 ID 한 개를 받는다. 서버는 요청 시점의 한국 날짜를 고정하고 오늘부터 7일 이내의 날짜 중 제공할 예보가 있는 날만 오름차순으로 반환한다.

예시 수치는 형식 설명용이다.

```json
{
  "data": {
    "region": {"id": "51bf94b3-e51d-5ef7-b00f-45769ea0e8cb", "name": "경기도 성남시분당구 삼평동"},
    "timezone": "Asia/Seoul",
    "daily": [
      {
        "date": "2026-11-26",
        "temperatureMinC": 0,
        "temperatureMaxC": null,
        "morning": {"forecastAt": "2026-11-26T09:00:00+09:00", "sky": "clear", "precipitationType": "none"},
        "afternoon": {"forecastAt": "2026-11-26T15:00:00+09:00", "sky": null, "precipitationType": "rain"}
      }
    ]
  },
  "error": null
}
```

최저·최고는 공급처의 일 최저·최고 예보(섭씨)다. 반일 표시는 반일 전체의 날씨를 보장하지 않는다. 단기예보에서 각 반일에 하늘 또는 강수형태 값이 있는 시각 중 09시·15시에 각각 가장 가까운 시각을 선택한다. 동률이면 앞선 시각을 사용한다. 두 필드는 같은 대상 시각의 값이고 코드는 [오늘 날씨 계약](today-weather-api.md)을 따른다. 오전과 오후는 각각 독립된 필드로 반환한다. 두 시간대의 날씨가 같아도 두 필드를 유지한다. 반일 자료나 개별 값 누락은 null이다. 모든 표시값이 없는 날은 생략한다.

쿼리 오류는 400 INVALID_REQUEST, 미등록 지역은 404 REGION_NOT_FOUND, 미지원 지역은 422 UNSUPPORTED_REGION, 제공 가능한 날짜가 전혀 없으면 503 WEEKLY_WEATHER_UNAVAILABLE이다. 응답은 공통 data/error 형식을 따른다.

현재 공급 범위는 격자별 단기예보다. 중기 육상·기온 연동은 공급 접근 및 구역 매핑 검증 후 확장할 항목이다.

유효한 저장 자료가 있으면 즉시 응답한다. 최초 수집 시간 초과에 따른 503과 Retry-After는 [공통 수집 정책](../specs/weather-data/requirements.md#요청-시-저장-예보-반환과-재시도)을 따른다.

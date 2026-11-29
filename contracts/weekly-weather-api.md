# 주간 날씨 조회

`GET /api/v1/weather/weekly?regionId={regionId}`는 비로그인 공개 API다. 지역 검색·좌표 변환에서 받은 행정동 ID 한 개를 받는다. 서버는 요청 시점의 한국 날짜를 고정하고 오늘부터 6일 뒤까지(오늘 포함 7일) 제공할 예보가 있는 날만 오름차순으로 반환한다.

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
      },
      {
        "date": "2026-11-30",
        "temperatureMinC": -2,
        "temperatureMaxC": 6,
        "morning": {"forecastAt": null, "sky": "clear", "precipitationType": "none"},
        "afternoon": null
      }
    ]
  },
  "error": null
}
```

## 날짜별 조합과 시간 표현

- `temperatureMinC`와 `temperatureMaxC`는 공급처가 발표한 일 최저·최고 예보(섭씨)다. 날짜별로 두 항목을 각각 유효한 단기값으로 채우고, 없는 항목은 해당 날짜의 검증된 중기 기온 예보로 보충한다.
- `morning`과 `afternoon`은 각각 독립된 객체다. 단기예보에서 각 반일에 하늘 또는 강수형태 값이 있는 시각 중 09시·15시에 각각 가장 가까운 시각을 선택한다. 동률이면 앞선 시각을 사용한다. `forecastAt`은 선택한 실제 대상 시각이다. 객체 안의 하늘·강수형태는 같은 시각의 단기 자료를 사용하며, 그중 한 값이 빠져도 객체를 유지하고 빠진 값은 `null`로 둔다.
- 해당 반일에 유효한 단기 객체를 구성할 수 없으면 검증된 중기 육상예보의 같은 날짜·반일 객체를 사용한다. 중기 객체의 `forecastAt`은 `null`이며 `morning` 또는 `afternoon` 키가 대상 구간을 나타낸다. 단기 객체와 중기 객체의 필드를 한 객체에 섞지 않는다. 날짜 전체 예보를 오전·오후로 복제하거나 주간 요약에서 시간별 값을 만들지 않는다. 시간 탐색은 [날짜별 타임라인 계약](weather-timeline-api.md)을 따른다.
- 기존 경로·응답 키와 `sky`·`precipitationType`의 코드는 유지한다. [오늘 날씨 계약](today-weather-api.md)을 따른다. 알 수 없는 값은 `null`이며 유효한 0℃·강수형태 `none`은 그대로 전달한다. 두 시간대의 날씨가 같아도 두 객체를 유지한다. 해당 반일의 표시값이 모두 없으면 객체가 `null`이며, 날짜의 표시값이 모두 없으면 해당 날짜를 생략한다.

## 오류와 수집

쿼리 오류는 400 INVALID_REQUEST, 미등록 지역은 404 REGION_NOT_FOUND, 미지원 지역은 422 UNSUPPORTED_REGION, 제공 가능한 날짜가 전혀 없으면 503 WEEKLY_WEATHER_UNAVAILABLE이다. 응답은 공통 data/error 형식을 따른다.

중기는 공식 매핑을 통해 실제 응답에서 검증한 값만 사용한다. 공급 권한 거부, 미매핑 또는 유효한 중기 자료가 없으면 기존 단기 응답을 제공한다. [공급 검증 기준](../specs/weather-data/design.md#주간-날씨-조합과-수집)을 따른다.

중기 육상 WB 코드는 [정규화 표](../specs/weather-data/design.md#중기-육상-wb-코드)를 따른다. `WB02`(구름조금)는 공개 응답에 대응하는 값이 없어 `sky: null`로 반환한다.

유효한 저장 자료가 있으면 즉시 응답한다. 최초 수집 시간 초과에 따른 503과 Retry-After는 [공통 수집 정책](../specs/weather-data/requirements.md#요청-시-저장-예보-반환과-재시도)을 따른다.

# Weatherhood Specs

Weatherhood의 제품 문서, 기능 스펙, 앱·서버 계약, 팀 규칙과 AI 작업 절차를 관리합니다. 기능별 스펙을 관리하며 서버 설계를 재정리하는 단계입니다. 합의된 결정과 미정 사항을 구분합니다.

## 구조

```text
weatherhood-specs/
├── README.md       --- 문서 지도와 관리 책임
├── docs/           --- 제품 목표·범위·용어와 시스템 전체 구조
├── specs/          --- 기능별 요구사항·설계·작업
├── contracts/      --- 앱·서버가 공유하는 인터페이스의 원본
├── rules/          --- 사람과 AI가 함께 따르는 팀 공통 작업 규칙
└── ai/
    ├── AGENTS.md   --- 로컬 통합 작업 공간 지침의 원본
    └── skills/     --- 합의된 반복 작업 절차와 실행 도구
```

## 문서 위치

| 내용 | 위치 |
| --- | --- |
| 제품 목표, 대상 사용자, MVP 범위, 공통 용어 | `docs/` |
| 앱·서버·외부 서비스의 역할과 공통 설계 결정 | `docs/` |
| 기능의 동작과 수용 기준 | `specs/<기능>/requirements.md` |
| 기능의 화면 상태, 데이터 흐름, 앱·서버 책임 및 구현 설계 | `specs/<기능>/design.md` |
| 기능 구현 작업, 의존 관계, 검증 항목, Issue·PR 참조 | `specs/<기능>/app-tasks.md`, `server-tasks.md` |
| 공통 API 요청·응답·오류 및 데이터 형식 | `contracts/` |
| 공통 개발 규칙, 코드 컨벤션, 변경 확인·문서 동기화 규칙 | `rules/` |
| AI 공통 작업 지침과 반복 작업 절차 | `ai/` |
| 앱 또는 서버 공통 구조, 기술 스택, 전용 컨벤션, 실행·테스트 방법 | 해당 코드 레포 |

모든 문서 작성·수정·리뷰에는 [문서 책임 기준](rules/spec-documentation.md)을 적용합니다. 같은 내용은 한 곳에서 원본을 관리하고 다른 문서에서 참조합니다. 디자인 링크와 참고 자료는 관련 제품 문서 또는 기능 설계에 연결합니다. 기존 와이어프레임은 합의된 요구사항과 구분합니다.

## 기능 스펙

`specs/`의 폴더 하나는 독립적으로 설명하고 검증할 수 있는 사용자 기능을 나타냅니다. 화면 하나나 API 하나를 반드시 폴더 하나로 만들지는 않습니다.

```text
specs/<기능>/
├── requirements.md --- 무엇·왜·제약·제외 범위·예외 동작·수용 기준
├── design.md       --- 요구사항을 구현하는 방법과 설계 이유
├── app-tasks.md    --- 앱 구현 작업·의존 관계·검증 항목
└── server-tasks.md --- 서버 구현 작업·의존 관계·검증 항목
```

실제 기능을 정의할 때 세 문서를 만듭니다. 작성·수정 전에 [스펙 문서 작성 규칙](rules/spec-documentation.md)을 읽습니다. 본문은 기능의 현재 기준으로 통합하고, 참고 자료·승인 근거·검증 증적은 마지막에 모읍니다. 변경 이력과 논의 경과는 Git·Issue·PR에서 관리합니다.

오늘 24시간의 데이터 제공 요구사항은 [오늘 날씨](specs/today-weather/requirements.md), 공통·다른 날짜의 날씨 맥락은 [날씨 데이터 스펙](specs/weather-data/requirements.md), 앱·서버 사이 조회 형식은 [날씨 API 계약](contracts/weather-api.md)에서 관리합니다. 오늘 날씨의 초기 설계·플랫폼별 작업 계획은 같은 기능 폴더에 있으며, [오늘 날씨 API 계약](contracts/today-weather-api.md)과 공급처 표본 조회 결과를 함께 관리합니다. 전국 제공 범위와 운영 성능 검증은 후속 작업입니다. 서버 내부 기술 선택과 구조는 [서버 설계](../weatherhood-server/docs/architecture.md)가 원본입니다. 실제 공급처 인증 조회와 운영 정책은 추가 검증·결정이 필요합니다.

FO의 캐릭터·배경 표현은 [날씨 표현](specs/weather-presentation/requirements.md), 주간 목록과 전환은 [날씨 정보](specs/weather-information/requirements.md)를 따른다.

MVP의 기본 캐릭터 표시와 사용자별 종류의 후속 서버 연동 범위는 [캐릭터 선택 요구사항](specs/character-selection/requirements.md)을 따른다.

제품 서체는 [타이포그래피](docs/typography.md)를 참조한다.

Apple 로그인·세션·탈퇴는 [로그인 요구사항](specs/authentication/requirements.md)과 [인증 API 계약](contracts/auth-api.md), 공개 지역 검색·GPS 변환 및 개인 지역은 [지역 API 계약](contracts/region-api.md)을 따른다.

[동네 날씨 알림](specs/weather-notifications/requirements.md)은 아침·저녁 구독과 개발용 기기 테스트를 다룬다.

## 로컬 작업 공간

```text
weatherhood/
├── AGENTS.md              --- ai/AGENTS.md에서 가져온 사본
├── weatherhood-specs/     --- 이 레포
├── weatherhood-app/       --- 앱 코드 레포
└── weatherhood-server/    --- 서버 코드 레포
```

상위 폴더는 Git 레포가 아닌 통합 작업 공간입니다. 각 레포의 브랜치·커밋·PR은 별도로 관리합니다.

공통 지침의 원본은 `ai/AGENTS.md`이며 루트 사본을 바꿀 때는 원본도 함께 반영합니다. 자동 동기화 방식과 실행 주기는 아직 정하지 않았습니다.

## 앞으로 합의할 내용

팀 전체의 개발 절차, 다른 담당자의 확인이 필요한 변경 범위, 문서 동기화 정책은 아직 미정입니다. 서버 테스트 방식은 서버 설계 문서의 합의를 따릅니다. 규칙은 합의 후 `rules/`에 추가하고, 반복 실행이 필요하면 `ai/skills/`에 절차를 추가합니다. 빈 폴더의 `.gitkeep`은 Git 추적을 위한 파일입니다.

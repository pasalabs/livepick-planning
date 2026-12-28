# LivePick Studio · H리그 1차 개발 전달

[H리그 1차 기획](../README.md)

[화면 지도](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=134-446) · [개발 전달](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-1979) · [상태별 화면](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-1734) · [인수 QA](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=148-537)

**편집자가 핸드볼 경기의 AI 이벤트를 골라 구간을 조정하고, 생성된 MP4를 내려받는 흐름**을 다룬다. 제품 화면은 네 개다. 타임라인, 인증 복구, 단축키는 해당 화면 안의 동작이다.

## 디자인 시스템과 구현 파일

[적용 가이드](01-design-system.md) · [컴포넌트별 치수와 상태](components.md) · [토큰 JSON](design-tokens.json) · [CSS 변수](variables.css) · [디자인 리소스](assets/README.md)

실제 제품 화면 8개를 기준으로 측정했다. 기본 CSS는 1920 라이트이며 1280은 `data-lp-profile="1280"`, 편집기는 `data-lp-theme="dark"`로 선택한다.

## 개발 검수

[실행 시나리오와 판정 기준](10-qa-scenarios.md) · [검수 결과 기록 양식](11-qa-results.md)

Figma 인수 QA 16개를 기능 40건으로 나누고 화면별 디자인 4건을 추가했다. 각 해상도에서 44건씩 실행하고 결과를 검수 이슈에 기록한다.

## 구현 순서와 검수 범위

| 문서 | 확인할 내용 | Figma 인수 QA |
|---|---|---|
| [공통 레이아웃과 이동](02-navigation.md) | 진입 조건, 화면 전환, 데이터 경계 | 01–02, 10 |
| [ST-01 로그인](03-login.md) | 인증 실패, 세션 만료, 로그아웃 | 01–02 |
| [ST-02 경기 목록](04-match-list.md) | 필터, 20건씩 추가 조회, 녹화 상태별 진입 | 03–04 |
| [ST-03 경기 상세](05-match-editor.md) | 실시간 목록, 자동 저장, 중복 요청 | 05–06, 10–12 |
| [타임라인](06-timeline.md) | 프레임, 양 끝 포함, 바깥 탐색, 배속 | 07–09, 12 |
| [ST-04 다운로드](07-download.md) | 다중 저장, 파일명, 만료와 재생성 | 11–16 |
| [오류와 복구](08-error-handling.md) | 유지할 값, 복구 동작과 복귀 위치 | 02–04, 10, 13, 15–16 |
| [단축키](09-keyboard-shortcuts.md) | 재생, 구간 지정, 입력 중 키 처리 | 07–09 |

## 기준과 확인 방법

- 2026-12-28 [기획 기준본](https://github.com/pasalabs/livepick-planning/blob/04478aa65e3a9b64f799b7b040f3f2b26f842e61/docs/03-poc/handball/README.md)과 Figma Studio 11을 대조했다. H리그 전용 범위는 상위 기획을 따르고, 접근·다운로드 허용 여부는 [공통 인코딩 정책](../../../01-common/encoding-policy.md)을 적용한다.
- 02. Screens에서 1920 × 1080과 1280 × 720을 비교한다. 03. States에서 예외 상황을 찾고 04. Prototype에서 조작을 확인한다. 05. Developer Handoff는 원본 명세와 검수 항목으로 연결된다.
- 예시 경기 수, 팀과 선수, 30fps, 진행률, 화면 전환 간격은 고정값이 아니다. 실제 소스 재생, 연속 드래그, 휠, 계정 분리, 파일 저장과 만료 경계는 서비스에서 검증한다.
- 문서의 데이터 항목은 화면이 구분해야 할 의미를 나타낸다. API 필드명이나 저장소 구조는 지정하지 않는다. 완료 기준은 개발 후 검증할 항목이다.
- 합본은 2차 범위다. 템플릿·자동 크롭·추적 보정은 1차 화면에 포함하지 않는다.

## 한 번에 확인하는 시나리오

1. 로그인 후 편집 가능한 경기를 열고 이벤트를 선택한다.
2. 원본 여유가 있는 이벤트에서 AI 시작점보다 5초 앞선 장면을 확인하고 I로 적용한다. 새 이벤트가 도착해도 기존 선택과 수정 구간이 유지되는지 본다.
3. 다운로드를 요청한다. 같은 구간으로 다시 요청해 기존 작업으로 안내되는지 확인한다.
4. 생성 중 AI 구간을 복원한다. 완료 파일은 요청 당시의 5초 확장 구간을 포함해야 한다.
5. 복원한 구간을 새로 요청한다. 두 파일을 함께 받으면 경기 시계는 같고 두 번째 파일에 중복 순번이 붙는다.

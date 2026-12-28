# 컴포넌트별 구현 기준

[개발 목차](README.md) · [디자인 시스템](01-design-system.md) · [상태별 화면](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-1734)

표의 숫자는 **너비 / 높이 / 모서리 반경 / 테두리 두께** 순서이며 단위는 px다. 각 이름 앞에 `--lp-`, 뒤에 `-width`, `-height`, `-radius`, `-stroke`를 붙인다. ‘–’는 이 표에서 고정 토큰을 지정하지 않은 값이다. 항목명을 누르면 해당 Figma 레이어가 열린다. 1280 원본 ID는 [JSON](design-tokens.json)의 두 번째 노드를 참조한다.

## ST-01 · 로그인

| 적용 대상 | 토큰 이름 | 1920 | 1280 |
|---|---|---:|---:|
| [사진](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-3) | `login-photo` | 984 / 1032 / 20 / – | 656 / 688 / 13.333 / – |
| [인증 영역](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-9) | `login-form` | 536 / – / – / – | 357.333 / – / – / – |
| [이메일·비밀번호](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-14) | `login-input` | 532 / 72 / 9 / 1 | 354.667 / 48 / 6 / 0.667 |
| [로그인 버튼](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-19) | `login-submit` | 532 / 76 / 9 / – | 354.667 / 50.667 / 6 / – |

사진 위에 명암을 적용하고 폼은 흰 배경을 유지한다. 입력창은 흰 바탕과 border 테두리, 제출 버튼은 brand 배경과 white 글자를 쓴다. 비밀번호는 마스킹한다. 인증 실패와 재인증은 [로그인 명세](03-login.md)를 따른다.

## ST-02 · 경기 목록

| 적용 대상 | 토큰 이름 | 1920 | 1280 |
|---|---|---:|---:|
| [목록 공통 헤더](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-30) | `header` | – / 88 / – / – | – / 58.667 / – / – |
| [사용자](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-40) | `avatar` | 46 / 46 / – / – | 30.667 / 30.667 / – / – |
| [현재 메뉴 표시선](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-38) | `nav-current` | – / 5 / – / – | – / 3.333 / – / – |
| [선택 필드](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-48) | `match-filter` | – / 62 / 9 / 1 | – / 41.333 / 6 / 1 |
| [팀명 검색](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-64) | `match-search` | 362 / 62 / 9 / 1 | 241.333 / 41.333 / 6 / 1 |
| [검색 실행](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-66) | `match-search-button` | 110 / 62 / 8 / – | 73.333 / 41.333 / 5.333 / – |
| [경기 표](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-70) | `match-table` | 1764 / – / 14 / – | 1176 / – / 9.333 / – |
| [표 머리글](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-71) | `match-head` | – / 58 / – / – | – / 38.667 / – / – |
| [경기 행](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-81) | `match-row` | – / 80 / – / – | – / 53.333 / – / – |
| [경기 상태](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-82) | `match-badge` | 130 / 40 / 20 / – | 86.667 / 26.667 / 13.333 / – |
| [정보](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-92) | `match-info` | 80 / 46 / 8 / – | 53.333 / 30.667 / 5.333 / – |
| [편집](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-96) | `match-edit` | 110 / 46 / 8 / – | 73.333 / 30.667 / 5.333 / – |

- 기본 행은 white, 진행 중 예시는 light 배경이다. 표 머리글은 light와 positive를 조합한다. 영상 필터 선택은 brand와 white를 사용한다.
- 행 끝의 정보와 편집을 구분한다. 녹화 중·완료는 편집, 부분 녹화는 구간 편집, 영상이 없는 경우에는 사유를 표시한다. 경기 상태와 녹화 상태는 별도 열이다.
- 20건은 한 번에 조회하는 수량이다. 한 화면에 20행을 강제로 맞추지 않는다. [검색과 이어 불러오기](04-match-list.md)를 참조한다.

## ST-03 · 경기 편집기

| 적용 대상 | 토큰 이름 | 1920 | 1280 |
|---|---|---:|---:|
| [상단](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-490) | `editor-header` | – / 84 / – / – | – / 56 / – / – |
| [내 다운로드 현황](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-497) | `editor-status` | 230 / 56 / 9 / 1 | 153.333 / 37.333 / 6 / 0.667 |
| [이벤트 패널](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-503) | `editor-events` | 511 / 946 / 14 / 1 | 340.667 / 630.667 / 9.333 / 0.667 |
| [영상 패널](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-578) | `editor-content` | 1337 / 946 / 14 / 1 | 891.333 / 630.667 / 9.333 / 0.667 |
| [이벤트 필터](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-513) | `event-filter` | – / 54 / 8 / – | – / 36 / 5.333 / – |
| [이벤트 카드](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-532) | `event-card` | 479 / 148 / 11 / – | 319.333 / 98.667 / 7.333 / – |
| [선택 테두리](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-543) | `event-selected` | – / – / – / 2 | – / – / – / 1.333 |
| [이벤트 썸네일](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-533) | `event-thumbnail` | 145 / 96 / 8 / – | 96.667 / 64 / 5.333 / – |
| [요청 상태](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-541) | `event-badge` | 115 / 37 / 6 / – | 76.667 / 24.667 / 4 / – |
| [프리뷰 영역](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-581) | `preview` | – / 556 / – / – | – / 370.667 / – / – |
| [재생](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-587) | `play` | 72 / 59 / 9 / – | 48 / 39.333 / 6 / – |
| [필름스트립](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-591) | `timeline` | 1278 / 68 / 6 / – | 852 / 45.333 / 4 / – |
| [선택 영역](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-618) | `selection` | – / – / – / 3 | – / – / – / 2 |
| [재생 헤드](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-621) | `playhead` | 4 / – / – / – | 2.667 / – / – / – |
| [시작·종료 핸들](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-622) | `handle` | 74 / 68 / 6 / – | 49.333 / 45.333 / 4 / – |
| [AI 기준선](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-680) | `ai-mark` | 3 / 26 / – / – | 2 / 17.333 / – / – |
| [확대·축소](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-686) | `zoom` | 52 / 35 / 8 / – | 34.667 / 23.333 / 5.333 / – |
| [±1초](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-636) | `step` | 87 / 65 / 9 / – | 58 / 43.333 / 6 / – |
| [구간 시각](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-640) | `timecode` | 147 / 65 / 9 / 1 | 98 / 43.333 / 6 / 0.667 |
| [I·O 지정](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-670) | `set-point` | 242 / 47 / 8 / – | 161.333 / 31.333 / 5.333 / – |
| [AI 구간 복원](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-654) | `restore` | 138 / 65 / 9 / – | 92 / 43.333 / 6 / – |
| [다운로드 요청](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-651) | `request` | 333 / 82 / 9 / – | 222 / 54.667 / 6 / – |

| 상태 | 시각 표현과 동작 |
|---|---|
| 기본 이벤트 | tile 배경, white 제목, hint 부가 정보 |
| 선택한 이벤트 | active 배경과 primary 테두리·제목. 새 이벤트 수신 시에도 선택 유지 |
| 탐색과 선택 | 바깥 마스크에 dark와 `--lp-outside-opacity` 적용. 썸네일 위 마스크만 흐리게 한다. 선택 테두리·핸들은 primary, 재생 헤드는 white, AI 기준선은 hint |
| 현재 위치 지정 | active 배경과 primary 글자. 시작·종료 시각 필드는 dark 바탕, line 테두리와 흰 글자 |
| 재생·생성 요청 | primary 배경과 ink 글자. 생성 중인 동일 구간은 현황 확인, 완료된 동일 구간은 기존 파일 확인 |
| 저장 실패 | 편집값 유지, 오류와 다시 저장 표시. 이동 시 미저장 안내 |
| 수신 중단 | 경고 배경·문구와 재연결 동작을 표시한다. 기존 영상 편집은 유지한다. |

선택 영역의 너비, 재생 헤드 위치와 핸들 좌표는 실제 시간축에서 계산한다. 예시 장면의 위치를 고정값으로 사용하지 않는다. [이벤트 상태](05-match-editor.md)와 [타임라인 계산](06-timeline.md)을 함께 적용한다.

## ST-04 · 내 다운로드

| 적용 대상 | 토큰 이름 | 1920 | 1280 |
|---|---|---:|---:|
| [상태 필터](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-811) | `download-tabs` | 740 / 64 / 11 / – | 493.333 / 42.667 / 7.333 / – |
| [경기명 검색](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-832) | `download-search` | 578 / 64 / 10 / 1 | 385.333 / 42.667 / 6.667 / 1 |
| [선택 도구](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-718) | `download-toolbar` | – / 92 / 13 / – | – / 61.333 / 8.667 / – |
| [선택 다운로드](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-725) | `download-bulk` | 324 / 66 / 8 / – | 216 / 44 / 5.333 / – |
| [작업 표](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-733) | `download-table` | 1704 / – / 12 / – | 1136 / – / 8 / – |
| [작업 머리글](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-734) | `download-head` | – / 68 / – / – | – / 45.333 / – / – |
| [요청 행](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-742) | `download-row` | – / 125 / – / – | – / 83.333 / – / – |
| [체크 표시](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-749) | `download-check` | 36 / 36 / 7 / 1.5 | 24 / 24 / 4.667 / 1 |
| [완료 상태](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-752) | `download-status` | 120 / 46 / 8 / – | 80 / 30.667 / 5.333 / – |
| [MP4 다운로드](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-754) | `download-file` | 240 / 63 / 8 / – | 160 / 42 / 5.333 / – |
| [재시도](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-801) | `download-retry` | 240 / 63 / 8 / 1 | 160 / 42 / 5.333 / 1 |

- 선택 0건은 paper 배경과 muted 문구로 실행 불가를 표시한다. 체크 표시 크기와 클릭 영역은 구분한다. 필터가 바뀌면 선택을 비운다.
- 생성 중은 선택할 수 없다. 완료 배지는 light와 positive, 파일 버튼은 brand와 white를 사용한다. 실패는 red 문구와 재시도 동작을 제공한다.
- 만료 임박과 만료를 구분한다. 임박한 파일은 권한이 있으면 받을 수 있다. 만료 파일은 별도 필터에서 요청 당시 구간으로 재생성 가능 여부를 보여 준다.
- [다운로드 상태표](07-download.md)와 [오류별 복구](08-error-handling.md)를 적용한다. 파일명이나 진행률 문자열을 상태 판정에 사용하지 않는다.

## 검수할 상호작용

두 해상도에서 [단축키](09-keyboard-shortcuts.md)와 대응 버튼이 같은 편집 결과를 내는지 확인한다. 마우스 안내가 표시돼도 타임라인이 밀리지 않아야 한다. 입력 중에는 동일 키의 편집 명령이 중복 실행되지 않는지 확인한다. 별도의 포커스 링 색상이나 추가 반응형 전환점은 이 추출본에서 새로 정의하지 않았다.

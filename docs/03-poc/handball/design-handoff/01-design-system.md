# 01 · H리그 Studio 디자인 시스템

[개발 목차](README.md) · [Figma 디자인 시스템](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-1886) · [컴포넌트별 적용](components.md) · [JSON](design-tokens.json) · [CSS](variables.css)

## 적용 순서

1. ST-01은 흰 로그인 폼과 사진, ST-02·ST-04는 라이트, ST-03은 다크 테마를 사용한다. 대표 화면 4종의 1920 × 1080, 1280 × 720 두 세트를 측정했다.
2. 프로젝트에서 Noto Sans KR 400·700·900을 로드한 뒤 `variables.css`를 불러온다. CSS에는 글꼴 파일이나 원격 요청이 포함되지 않는다.
3. 화면 루트에서 테마와 기준 크기를 선택한다. 아래 예시는 1280 편집기와 영상 생성 요청 버튼이다.

```html
<link rel="stylesheet" href="./variables.css">
<main data-lp-theme="dark" data-lp-profile="1280">
  <button type="button" class="clip-request">다운로드 요청</button>
</main>
```

```css
.clip-request {
  box-sizing: border-box;
  border: 0;
  width: var(--lp-request-width);
  min-height: var(--lp-request-height);
  border-radius: var(--lp-request-radius);
  background: var(--lp-ui-action);
  color: var(--lp-ui-on-action);
  font-family: var(--lp-font-family);
  font-size: var(--lp-type-request-size);
  font-weight: var(--lp-type-request-weight);
  line-height: var(--lp-type-request-line);
  letter-spacing: var(--lp-type-request-tracking);
}
```

## 값의 출처와 사용 범위

- [02. Screens](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-2)의 실제 크기를 사용한다. 01. Design System의 버튼 예시 6종은 모두 250 × 75, 반경 10인 색상 견본이다. 예를 들어 실제 다운로드 요청 버튼은 1920에서 333 × 82, 반경 9다.
- 17개 `Color/*`는 Figma 변수다. 이름 앞에 `--lp-color-`를 붙인다. `local-*`은 화면에서 직접 추출한 보조색이고, `ui-*`는 구현 편의를 위해 역할을 연결한 CSS 이름이다.
- JSON은 이 프로젝트의 CSS 값 사전이다. `common`은 공통값, `themes`는 색상 역할, `profiles`는 해상도별 수치다. 각 키 앞에 `--lp-`를 붙이면 CSS 변수명이 된다. `meta.componentNodes`와 `meta.typeNodes`의 노드 순서는 1920, 1280이다.
- CSS 기본값은 light와 1920이다. 이 기본값은 구현 예시이며 자동 전환 기준은 정하지 않았다. 두 화면 사이의 폭, 최소 지원 폭, 모바일 배치는 별도 확정 대상이다. 프레임 전체에 비율 변환을 적용하면 테두리와 그림자가 달라진다.
- 좌표 차이와 소수점 치수는 0.001px까지 기록했다. 텍스트 행간 AUTO는 CSS `normal`에 대응시켰다. 브라우저의 글꼴 렌더링에 따라 줄 높이가 달라질 수 있다. Figma의 안쪽 테두리는 전체 크기에 포함한다.

## 색상 역할

| CSS 접미사 | 라이트 | 다크 |
|---|---|---|
| `ui-canvas` | paper | dark |
| `ui-surface` | white | panel |
| `ui-control` | white | tile |
| `ui-text` | ink | white |
| `ui-secondary` | muted | hint |
| `ui-border` | border | line |
| `ui-action` | brand | primary |
| `ui-on-action` | white | ink |
| `ui-selected` | light | active |
| `ui-selected-text` | positive | primary |

| Figma 변수 | 값 | Figma 변수 | 값 |
|---|---|---|---|
| Color/brand | `#00816B` | Color/hint | `#B2C0C6` |
| Color/primary | `#47F0C4` | Color/white | `#FFFFFF` |
| Color/positive | `#00765E` | Color/ink | `#102023` |
| Color/light | `#E0FAF2` | Color/muted | `#526469` |
| Color/dark | `#091012` | Color/border | `#DAE3E3` |
| Color/panel | `#141C20` | Color/paper | `#F3F6F6` |
| Color/tile | `#1C262B` | Color/red | `#D52E45` |
| Color/line | `#303B40` | Color/accent | `#00B893` |
| Color/active | `#123D36` | — | — |

- `accent`는 상단 선택 표시선, `red`는 녹화 중 표시와 실패 문구에 사용된다. 상태명과 동작을 함께 표시한다.
- `local-login-photo`, `local-video-placeholder`, `local-recording-bg`는 각각 로그인 이미지 배경, 영상 빈 영역, 녹화 배지다. 수신 중단 안내는 `local-warning-bg`와 `local-warning-fg`를 함께 쓴다.
- `login-overlay`는 사진 위 명암 레이어다. 검색 드롭다운은 경기 목록에 `shadow-match`, 다운로드에 `shadow-download`를 쓴다.

## 타이포그래피

`--lp-type-{역할}-{size|weight|line|tracking}` 네 값을 한 묶음으로 사용한다. 표는 대표 역할이며 전체 31종은 JSON에 있다.

| 역할 | 크기 1920 / 1280 (px) | 굵기 | 행간 | 자간 |
|---|---:|---:|---|---|
| hero | 72 / 48 | 900 | 85 / 56.667 px | 0em |
| login-title | 48 / 32 | 900 | normal | 0em |
| login-label | 21 / 14 | 700 | normal | 0em |
| input | 22 / 14.667 | 400 | normal | 0em |
| login-action | 23 / 15.333 | 700 | normal | 0em |
| nav | 21 / 14 | 700 | normal | 0em |
| match-title | 38 / 25.333 | 700 | normal | 0em |
| table-head | 19 / 12.667 | 700 | normal | 0em |
| match-date | 19 / 12.667 | 400 | normal | 0em |
| editor-heading | 29 / 19.333 | 700 | normal | -0.03em |
| event-title | 22 / 14.667 | 700 | normal | 0em |
| event-meta | 17 / 11.333 | 400 | normal | 0em |
| timecode | 18 / 12 | 700 | normal | 0em |
| request | 25 / 16.667 | 700 | normal | 0em |
| download-title | 39 / 26 | 700 | normal | 0em |
| download-range | 20 / 13.333 | 400 | normal | 0em |
| download-error | 21 / 14 | 700 | normal | 0em |

## 간격

| CSS 접미사 | 1920 / 1280 (px) | 적용 위치 |
|---|---:|---|
| space-login-inset | 24 / 16 | 로그인 이미지 바깥 |
| space-match-inset | 78 / 52 | 경기 목록 좌우 |
| space-match-filter-gap | 14 / 9.333 | 경기 필터 사이 |
| space-match-table-gap | 25 / 16.667 | 필터에서 표까지 |
| space-editor-inset | 24 / 16 | 편집기 왼쪽 |
| space-editor-gap | 24 / 16 | 이벤트와 프리뷰 사이 |
| space-event-inset | 16 / 10.668 | 이벤트 목록 안쪽 |
| space-event-gap | 10 / 6.666 | 이벤트 카드 사이 |
| space-timeline-inset | 29 / 19.332 | 타임라인 좌우 |
| space-download-inset | 108 / 72 | 다운로드 목록 좌우 |
| space-download-table-gap | 20 / 13.333 | 선택 도구에서 표까지 |

## 변경 검토

화면 노드의 실제 수치를 다시 확인하고 JSON과 CSS를 함께 갱신한다. 배포 전 두 기준 크기에서 필터 줄바꿈, 긴 팀명, 프레임 번호, 선택 테두리, 다운로드 버튼 잘림을 확인한다. 특히 1280의 이벤트 부가 정보는 11.333px이므로 실제 편집 환경에서 가독성을 확인한다.

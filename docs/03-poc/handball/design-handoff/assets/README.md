# LivePick Studio · 개발용 디자인 리소스

[화면별 명세](../README.md) · [디자인 시스템](../01-design-system.md) · [CSS 변수](../variables.css) · [파일 목록과 Figma 노드](manifest.json)

**운영 빌드에는 [production](production/) 아래의 필요한 SVG만 복사한다.** 테스트용 핸드볼 사진은 운영 사용 범위에서 제외한다. 운영 로그인 배경은 교체 대상이다. 교체 전에는 사진 영역에 `--lp-local-login-photo`와 `--lp-login-overlay`를 적용해 임시로 표시할 수 있다.

## 제품에 적용할 파일

| 미리보기 | 파일 | 기준 크기 | 적용 위치 |
|---|---|---|---|
| ![](production/brand/livepick-symbol.svg) | [livepick-symbol.svg](production/brand/livepick-symbol.svg) | 44 × 44 | 독립 심볼 |
| ![](production/brand/livepick-studio-header.svg) | [livepick-studio-header.svg](production/brand/livepick-studio-header.svg) | 254 × 50 | 밝은 헤더 |
| ![](production/brand/livepick-studio-login.svg) | [livepick-studio-login.svg](production/brand/livepick-studio-login.svg) | 226 × 35 | 공통 인증 폼 |
| ![](production/icons/search.svg) | [search.svg](production/icons/search.svg) | 32 × 32 | 경기명 검색 |
| ![](production/icons/chevron-left.svg) | [chevron-left.svg](production/icons/chevron-left.svg) | 24 × 24 | ‹ |
| ![](production/icons/chevron-right.svg) | [chevron-right.svg](production/icons/chevron-right.svg) | 24 × 24 | › |
| ![](production/icons/caret.svg) | [caret.svg](production/icons/caret.svg) | 24 × 24 | ▾ |
| ![](production/icons/play.svg) | [play.svg](production/icons/play.svg) | 24 × 24 | ▶ |
| ![](production/icons/pause.svg) | [pause.svg](production/icons/pause.svg) | 24 × 24 | 재생 중 |
| ![](production/icons/minus.svg) | [minus.svg](production/icons/minus.svg) | 24 × 24 | − |
| ![](production/icons/plus.svg) | [plus.svg](production/icons/plus.svg) | 24 × 24 | ＋ |
| ![](production/icons/download.svg) | [download.svg](production/icons/download.svg) | 24 × 24 | ↓ |
| ![](production/icons/close.svg) | [close.svg](production/icons/close.svg) | 24 × 24 | × |
| ![](production/icons/check.svg) | [check.svg](production/icons/check.svg) | 24 × 24 | ✓ |

- 심볼, 헤더 로고, 로그인 폼 로고, 검색 아이콘은 Figma 벡터와 텍스트 윤곽선을 SVG로 내보냈다. 로고는 종횡비를 유지한다. 헤더와 로그인 로고의 표기·색상이 다르다. 중복된 서비스명이 없을 때 대체 텍스트는 LivePick Studio로 지정한다.
- 검색 외 아이콘은 문자 기호를 SVG로 다시 그렸다. 일시정지는 재생 상태 전환용으로 보완했다. 위 표의 크기는 SVG 좌표 기준이다. 표시 크기와 클릭 영역은 [컴포넌트 명세](../components.md)를 따른다.
- 색상 상속이 필요한 아이콘은 인라인 SVG로 사용한다. 버튼에 ‘이전 프레임’, ‘다음 프레임’, ‘재생’, ‘일시정지’, ‘다운로드’ 등 실제 동작을 이름으로 제공하고 내부 그림은 `aria-hidden="true"`로 처리한다. 상태 점과 구분선은 CSS로 표시한다.
- ST-02 경기 목록에는 썸네일을 넣지 않는다. ST-03은 실제 영상과 이벤트별 장면을 연결하고 ST-04는 생성된 MP4를 내려받는다. 글꼴 파일과 경기 영상은 포함하지 않는다.

## 개발·테스트 전용

저장소를 내려받고 [test/index.html](test/index.html)을 브라우저에서 열면 1920과 1280 기준으로 비교할 수 있다. 로그인 사진에는 CSS 그라데이션을 덧씌웠다. 텍스트와 재생 컨트롤은 별도 구현한다.

[시트 1](test/handball-1.jpg)과 [시트 2](test/handball-2.jpg)는 Figma 사진 레이어를 1536 × 864 JPEG로 변환한 샘플이다. [표시 영역 36개](test/crops.json)는 화면 폭별 로그인 1개, 이벤트 4개, 프리뷰 1개, 타임라인 12개를 담았다. 각 항목의 단위는 px이다.

1. `profile`과 `role`로 항목을 찾는다. `sheet`의 경로 기준은 이 문서가 있는 폴더다.
2. 바깥 상자에 `width`, `height`, `radius`와 overflow hidden을 적용한다. 이미지를 `w × h`로 조정하고 왼쪽 위 기준 `x, y`만큼 이동한다. [로그인 예시](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-3)와 [프리뷰 예시](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-582)를 비교한다.
3. 배포 전 빌드 산출물과 네트워크 요청에 두 JPG와 테스트 페이지가 없는지 확인한다. 운영 로그인 배경을 교체하고 두 크기에서 텍스트 가독성과 잘림을 확인한다.

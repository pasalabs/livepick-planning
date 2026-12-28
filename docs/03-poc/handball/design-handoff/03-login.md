# ST-01 로그인과 계정

[명세 목차](README.md) · [H리그 1차 기획](../README.md)

[1920 화면](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-2) · [1280 화면](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-868) · [인증 오류](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=63-36654) · [재인증](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=130-600) · [계정 메뉴](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=130-411)

## 진입과 구성

인증이 필요한 사용자는 LivePick 공통 계정으로 로그인한다. 첫 진입과 편집 중 재인증의 복귀 위치를 구분한다.

| 구성 요소 | 입력과 표시 | 동작 |
|---|---|---|
| 이메일 | 이메일 주소 입력, 예시 주소는 안내용 | 최초 로그인에 사용한다. 재인증 시 이전 계정을 확인할 수 있게 한다. |
| 비밀번호 | 입력값을 가린다. | 재인증 시 다시 입력한다. |
| 로그인 | 이메일과 비밀번호가 필요하다. | 인증 결과와 Studio 접근 권한을 확인한다. |
| 계정 메뉴 | 사용자 이름, 이메일, 서비스와 역할 | 로그아웃 확인창을 연다. |

## 결과별 처리

- 최초 인증 성공 시 경기 목록으로 이동한다. 인증 실패 시 입력 영역에 ‘이메일 또는 비밀번호를 확인하세요.’를 표시하고 다시 제출할 수 있게 한다.
- Studio 권한이 없으면 [서비스 접근 제한](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=130-1359)을 표시하고 다른 계정으로 로그인하도록 안내한다.
- 세션이 만료되면 편집을 중단하고 다시 로그인을 안내한다. 같은 계정이 재인증에 성공하고 해당 경기 접근 권한이 유지되면 편집하던 장면으로 돌아간다.
- 재인증 실패 시 비밀번호 재입력과 다른 계정 로그인을 제공한다. 다른 계정으로 전환할 때는 이전 편집 세션을 승계하지 않는다.
- 로그아웃 확인을 취소하면 현재 화면을 유지한다. 확정하면 Studio 세션을 종료하고 로그인 화면으로 돌아간다. 구간 저장 실패가 남아 있으면 먼저 [미저장 상태](08-error-handling.md)를 안내한다.

## 완료 기준

- 틀린 로그인 정보와 인증은 됐지만 Studio 권한이 없는 경우가 서로 다른 화면으로 처리된다.
- 세션 만료 후 같은 계정은 권한을 다시 확인하고 장면으로 복귀한다. 다른 계정에는 이전 구간과 다운로드 내역이 나타나지 않는다.

[← 공통 레이아웃과 화면 이동](02-navigation.md) · [ST-02 경기 목록 →](04-match-list.md)

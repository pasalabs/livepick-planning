# 개발팀 공유 문안

LivePick Studio H리그 1차 개발 자료를 공유드립니다.

[개발 전달 패키지](https://github.com/pasalabs/livepick-planning/blob/main/docs/03-poc/handball/design-handoff/README.md) · [Figma 개발 전달 보드](https://www.figma.com/design/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=158-1979) · [프로토타입](https://www.figma.com/proto/MGWvlrr1alQzP77StwgKxp/LivePick-Studio?node-id=134-446&starting-point-node-id=134-446&scaling=scale-down)

이번 범위는 로그인 → 경기 선택 → 실시간 이벤트 확인 → 프리뷰와 구간 수정 → 영상 생성 요청 → 개별 MP4 다운로드입니다. 합본, 템플릿, 자동 크롭은 제외합니다.

먼저 한 경기에서 시작점을 5초 앞당겨 요청하고, 생성 중 AI 구간을 복원해 두 번째 요청을 보내 주세요. 두 파일 모두 요청 당시 구간으로 생성되고 다른 사용자의 작업이 표시되지 않는지 확인해 주세요.

- 프론트엔드는 두 해상도의 화면과 오류 복구, 백엔드는 사용자별 저장·요청·다운로드 권한, 영상 처리 담당자는 원본 FPS와 양 끝 프레임을 확인해 주세요.
- 테스트용 핸드볼 사진은 운영 배포에서 제외합니다. 로그인 배경은 운영용으로 교체할 예정입니다.
- 구현 후 [검수 시나리오](https://github.com/pasalabs/livepick-planning/blob/main/docs/03-poc/handball/design-handoff/10-qa-scenarios.md)에 따라 [결과 양식](https://github.com/pasalabs/livepick-planning/blob/main/docs/03-poc/handball/design-handoff/11-qa-results.md)을 검수 이슈에 복사해 주세요. 현재 실서비스 검수는 미실행입니다.

연동 과정에서 명세와 다른 동작이 발견되면 화면 번호와 검수 ID, 재현 조건을 함께 남겨 주세요.

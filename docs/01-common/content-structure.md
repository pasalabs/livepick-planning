# LivePick 콘텐츠 관리 구조

2026-12-17 · 스포츠 및 일반 영상 콘텐츠 공통 · 관리 단위와 관계 확정

| 관리 단위 | 정의 |
|---|---|
| Workspace | 콘텐츠와 접근 권한을 관리하는 최상위 작업 공간 |
| Project | 대회, 프로그램, 캠페인 등 업무 목적에 따라 콘텐츠를 관리하는 단위 |
| Source | 실시간으로 수신하거나 파일로 업로드한 원본 영상 |
| Event | 원본 영상에 연결된 주요 사건이나 장면 정보 |
| [Clip](clip-policy.md) | 하나의 원본 영상에서 특정 구간을 선택해 제작한 영상 |
| [Highlight](highlight-policy.md) | 기존 클립이나 원본에서 선택한 여러 구간을 조합해 제작한 하나의 영상 |
| [Collection](collection-policy.md) | 목적에 따라 클립과 하이라이트를 묶은 목록 |

예를 들어 골 장면 세 개를 이어 붙인 영상은 Highlight이고, 골 장면 영상 세 개를 개별로 선택해 볼 수 있도록 묶은 목록은 Collection이다.

## 콘텐츠 간 관계

### 프로젝트와 원본

- 하나의 Workspace에 여러 Project를 만들 수 있다.
- 하나의 Project에 여러 Source를 등록할 수 있다.
- 같은 Workspace에서는 부여받은 권한에 따라 여러 Project의 콘텐츠를 함께 활용할 수 있다.

### 영상 제작

- 하나의 Source에서 여러 Event와 Clip을 생성할 수 있다.
- Event가 없어도 사용자가 Source의 구간을 직접 지정해 Clip을 만들 수 있다.
- 여러 Source에서 선택한 구간을 조합해 하나의 Highlight를 만들 수 있다.

### 컬렉션 구성

- 하나의 Collection에 여러 Clip과 Highlight를 함께 등록할 수 있다.
- 같은 Clip이나 Highlight를 여러 Collection에 등록할 수 있다.

[콘텐츠 검수 및 승인 정책](approval-policy.md) · [이벤트 관리 정책](event-policy.md) · [고객사와 작업 공간](organization-workspace.md) · [사용자 권한 관리](access-control.md)

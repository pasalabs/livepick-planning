# LivePick 서비스 개발 로드맵

2026-12-17 · LivePick 전체 서비스

## 확정된 개발 순서

| 단계 | 대상 서비스 |
|---|---|
| 1차 | [Admin](../02-services/admin/), [Studio](../02-services/studio/), [Play](../02-services/play/) |
| 2차 | [Manager](../02-services/manager/), [CMS](../02-services/cms/), [Insights](../02-services/insights/) |
| 3차 | [Developers](../02-services/developers/) |

## 1차 서비스 범위 · 확정

| 서비스 | 담당 기능 |
|---|---|
| [Admin](../02-services/admin/06-policies/) | 고객사·조직·사용자·권한 관리, 콘텐츠 수집·관리, AI 분석, 검수·승인·배포 |
| [Studio](../02-services/studio/06-policies/) | 콘텐츠 탐색·제작·편집, 승인 요청·결과 확인, 인코딩, 다운로드 |
| [Play](../02-services/play/06-policies/) | 승인된 콘텐츠 중 Play에 공개 중인 버전 탐색·시청 |

## 2차 기능 분리 · 확정

1차에 Admin에서 제공하는 고객 운영 기능을 다음과 같이 분리한다.

- **Manager**에서 고객사 조직·권한, 콘텐츠 수집 및 AI 분석을 관리한다.
- **CMS**에서 콘텐츠 관리·검수·승인·배포를 담당한다.

## 미정

- 1차 배포 대상 채널
- 단계별 세부 기능과 출시 일정

[서비스별 역할과 기능](../00-overview/service-structure.md)

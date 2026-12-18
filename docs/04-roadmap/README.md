# LivePick 서비스 개발 로드맵

2026-12-18 · LivePick 전체 서비스

## 확정된 개발 순서

| 단계 | 대상 서비스 |
|---|---|
| 1차 | [Admin](../02-services/admin/), [Studio](../02-services/studio/), [Play](../02-services/play/) |
| 2차 | [Manager](../02-services/manager/), [CMS](../02-services/cms/), [Insights](../02-services/insights/) |
| 3차 | [Developers](../02-services/developers/) |

## 1차 서비스 범위 · 확정

| 서비스 | 담당 기능 |
|---|---|
| [Admin](../02-services/admin/06-policies/) | 고객사·조직·사용자·권한 관리(프로젝트별 역할 상속·추가·대체, 개별 권한 설정 및 콘텐츠별 접근·다운로드 제한 포함), 콘텐츠 수집·관리, AI 분석, 검수·승인·배포 |
| [Studio](../02-services/studio/06-policies/) | 콘텐츠 탐색·제작·편집, 승인 요청·결과 확인, 인코딩, 다운로드 |
| [Play](../02-services/play/06-policies/) | 승인된 콘텐츠 중 Play에 공개 중인 버전 탐색·시청 |

## 2차 기능 분리 · 확정

1차에 Admin에서 제공하는 고객 운영 기능을 다음과 같이 분리한다.

- [Manager](../02-services/manager/06-policies/)에서 고객사 조직·권한, 프로젝트 관리, 콘텐츠 수집 및 AI 분석을 담당한다.
- [CMS](../02-services/cms/06-policies/)에서 콘텐츠 관리·검수·승인·배포를 담당한다.

## 외부 크리에이터 참여 방식

| 단계 | 지원 범위 |
|---|---|
| 1차 | Admin에서 고객사가 외부 크리에이터를 직접 초대하고 [프로젝트·원본 영상·컬렉션·클립·하이라이트 단위](../01-common/access-control.md)로 재창작 범위를 지정한다. 초대를 수락한 크리에이터는 Studio에서 해당 콘텐츠로 작업한다. |
| 향후 확장 | 직접 초대를 유지하면서 여러 크리에이터가 캠페인에 참여하도록 지원한다. 캠페인별 이용 대상·기간, 결과물 제출·승인·배포 조건을 관리하고 성과에 따른 수익 배분·정산으로 확장한다. |

캠페인 및 정산 기능의 도입 시점과 세부 정산 기준은 미정이다.

## 미정

- 1차 배포 대상 채널
- 단계별 세부 기능과 출시 일정

[서비스별 역할과 기능](../00-overview/service-structure.md)

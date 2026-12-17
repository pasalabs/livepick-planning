# LivePick 기획 문서 검토

2026-12-17 · 전체 서비스 · 검토 기준 8d81049 · 정책 변경 없음

제품 개요, 공통 정책 20건, 서비스별 기획, PoC와 로드맵을 대조했다. 확정된 정책끼리 직접 충돌하는 내용은 발견하지 못했다. 다만 여러 정책이 동시에 적용될 때 처리 기준이 빠진 경우가 있다.

## 1차 화면 설계 전 결정할 사항 · 제안 순서

| 순서 | 확인한 내용 | 결정할 사항 |
|---|---|---|
| 1. Admin 접근 | [1차 Admin](../04-roadmap/README.md)은 고객 운영 업무도 맡는다. [서비스 구성](../00-overview/service-structure.md)은 2차 분리 후 기준이다. | 고객사 담당자와 운영 대행자가 Admin에서 볼 수 있는 메뉴와 작업 공간은 어디까지인가? |
| 2. 승인 요청 | [승인 정책](../01-common/approval-policy.md)상 제작자가 요청하고 승인자가 검수한다. | Studio에서 특정 버전을 승인 요청하고 Admin에서 검수할 것인가? 반려 사유는 어디에서 확인하는가? |
| 3. 다운로드 | [인코딩 정책](../01-common/encoding-policy.md)은 다운로드 권한을 요구한다. [배포 정책](../01-common/distribution-policy.md)은 승인된 콘텐츠만 허용한다. | 권한이 있는 제작자는 승인 전에도 결과물을 다운로드할 수 있는가? |
| 4. Play 공개 | [계정 정책](../01-common/account-policy.md)은 비로그인 시청을 허용할 수 있다. [배포 정책](../01-common/distribution-policy.md)은 예약 배포를 지원한다. | 승인 후 Play 배포 전이나 공개 기간 종료 후에는 목록과 기존 재생 링크를 어떻게 처리하는가? |

## 운영 중 예외 처리 · 미정

| 상황 | 확인할 기준 |
|---|---|
| [컬렉션](../01-common/collection-policy.md) 승인 후 자동으로 항목 추가 | 자동 갱신도 재승인 대상인지, 검수 중에는 기존 목록을 유지하는지 |
| 예약 배포 전 또는 게시 후 [승인 취소](../01-common/approval-policy.md) | 대기·재시도 작업 중단 여부, Play 노출 중단 시점, 삭제할 수 없는 외부 게시물의 후속 조치 |
| 참여자가 제한된 [프로젝트](../01-common/project-policy.md)의 영상을 다른 프로젝트와 함께 편집 | [하이라이트](../01-common/highlight-policy.md)의 소속과 열람 범위, 원본 접근 권한 회수 후 재편집 가능 여부 |
| [작업 공간](../01-common/organization-workspace.md) 영구 삭제 시 사용 중인 자산 존재 | [자산 삭제 제한과 휴지통](../01-common/media-asset-policy.md)을 작업 공간 전체 삭제에도 적용하는지 |
| 사용 제한을 선택한 고객이 [녹화](../01-common/source-policy.md) 도중 [한도](../01-common/usage-billing-policy.md) 초과 | 진행 중인 녹화를 중단할지, 신규 요청부터 제한할지 |

## 중복 정리 · 제안

- [클립](../01-common/clip-policy.md)과 [하이라이트](../01-common/highlight-policy.md)에는 각각의 구간 구성과 편집 차이를 남기고 승인·인코딩·배포 절차는 공통 정책을 링크한다.
- [배포 정책](../01-common/distribution-policy.md)에는 채널별 결과와 외부 URL을, [감사 로그](../01-common/security-audit-policy.md)에는 기록 대상과 조회·보관 기준을 둔다.
- [사용자 역할](../01-common/user-roles.md)에는 담당 업무를, [권한 정책](../01-common/access-control.md)에는 역할별 권한표를 둔다. CMS의 ‘콘텐츠 관리 담당자’가 기존 역할 중 누구인지 명시한다.

## 후속 기획 · 미정

- 출시 범위 — [우선 고객군](../00-overview/target-customers.md), 1차 외부 배포 채널, 단계별 세부 기능과 일정
- 운영 기준 — 자산별 보관 기간, 만료 알림 시점, 휴지통 보관 기간
- [요금](../00-overview/business-model.md) — 월간·연간·시즌 구독은 확정했다. 시즌 시작·종료와 제공량 산정 기간, 가격·제공량·초과 단가, 초기 운영 대행 비용 반영 방식은 미정이다.

7개 서비스의 상세 문서 49개는 작성 양식 단계다. 1차 역할별 접근 범위를 정한 뒤 [Studio](../02-services/studio/README.md) 요구사항과 검증 시나리오부터 작성하고, 고객별 PoC에는 적용 범위와 차이점을 기록한다.

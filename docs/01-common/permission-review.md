# LivePick 권한 정책 종합 검토

2026-12-18 · 7개 서비스 · 역할·참여 유형·시청자 구분과 권한 적용 기준

## 검토 결과

기존 11개 항목은 업무 역할 9개, 운영 대행 참여 유형 1개, 일반 시청자 유형 1개다. 운영 대행 표시나 Play 시청만으로 업무 권한이 생기지 않는다. [역할별 서비스 접근표](user-roles.md#서비스별-기본-접근-요약)와 [공통 판단 순서](access-control.md#권한-판단-순서)를 함께 적용한다.

| 검토 영역 | 정합성 보완 내용 | 기준 문서 |
|---|---|---|
| 역할과 인증 | 내부 전용 계정, 통합 계정, 운영 대행 위임을 구분한다. 같은 계정이라도 고객사별로 권한을 분리한다. | [계정](account-policy.md) · [역할](user-roles.md) |
| 서비스 이전 | 1차 Admin의 고객사 업무를 2차 Manager·CMS로 이전할 때 역할을 유지한다. 고객사 계정에 내부 Admin 권한은 생기지 않는다. | [출시 단계](../04-roadmap/) |
| 상속과 예외 | 역할 대체 시 상위 개별 권한을 제외한다. 프로젝트 작업에는 개별 설정을 반영하며 Workspace 관리 권한은 분리한다. | [권한 관리](access-control.md) · [프로젝트](project-policy.md) |
| 콘텐츠 | 원본 조회·다운로드·삭제를 구분한다. 검수 대상도 콘텐츠 접근 제한을 따른다. 파생물 접근 완화, 검수 승인, 외부 배포를 따로 확인한다. | [원본](source-policy.md) · [출력](encoding-policy.md) · [승인](approval-policy.md) · [배포](distribution-policy.md) |
| 참여와 알림 | 전체 참여 프로젝트도 사용자별 참여 만료가 우선한다. 역할만 만료될 때와 재참여할 때의 예외 처리를 구분한다. | [참여](organization-workspace.md) · [알림](notification-policy.md) |
| 감사와 보안 | 운영 로그, 본인 이력, 타인 이력, 내보내기 권한을 구분한다. 내부 상세 사유는 관리자에게만 제공한다. | [감사와 재인증](security-audit-policy.md) |
| 검증 | 서비스별로 정상 경로와 거부 경로를 연결했다. 아래 항목은 기획 검증 기준이며 제품 실행 결과가 아니다. | [서비스 목차](../02-services/) |

## 서비스별 검증 경로

| 단계 | 정책 | 검증 초점 |
|---|---|---|
| 1차 | [Admin](../02-services/admin/06-policies/) | [ADM-REQ-001~015](../02-services/admin/07-validation/) · 계정 격리, 상속, 콘텐츠, 참여, 변경, 감사, 사용자 지정 역할 |
| 1차 | [Studio](../02-services/studio/06-policies/) | [제작자와 외부 크리에이터](../02-services/studio/07-validation/) · 복제, 원본·결과물 다운로드, 템플릿 |
| 1차 | [Play](../02-services/play/06-policies/) | [시청 조건](../02-services/play/07-validation/) · 공개 상태, 로그인, 승인 취소 |
| 2차 | [Manager](../02-services/manager/06-policies/) | [MGR-REQ-001~005](../02-services/manager/07-validation/) · MFA, 위임, 프로젝트와 감사 권한 |
| 2차 | [CMS](../02-services/cms/06-policies/) | [CMS-REQ-001~006](../02-services/cms/07-validation/) · 운영자·승인자·배포자 업무 분리 |
| 2차 | [Insights](../02-services/insights/06-policies/) | [성과 집계](../02-services/insights/07-validation/) · 참여 종료 후 합계와 다운로드 범위 |
| 3차 | [Developers](../02-services/developers/06-policies/) | [연동 관리](../02-services/developers/07-validation/) · 사용자와 키의 권한 분리, 회수 후 재검증 |

## 내보내기 재인증 범위 · 확정

[재인증 결과 재사용 기준](security-audit-policy.md#재인증-결과-재사용-범위)에 따라 10분 동안 인증 범위 내 축소와 형식·정렬 변경을 허용한다. 범위 확대, 고객사 변경, 내부 상세 사유 추가는 재인증한다.

## 사용자 지정 역할 수정·삭제 · 확정

[공통 역할 상태](access-control.md#공통-역할-상태-상속)는 Organization 기본 상태와 Workspace 제한 중 더 엄격한 쪽을 적용한다. 프로젝트에는 별도 상태를 두지 않는다.

[신규 부여 중지](access-control.md#사용자-지정-역할-상태)는 기존 권한을 유지한다. 비활성화는 배정을 남기고 해당 역할의 권한을 중지한다. 재활성화해도 만료·회수된 권한은 복원되지 않는다.

[버전 보관](access-control.md#사용자-지정-역할-버전-보관)은 역할의 삭제 여부로 구분한다. 사용 중이거나 미사용인 역할은 전체 버전을 보관하고, 삭제된 역할의 이력은 감사 로그 보관 정책을 따른다.

[이전 버전 복원](access-control.md#사용자-지정-역할-버전-관리와-복원)은 권한 구성만 새 버전에 반영한다. 현재 배정과 프로젝트 예외를 유지하고 삭제된 역할은 제외한다.

[역할 수정](access-control.md#사용자-지정-역할-수정)은 최종 확인 후 모든 기존 사용자에게 즉시 적용한다. 프로젝트 예외와 독립 복제본을 유지하고 변경 전후의 권한 구성을 기록한다.

고객사 관리자는 [공통·전용 역할](access-control.md#사용자-지정-역할-관리-범위)의 영향을 확인하고 배정을 대체하거나 회수한 뒤 [삭제](access-control.md#사용자-지정-역할-삭제)한다. 삭제 사유는 필수이며 기존 이력은 유지한다.

## 미정 사항

| 우선 검토 항목 | 확정된 범위 | 추가로 결정할 사항 |
|---|---|---|
| 인증 세부 기준 | 필수 MFA 대상과 회수 즉시 반영 | 세션 만료 시간, MFA 복구 절차, Developers 추가 인증 대상 작업 |
| 외부 연동 | 사용자 권한과 API Key 권한 분리 | 키에 허용할 데이터 범위의 설정 단위 |

[공통 정책 목차](./)

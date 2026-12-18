# 의사결정 이력

결정 일자, 검토한 대안, 결정 사유와 영향받는 문서를 정리하는 공간입니다.

## 2026-12-18 · 권한 정책 정합성 검토

**확정** · [권한 정책 종합 검토](../01-common/permission-review.md)

- 역할별 설명과 공통 상속 기준을 대조했다. Workspace 부여 여부만으로 판단하던 설명에 프로젝트별 허용·제한과 콘텐츠 접근 조건을 반영했다.
- 콘텐츠 제작자에게 Workspace 템플릿 생성·수정·삭제를 모두 기본 허용한 결정을 [템플릿 관리](../01-common/template-policy.md)와 [Studio 정책](../02-services/studio/06-policies/)에 반영했다.
- [Admin](../02-services/admin/02-requirements/)의 고객사 업무가 [Manager](../02-services/manager/02-requirements/)와 [CMS](../02-services/cms/02-requirements/)로 분리될 때 기존 권한을 유지하는 기준을 검증 항목에 연결했다.
- 재인증의 동일 범위 판단 등 미정 사항은 확정 정책에서 분리했다.

## 2026-12-18 · 03-24 권한 변경 이력 내보내기 재인증

**D안 확정** · [보안 정책](../01-common/security-audit-policy.md#재인증-결과-재사용-범위) · [Admin 검증](../02-services/admin/07-validation/#재인증-결과-재사용-범위-검증)

사용자·고객사·Workspace만 비교하면 같은 공간에서 조회 기간을 확대하거나 내부 상세 사유를 추가하는 변경을 구분할 수 없다. 인증 당시의 데이터 범위와 보안 수준을 기준으로 재사용 여부를 판단한다. 기존 10분 제한과 실행 시점 권한 확인은 유지한다.

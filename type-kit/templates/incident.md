---
type: incident
domain: <허브 도메인>
status: draft
created: {{date:YYYY-MM-DD}}
last_updated: {{date:YYYY-MM-DD}}
tags:
  - incident
incident_date: {{date:YYYY-MM-DD}}
severity: P3
resolved: false
sources: []
related:
  - "[[<관련-페이지>]]"
---

# <장애/이슈 제목>

> 운영 사고 회고. 같은 일이 다시 안 일어나게 하기 위함.

## 요약
한 줄로 — 무엇이 어떻게 잘못됐고 영향이 얼마였는지.

## 타임라인

| 시각 | 사건 |
|---|---|
| HH:MM | <감지/제보> |
| HH:MM | <원인 식별> |
| HH:MM | <정상 복구> |

## 영향
- **누구에게** / **얼마나** / **무엇이 막혔나**

## 원인 (Root cause)
근본 원인 — 추측 말고 검증된 것만.

## 임시 조치 / 정상 조치
당장 막은 것 / 근본 해결 변경 (PR·커밋 링크).

## 재발 방지 액션
- [ ] <테스트 추가>
- [ ] <모니터링 강화>
- [ ] <문서화 — 어느 페이지>

## 관련
- [[policy-...]] · [[flow-...]]

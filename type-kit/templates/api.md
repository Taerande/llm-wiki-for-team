---
type: api
domain: <백엔드 도메인>
status: draft
created: {{date:YYYY-MM-DD}}
last_updated: {{date:YYYY-MM-DD}}
tags:
  - <tag>
sources:
  - "<prefix>/path/..."
related:
  - "[[<관련-페이지>]]"
method: GET
path: /api/...
---

# `METHOD /path`

> ⚠️ stub이면 첫 줄에 근거 한 줄(예: "FE 호출 패턴에서 역추론 — 실제 핸들러는 BE 합류 시 보강").

## 개요
- 무엇을 하는 엔드포인트인지 한 줄.
- 인증/권한 필요 여부.

## Request

```
{ field: type, ... }
```

## Response

```
{ data: { field: type, ... } }
```

## 에러 처리

| status | 동작 |
|---|---|
| 2xx | <성공> |
| 4xx | <검증 실패 / 권한> |

## 관련
- [[schema-...]] · [[flow-...]]

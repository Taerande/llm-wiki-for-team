# distill — inbox capture를 정식 위키로 통합 (collab 전용)

`inbox/<user>/`의 capture 항목을 읽어 **정식 위키**(canonical — 검토를 통과해 팀 모두가 읽는 공식 버전: `pages/`·`index.md`·`log.md`)로 통합한다. **정식 위키를 수정하는 유일한 작업.** 공통 규칙은 `AGENTS.md`(§0 원칙·§3 협업), 중립 규약은 `SCHEMA-CORE.md`(특히 §2 SSOT), 프로젝트 규약은 `SCHEMA.md`. flow 작성은 `type-kit/writing-guides/flow.md`.

> 트리거: "distill 돌려줘 / inbox 비워줘 / 위키에 반영해줘" · 주기적 자동 drain(`/loop`·cron) · 스프린트 회고.
> **`mode: collab`일 때만.** solo는 ingest가 곧 정식 위키 쓰기라 distill 불필요.

> **distill = ingest의 "수정 절반".** ingest(inbox 모드)는 새 파일만 만든다(create-only — 새 페이지 + 나가는 링크 + intent note). 기존 페이지에 사실을 박고·역링크를 걸고·index를 갱신하는 **수정**은 전부 여기서 한다.

## 핵심 불변식 (절대 어기지 마라)

1. **단일 직렬 writer.** 한 번에 distill 하나만 돈다. 동시 실행 금지(정식 위키 경합 = 금지). 당번 1명 / 단일 cron / lock으로 보장.
2. **항상 최신 정식 위키에서 시작.** 시작 시 `git pull`. 기여자는 정식 위키를 로컬 수정하지 않으므로 항상 fast-forward — 충돌 없음.
3. **git merge 절대 안 함.** 두 항목이 같은 페이지를 건드려도 textual merge 하지 마라. *현재 페이지를 읽어 LLM으로 재통합*한다. 충돌 마커가 사람한테 가면 그 설계는 실패다.
4. **정식 위키는 distill만 쓴다.** inbox는 읽고 비우기만. 사람은 git을 직접 안 본다.

## 입력 — inbox 항목 형식 (AGENTS §3)

`inbox/<user>/<date>-<slug>/` 안:
- **새 페이지** (`.md`): frontmatter 완비 + 나가는 링크(`[[기존페이지]]`).
- **`_intent.md`**: 기존 페이지에 들어갈 *추출된 사실*을 **읽을 수 있는 산문**으로 (어떤 사실·어느 페이지·왜). 전보식 화살표 덤프 ❌. **회의 줄거리 raw-dump면 거부** → 원본 재독 후 사실만 추출.
- **query 종합 페이지**: 나가는 링크만 달린 새 페이지.
- 각 파일 frontmatter provenance: `contributor`, `captured: <date>`, `sources`. (`contributor` = 기여자 `wiki-setting.yaml`의 `me:`)

## 단계 (drain loop)

1. **최신화** — `git pull` (FF). 정식 위키 최신 확보.
2. **큐 파악** — `inbox/*/`를 훑어 항목 나열. 오래된 것·저위험 우선. 사람 간 **중복 의심**(같은 대상·주제)을 먼저 묶어둔다.
3. **항목 1개 선택 → 분류** — 새 페이지 / intent note / query 종합 / correction(기존 페이지 틀림).
4. **위험도 판정 (AGENTS §3 게이트)**:
   - **저위험** (단일 도메인 신규, 무충돌 사실 추가, 명백한 dedup 갱신) → 자동 통합 진행.
   - **고위험** (cross-domain 영향, 항목 간/항목-정식 위키 모순, 페이지 분할·합병, intent note 품질 불량, SSOT 미해결) → **자동 통합 중단.** ⚠️ 표시 후 사람 검토(회고/당번)로 보류. **임의로 결정하지 마라.**
5. **SSOT reconcile (`SCHEMA-CORE.md` §2 / `SCHEMA.md` 도메인별 SSOT)** — 항목 내용이 현재 정식 위키·원본과 어긋나면 SSOT를 따른다. intent note가 raw-dump면 원본(`sources`)을 직접 열어 사실 재추출.
6. **통합 — 분해 후 분산 (AGENTS §0). 핵심: 추가가 아니라 *개선*.**
   - **새 사실은 기존 절·요약에 *녹인다*.** 겹치는 내용을 별도 bolt-on 섹션으로 덧붙이지 마라 — 중복·비대를 부른다. 겹치면 합쳐 더 명료하게(때론 더 짧게), stale한 기존 서술도 함께 갱신. **페이지는 커지는 게 아니라 좋아져야 한다.**
   - **새 페이지** → 적합한 `pages/<domain>/`로 이동 + 본문 다듬기 + **역링크**(관련 기존 페이지의 `related`/본문에 `[[새페이지]]` 추가).
   - **intent note** → 각 사실을 대상 기존 페이지의 *맞는 자리*에 통합. 별도 섹션 남발·회의록 단위 페이지 금지.
   - **dedup** → `index.md` 먼저 확인. 같은 페이지가 있으면 새로 만들지 말고 **갱신**. 사람 간 중복 종합은 하나로 합병.
   - **sources 검증 (AGENTS §0 / `SCHEMA-CORE.md` §6)** → 박는 모든 단정이 sources 안에 있어야 한다. 불확실하면 ⚠️ TODO + `status: draft`.
7. **provenance 기록** — 영향 페이지 `sources`에 원본 추가, `log.md`에 append:
   `## [<distill일>] distill | <user> capture(<captured일>) → [[페이지들]]`
8. **index.md 갱신** — 신규/이동 페이지 카탈로그 반영.
9. **inbox 항목 비우기** — 처리 완료 항목 삭제(또는 `inbox/_processed/`로 이동). zero-inbox.
10. **반복** — 큐가 빌 때까지. 고위험 보류 항목은 남겨두고 사람 검토 대기.
11. **자동 lint** — 이번 distill로 5장+ 신규/수정이면 종료 시 `lint` 자동 호출(ingest와 동일).

## 충돌·모순 처리

- **같은 페이지를 두 항목이 건드림** → git merge ❌. 첫 항목 통합 후, 둘째 항목은 *방금 갱신된 최신 페이지*를 읽고 그 위에 통합. (직렬이라 자연 해소.)
- **진짜 내용 모순** (A "X다" vs B "X 아니다") → SSOT(코드/회의록)로 arbitration. 못 풀면 양쪽을 ⚠️ 박스로 병기 + `status: draft` + 회고 안건. **임의로 한쪽 채택 금지.**
- **dead code·dangling** → ingest 규칙과 동일. dangling은 미래 작업 신호라 0으로 만들 필요 없음.

## 묻기 vs 자동

- **자동**: 저위험 단일 도메인 신규, 무충돌 사실 추가, 명백한 dedup 갱신.
- **묻기(고위험)**: cross-domain 영향, 항목 간/항목-정식 위키 모순, 페이지 분할·합병 판단, intent note raw-dump, SSOT로 안 풀리는 충돌.

## 직렬화·운영

- distill은 **한 번에 하나.** 자동 drain은 단일 cron/`/loop`로, 수동은 당번 1명이.
- 연속 drain(저위험) + 회고(고위험 검토) 병행.
- inbox 건강은 `lint`가 리포트(가장 오래된 미distill 항목, 사람별 backlog, 중복 의심) — AGENTS §3.

## 예시 흐름

### 예시 1 — 저위험 신규 페이지 (자동)
> `inbox/alice/2026-06-01-screen-설정/screen-설정.md` (새 화면, `[[state-auth]]` 나가는 링크).
> → 분류: 신규 / 저위험. → `pages/<fe도메인>/`로 이동, `state-auth`에 역링크 추가, index/log 갱신, inbox 항목 삭제.

### 예시 2 — intent note (분해 후 분산)
> `inbox/bob/2026-06-01-회의/_intent.md`: "결정 A → [[idea-bm-모델]] / 검토 B 필요 → [[idea-bm-모델]] §TODO".
> → 각 사실을 `idea-bm-모델`에 박음. 새 페이지 안 만듦. sources에 원본 추가. (raw 줄거리였으면 원본 재독 후 사실만 추출.)

### 예시 3 — 고위험 모순 (보류)
> alice "기간 3일" vs bob "기간 2일" → 모순 감지 → 코드(SSOT) 확인. 명확하면 그걸로 통합. 불명확하면 해당 정책 페이지에 ⚠️ 박스 병기 + `status: draft` + 회고 안건. **임의 채택 금지.**

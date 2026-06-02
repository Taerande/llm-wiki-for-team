# 위키 운영 규칙 (에이전트 공용 — 척추)

이 위키는 **LLM이 유지하는 살아있는 조직 지식 베이스**다. 사람은 자료·질문을 던지고, 에이전트는 위키를 읽기·작성·교차참조·일관성 유지한다.

이 파일은 모든 에이전트(Claude Code / Cursor / Codex / Antigravity …) 공용 **척추**. 작업 전 먼저 읽는다. 도구 중립 규약은 `SCHEMA-CORE.md`, **이 프로젝트의** 도메인·type·용어는 `SCHEMA.md`, 절차는 `commands/*.md`.

> **도구별 진입은 전부 얇은 stub** — Claude Code `CLAUDE.md`·`.claude/`, Cursor `.cursor/`, 기타 도구의 해당 메커니즘. 전부 이 파일과 `commands/`를 가리킨다. **규칙·절차를 도구별로 중복 작성 금지.**
> **언어**: 본문 언어는 프로젝트가 정한다(`SCHEMA.md`). 코드 식별자·경로·HTTP 메서드는 영어.

---

## 0. 단 하나의 원칙 (척추)

> **위키는 살아있는 단일 문서고, 너는 그 정원사다.**
> 모든 작업(ingest · query · lint · distill)은 위키를 **— 더 크게가 아니라 읽는 사람에게 더 명료·정합하게 —** 만드는 것이다.

거의 모든 규칙은 여기서 *파생된다*. 외울 항목이 아니라 귀결이다:

- **심기 전에 화단을 본다.** 자료를 넣거나 답을 file-back하기 전에 `index.md` → 관련 페이지를 먼저 읽는다. 이미 있으면 새로 만들지 말고 개선 — 신규처럼 보여도 대개 기존 보강이다.
- **녹여넣기 > 덧붙이기.** 새 사실은 기존 글의 *맞는 자리*에 녹인다. 별도 bolt-on 섹션·중복 금지. **페이지는 커지는 게 아니라 좋아져야 한다.**
- **분해 후 분산.** 한 자료의 사실들을 의미 단위로 흩어 알맞은 페이지에 박는다. 한 회의에서 5개 결정이 나오면 회의록 페이지 1장이 아니라 영향받는 5개 페이지에. **원본 줄거리를 그대로 옮기면 그건 흡수가 아니라 RAG 후퇴.**
- **거울이지 원본이 아니다.** 위키는 SSOT(코드·회의록)를 따라가는 거울. `sources`에 적은 건 실제로 읽었어야 하고, 확인 못 한 건 단정 말고 ⚠️ 플래그, 어긋나면(모순) 덮지 말고 표면화.
- **사람이 읽는다.** 완결된 산문·표. 전보식 화살표(`→`) 덤프 금지. 마크다운으로 안 보이면 Obsidian 테마 변수를 쓴 raw HTML 허용 — 단 같은 내용의 마크다운 미러를 `<details>`로 동반(grep·diff용).
- **부정형 결정도 박는다.** "안 하기로 한 결정"도 ADR로 (예: 어떤 기능을 '도입 보류'한 결정도 idea 페이지로). 다음에 같은 검토 반복 회피.
- **단조 증가를 경계한다.** ingest는 더한다; lint는 합치고·솎고·끊어 누른다. "페이지가 늘었다 = 좋다"가 아니다. 같은 현실을 **더 적은 페이지로 더 정확히** 덮으면 성공.
- **원본 사라져도 위키만으로 의도 복원 가능해야** — 이게 흡수 완료의 검증 기준.

### razor — 규칙을 찾기 전에 이걸 먼저

> "선의의 정원사라면 이 원칙에서 이 행동이 나오는가?"
> **예** → 원칙대로 한다 (규칙 목록 뒤지지 마라).
> **아니오** — 행동이 *임의 규약·도메인 사실·도구 제약·안전경계*에 걸릴 때만 → `SCHEMA-CORE.md`(도구 중립 규약) 또는 `SCHEMA.md`(이 프로젝트의 도메인·type·용어)를 본다.

---

## 1. 규약은 두 곳에 — CORE(중립) & SCHEMA(프로젝트)

원칙(§0)이 **못 만드는 것**은 두 종류다. 페이지를 **쓰거나·분류하거나·이름 짓거나·frontmatter를 채우기 전에 읽어라** (auto-load 안 되므로 명시적으로).

| 파일 | 소유 | 담는 것 |
|---|---|---|
| **`SCHEMA-CORE.md`** | 엔진 (모든 위키 공통, sync로 갱신) | YAML 안전·파일명·링크·이미지·본문 길이/시각화·원본&`wiki-setting`·디렉토리 구조·본문 작성 규약·sources 검증 |
| **`SCHEMA.md`** | **이 프로젝트** (`wiki-init`이 작성, sync가 절대 안 덮음) | 도메인 정의·page type 목록·도메인 용어 사전·(선택) 플랫폼/UX 특이성 |

> 아직 `SCHEMA.md`가 없으면 이 위키는 부트스트랩 전이다 → `wiki-init`을 먼저 실행한다(`commands/wiki-init.md`).

---

## 2. 연산 — `commands/`에 위임 (도구 중립 단일 출처)

절차는 `commands/*.md`. 이 파일은 척추(§0)와 위임(여기)만. **체크리스트를 복제하지 마라** — 각 command가 §0에서 파생하고 `SCHEMA-CORE.md`/`SCHEMA.md`를 참조한다.

| 작업 | 절차 (단일 출처) | 트리거 |
|---|---|---|
| **ingest** | `commands/ingest.md` | "위키에 넣어줘", "/ingest" |
| **query** | `commands/query.md` | 위키 기반 질문 (광범위하면 먼저 좁힘) |
| **lint** | `commands/lint.md` | "점검해줘", "/lint" |
| **distill** | `commands/distill.md` | "inbox 비워줘" (collab 전용) |
| **wiki-init** | `commands/wiki-init.md` | 신규 위키 부트스트랩 (1회) — 도메인·type·용어 작성 |
| **wiki-sync** | `commands/wiki-sync.md` | 엔진 업스트림 갱신 (CORE·연산만 덮고 SCHEMA·pages 보존) |

> **도구별 호출은 얇은 stub이 `commands/`를 가리킨다.** Claude Code는 `.claude/skills/`(설명 기반 자동 트리거) + `.claude/commands/`, Cursor 등은 `.cursor/commands/`. 어디서 부르든 본체는 `commands/`. 사람이 *"commands/ingest.md 따라줘"* 라고만 해도 동작한다.

핵심 자동화 (원칙에서 안 나오는 운영 약속):
- **ingest/distill로 5장+ 만들어지면 끝에 자동 lint** (사용자 요청 없이).
- **lint는 작업 단위 git commit = 안전망.** 거슬리면 `git revert`.
- **dangling 링크는 0으로 만들 필요 없음** — 의도된 미래 작업 신호. 단 lint가 모든 dangling을 promote/de-link/keep 중 하나로 *처분*은 한다("방치 0").
- **flow류(cross-stack 서사) 페이지가 있으면 `type-kit/writing-guides/flow.md`를 먼저 읽어라** — 단, 그 type을 이 프로젝트가 채택했을 때만(`SCHEMA.md` 확인).

---

## 3. 협업 — capture & distill (collab 모드)

> `mode: collab`일 때만 (`SCHEMA-CORE.md` §원본&설정). `solo`(기본)는 N=1 특수형 — ingest가 곧 정식 위키 쓰기.

**불변식**: 정식 위키(`pages/`·`index.md`·`log.md`)를 쓰는 작업은 **distill 하나뿐, 한 번에 하나씩(직렬).** 기여자는 자기 `inbox/<me>/`에 *새 파일만* 더한다 → git merge 없음, 충돌 마커 없음.

```
inbox/<user>/   ← capture (사람별, create-only). ingest/query 결과가 여기로.
   ↓ distill (직렬 단일 writer = 편집 게이트)
pages/ index.md log.md   ← 정식 위키. distill만 수정.
```

| 동작 | scope |
|---|---|
| ingest | inbox, **create-only** (기존 페이지 수정 ❌) |
| query | 정식 위키 읽기 + 자기 inbox / file-back은 inbox create-only (남의 inbox 안 읽음) |
| distill | 정식 위키, 직렬 단일 writer |

- **distill = 편집 게이트.** 저위험(단일 도메인 신규·무충돌 사실)은 자동 통합; 고위험(cross-domain·모순·dedup·SSOT 미해결)은 사람 검토. (lint 위험도 원리와 동일.)
- **git merge 절대 안 함.** 두 항목이 같은 페이지를 건드리면 *최신 정식 위키를 읽어* LLM으로 재통합. 모순은 SSOT로 arbitration, 못 풀면 ⚠️ 병기 + 회고 안건 — 임의 채택 금지.
- **사람은 git을 직접 안 본다.** 격리·diff·통합은 command가 운전. 이 선이 깨지면 협업 모델이 철학을 배반한 것.

---

## 4. 메타

- 이 파일은 **척추(§0) + 위임(§2~3)** 만. 도구 중립 규약은 `SCHEMA-CORE.md`, 프로젝트 규약은 `SCHEMA.md`, 절차는 `commands/*.md`. **같은 내용 중복 작성 금지** — 규칙은 §0에서 파생하거나 두 SCHEMA를 *참조*한다, 복사하지 않는다.
- 도구 stub(`CLAUDE.md`·`.cursor/…`·`.claude/…`)에 규칙·절차 복제 금지 — 전부 이 파일과 `commands/`를 가리킨다.
- **엔진(이 파일·`SCHEMA-CORE.md`·`commands/`·`type-kit/`)은 `wiki-sync`로 업스트림에서 갱신된다.** 프로젝트 소유(`SCHEMA.md`·`pages/`·`wiki-setting.yaml`)는 절대 안 덮인다.
- 새 type·워크플로우 변경은 사용자 승인 후. **schema도 정원손질 대상** — 주기적으로 §0에서 파생되는 규칙이 SCHEMA에 중복으로 쌓였는지 lint.

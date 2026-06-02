# wiki-init — 신규 위키 부트스트랩 (1회)

`git clone`으로 받은 엔진 골격을 **이 프로젝트 전용 위키**로 만든다. 엔진은 빈 골격일 뿐 — 이 절차가 도메인·type·용어를 채워 위키를 굴러가게 한다. 공통 원칙은 `AGENTS.md` §0, 중립 규약은 `SCHEMA-CORE.md`.

> 트리거: clone 직후 1회. "wiki-init", "/wiki-init", "위키 초기화해줘".
> 전제: 이 폴더(`.claude/`·`commands/`가 보이는 곳)에서 에이전트를 열어야 한다. **재실행 가능** — 프로젝트가 자라면 다시 돌려 schema를 단단하게.

## 0. 부트스트랩 상태 감지

- `SCHEMA.md`가 **이미 있으면** → 부트스트랩 끝난 위키다. 신규 초기화 대신 **schema 정원손질 모드**로: 사용자에게 "이미 초기화됨 — 도메인/type/용어를 갱신할까요?" 물어보고, 아래 3~4단계만 (git 분리·재작성 건너뜀).
- `SCHEMA.md`가 **없으면** → 신규 위키. 1단계부터. (SCHEMA.md 골격은 이 문서 끝 **부록 A**에 있다.)

## 1. git 히스토리 분리 (clone으로 따라온 엔진 히스토리 떼기)

clone은 엔진 repo의 `.git`을 가져온다. 이 위키는 **자기만의 git**이어야 한다.

```powershell
# Windows PowerShell
Remove-Item -Recurse -Force .git
git init
```
```bash
# bash
rm -rf .git && git init
```

> 아직 아무것도 commit하지 않는다 — 4단계 끝에 첫 commit.

## 2. wiki-setting.yaml — 원본 경로 (이 위키의 토대, **사용자가 직접 채운다**)

**이 단계가 가장 중요하다.** `wiki-setting.yaml`은 위키가 거울로 삼을 원본(SSOT)이 *이 머신 어디 있는지*를 담는다 — gitignored·개인 소유. 3단계(코드 읽고 도메인·type·용어 제안)가 **전적으로 여기에 의존**하므로, 경로가 비거나 더미(`../my-frontend` 같은 예시값)면 wiki-init은 아무것도 제안할 수 없다. 대충 넘기지 말고 — **사용자가 실제 경로를 채우도록 유도하고, 디스크에서 검증한 뒤에야 3단계로 간다.**

### 2a. 파일 준비 (재실행 안전)
- `wiki-setting.yaml`이 **이미 있으면 덮지 마라** — 읽어서 현재 값을 사용자에게 보여주고 바로 2c 검증으로.
- 없으면 `wiki-setting.example.yaml`을 복사해 `wiki-setting.yaml` 생성.

### 2b. 사용자가 직접 채우도록 유도 (핵심)
- `me`(핸들)·`mode`(기본 solo)를 묻는다.
- 원본 경로는 **사용자가 제일 잘 안다** — 머신마다 다르고 개인 설정이다. **알아서 더미값으로 채우고 넘어가지 마라.**
  1. 대화에서 짐작 가는 경로가 있으면 *제안*해 초안을 적되,
  2. 명시적으로 넘긴다: **"`wiki-setting.yaml`을 열어 실제 경로를 채워주세요. 예시의 `../my-frontend` 같은 더미값은 이 머신의 실제 경로로 바꾸고, 아직 없는 원본은 비워두세요. 다 채우면 알려주세요."**
- 경로 prefix 이름(fe/be/…)은 3단계에서 정할 도메인과 맞춘다(최종 확정은 4단계).

### 2c. 검증 — 게이트 (통과 전 3단계로 못 간다)
- 채워진 `wiki-setting.yaml`을 **다시 읽어**, 비어있지 않은 각 경로가 **디스크에 실재하는지** 확인(읽기 전용).
- 결과를 한눈에 보고: `✅ fe → ../actual-fe (실재)` / `❌ be → ../my-api (없음 — 더미/오타?)`.
- **더미값(`../my-frontend` 등)·존재하지 않는 경로가 남아 있으면 다음으로 넘어가지 말고** 사용자에게 교정을 다시 요청한다. (정말 아직 없는 원본은 비워두면 됨 — 단 **최소 하나는 실재**해야 코드 읽기가 의미 있다.)
- 검증 통과 = 적어도 하나의 실재 경로 확보 → 3단계로.

## 3. 코드를 읽고 도메인·type·용어를 *제안* → 대화로 확정

**이게 wiki-init의 핵심.** `wiki-setting.yaml` 경로의 원본을 실제로 훑어보고(읽기 전용), 이 프로젝트에 맞는 구조를 *제안*한다. 고정 틀을 강요하지 마라 — **코드 모양을 보고 맞는 틀을 제안**한다.

1. **도메인 제안** — 원본 구조를 보고 최상위 분류를 제안. **원본이 코드가 아니어도 된다** — 문서·자료가 사는 구조를 본다. 예: Vue/React+API면 `front-end`/`back-end`/`service`; 데이터 파이프라인이면 `sdk`/`pipelines`/`ops`; **마케팅이면 `campaign`/`content`/`channel`; CS면 `playbook`/`policy`/`product-knowledge`.** **한 번에 하나씩 묻고 추천 답을 단다.**
2. **page type 제안** — **부록 A §2 씨앗**에서 맞는 걸 고르고, 원본을 보고 반복될 종류를 **적극 신설** 제안한다(씨앗은 출발점일 뿐, 실제론 수십 종). 사용자가 막막해하면 §2 스펙트럼(SW/마케팅/CS/공통)에서 **예시를 보여주며 함께 고른다.** 특정 type에 작성 규약(예: 서사형은 다이어그램 필수)이 필요하면 `SCHEMA.md` §4에.
3. **도메인 용어 사전** — 원본에서 핵심 용어를 추출해 제안 — 코드 enum·i18n이든, 용어집·브랜드 가이드·정책 문서·CS 매크로든. (`xxx_status` enum은 SW 예시일 뿐.) 헷갈리는 쌍(단계가 다른 개념)이 있으면 혼동 쌍으로 명시.
4. **(선택) 플랫폼/UX 특이성** — 모바일 vs PC, 티어 등 본질적으로 다른 모드가 있으면 §4에 규약, 없으면 그 절 삭제.

> grill처럼 **3~5턴 안에**, 매 턴 추천과 함께. 사용자가 "알아서 해"라고 하면 합리적 기본값으로 채우되 확정 전에 요약해 보여준다.

## 4. SCHEMA.md 작성 + 골격 완성

확정된 답으로:

1. **`SCHEMA.md` 작성** — 이 문서 끝 **부록 A: SCHEMA.md 골격**을 복사해 `{{...}}`를 확정 내용으로 채우고 안 쓰는 절·type을 삭제한 뒤 `SCHEMA.md`로 저장. (골격은 이 파일에 박혀 있어 `wiki-sync`가 갱신한다 — 프로젝트의 `SCHEMA.md`는 절대 안 덮음.)
2. **`wiki-setting.yaml` prefix 최종 맞춤** — 2b에서 임시로 둔 경로 prefix 이름(fe/be/…)을 3단계에서 확정한 도메인과 **일치**시킨다. `SCHEMA.md` 도메인 ↔ `wiki-setting.yaml` prefix ↔ 본문 `<prefix>` 가 셋 다 같은 이름이어야 한다.
3. **`AGENTS.md` 헤더** — 첫 줄 제목/소개의 "이 위키는…"을 프로젝트명으로 자연스럽게(선택). 본문 §0 원칙은 건드리지 마라.
4. **빈 골격 생성** — `index.md`(빈 카탈로그), `log.md`(빈 로그), `pages/<도메인>/` 디렉토리(도메인마다).
5. **첫 commit** — `git add -A && git commit -m "wiki-init: <프로젝트> 위키 초기화 (engine <ENGINE-VERSION>)"`. (`wiki-setting.yaml`은 gitignored라 안 들어간다 — 정상.)

## 5. 다음 단계 안내

사용자에게:
- "초기화 완료 — 이제 `ingest`로 원본을 넣으면 됩니다." 첫 ingest 대상을 제안(가장 핵심적인 코드/문서).
- 엔진 업데이트는 나중에 `wiki-sync`.

## 손대지 않는 것

- 엔진 파일(`AGENTS.md` §0·`SCHEMA-CORE.md`·`commands/`·stub)의 **내용**은 고치지 마라 — sync가 덮는다. wiki-init은 `SCHEMA.md`·`wiki-setting.yaml`·`index.md`·`log.md`·`pages/`만 만든다.

---

## 부록 A: SCHEMA.md 골격

> 4단계에서 이걸 복사해 `{{...}}`를 채우고 안 쓰는 절·type을 지운 뒤 `SCHEMA.md`로 저장한다. 여기 담는 건 §0 원칙이 못 만드는 것 중 **이 프로젝트 고유**(도메인·type·용어)뿐 — 도구 중립 규약(YAML·파일명·디렉토리)은 `SCHEMA-CORE.md`에 있으니 복제하지 마라.

```markdown
# {{프로젝트}} 위키 규약 (SCHEMA) — 프로젝트 소유

> 이 프로젝트 고유의 도메인·page type·용어. `wiki-sync`는 이 파일을 절대 안 덮는다 — 네 작업물이다.
> 도구·도메인 중립 규약은 `SCHEMA-CORE.md`.

## 1. 도메인 (고정)

위키 최상위 분류. **조직/일이 사는 구조를 따른다 — SW 조직이 아니어도 된다.** 두 도메인에 걸치는 사실은 cross-domain 허브 하나로 모은다.
- SW 제품: `front-end` / `back-end` / `service`(허브)
- 마케팅: `campaign` / `content` / `channel` / `brand`(허브)
- CS: `playbook` / `policy` / `product-knowledge` / `voice-of-customer`(허브)
- 그 외: 코드든 캠페인이든 티켓이든, 원본이 사는 구조대로.

| 폴더 (`pages/...`) | 포함 | 주 담당 | SSOT |
|---|---|---|---|
| `{{도메인1}}/` | {{무엇}} | {{누구}} | {{원본 prefix}} |
| `{{도메인2}}/` | {{무엇}} | {{누구}} | {{원본 prefix}} |
| `{{도메인3 (허브)}}/` | {{무엇}} | {{누구}} | {{원본 prefix}} |

**두 도메인에 걸치면 `{{허브}}`로.** 안쪽 폴더는 미리 만들지 마라(lint가 자동 폴더화).

## 2. page type

type은 **frontmatter·취급·작성 규약이 비슷한 "반복되는 페이지 종류"**다 — 고정 enum이 아니라 **위키가 자라며 늘어나는 레지스트리.** 실제 지식베이스엔 수십 종이 생긴다. 아래는 *씨앗*일 뿐 전부가 아니다 — 원본·축적을 보며 자유롭게 더한다. 핵심은 type 이름이 아니라 §0 원칙.

**type 새로 만드는 법** (반복이 보이면 주저 말고): `prefix-` + 한 줄 정의 + (필요시) 전용 frontmatter 필드 + (필요시 §4 작성 규약). 판단 — "이 종류 페이지가 또 나오겠는가?" 예 → type, 1회성 → 그냥 페이지.

**씨앗 — 거의 모든 조직 공통:**

| type | prefix | 한 줄 |
|---|---|---|
| `concept` | `concept-` | **실제 적용·시행된** 큰 개념/사실 |
| `idea` | `idea-` | **아직 미적용** 제안·아이디어 |
| `policy` | `policy-` | 정책·규칙 |
| `flow` | `flow-` | 흐름·프로세스 (서사형) — 작성 규약 `SCHEMA-CORE.md` §6 |
| `issue` | `issue-` | 발견한 결함·드리프트(원본↔문서 불일치) |
| `incident` | `incident-` | 실제 터진 사고 회고 |
| `glossary` | `glossary-` | 용어 정의 |
| `reference` | `ref-` | 외부 자료·링크 정리 |
| `decision` | `adr-` | 내린/안 내린 결정(ADR) |

**더 있다 — 조직 따라 골라/만들어 (예시일 뿐, 전부 아님):**
- SW: `screen`·`component`·`api`·`schema`·`config`·`integration`·`migration`·`runbook`·`spec`·`feature-flag`
- 마케팅: `campaign`·`asset`·`segment`·`channel`·`message`·`competitor`·`retro`
- CS: `faq`·`playbook`·`escalation`·`sop`·`known-issue`·`macro`·`sla`
- 공통: `persona`·`role`·`checklist`·`risk`·`metric`·`requirement`·`use-case`·`principle`·`standard` …

> type은 위키가 자라며 **자유롭게 늘어난다.** **맞는 type이 없으면** 위 스펙트럼에서 비슷한 걸 참고해 새로 만들면 된다 — `lint`도 "같은 종류 N개 반복"을 보면 새 type을 거들어 제안한다. (위 "또 나오겠는가?" 기준만 지키면 1회성 노이즈는 자연히 걸러진다.)
> **`concept` vs `idea` = 실제로 적용·시행됐는가?** O → `concept`(원본이 SSOT — 코드·시행 정책·집행 캠페인). X → `idea`(아직 제안·기획). 실행되면 `concept` 격상.
> **`issue` vs `incident` vs `idea`**: issue=안 터진 문제(잠재 결함·드리프트), incident=터진 사고 회고, idea=미적용 제안. issue가 사고로 이어지면 incident 승격.

## 3. 도메인 용어 사전 + 혼동 쌍

원본의 핵심 용어를 직접 확인해 채운다(코드 enum·i18n이든, 용어집·브랜드 가이드·정책 문서·CS 매크로든). {{언어 정책: 예 — 도메인 용어 영어 우선·번역 보조, 첫 등장 "term (번역)" 병기 후 영어}}.

| 용어 (우선) | 번역/별칭 | 의미 (코드 식별자 직결) |
|---|---|---|
| {{term}} | {{alias}} | {{의미}} (`{{code_enum}}`) |

> **혼동 쌍 — 단계가 다른 개념이라 인과로 묶지 마라**: {{쌍 A ↔ 쌍 B — 왜 다른 단계인지}}. enum은 코드에서 직접 확인, 불확실하면 TODO·추론 금지.

## 4. (선택) 플랫폼/UX 특이성 — 본질적으로 다른 모드(모바일 vs PC, 무료 vs 유료 등)가 있으면 규약. 없으면 삭제.

특정 type의 작성 규약(예: 서사형 type은 다이어그램 필수)도 여기.

## 5. (선택) 모범 예시 페이지 — 위키가 자라면 type별 본보기를 가리켜 신규 작성 학습용으로.

| type | 본보기 |
|---|---|
| {{type}} | {{[[페이지명]]}} |
```

# wiki-init — 신규 위키 부트스트랩 (1회)

`git clone`으로 받은 엔진 골격을 **이 프로젝트 전용 위키**로 만든다. 엔진은 빈 골격일 뿐 — 이 절차가 도메인·type·용어를 채워 위키를 굴러가게 한다. 공통 원칙은 `AGENTS.md` §0, 중립 규약은 `SCHEMA-CORE.md`.

> 트리거: clone 직후 1회. "wiki-init", "/wiki-init", "위키 초기화해줘".
> 전제: 이 폴더(`.claude/`·`commands/`가 보이는 곳)에서 에이전트를 열어야 한다. **재실행 가능** — 프로젝트가 자라면 다시 돌려 schema를 단단하게.

## 0. 부트스트랩 상태 감지

- `SCHEMA.md`가 **이미 있으면** → 부트스트랩 끝난 위키다. 신규 초기화 대신 **schema 정원손질 모드**로: 사용자에게 "이미 초기화됨 — 도메인/type/용어를 갱신할까요?" 물어보고, 아래 3~4단계만 (git 분리·재작성 건너뜀).
- `SCHEMA.template.md`만 있고 `SCHEMA.md`가 없으면 → 신규. 1단계부터.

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

1. **도메인 제안** — 원본 구조를 보고 최상위 분류를 제안. 예: Vue/React + API 서버가 보이면 `front-end`/`back-end`/`service`(cross-domain 허브). 라이브러리·데이터 파이프라인·인프라 등 다른 모양이면 그에 맞게(`sdk`/`pipelines`/`ops` 등). **한 번에 하나씩 묻고 추천 답을 단다.**
2. **page type 제안** — `SCHEMA.template.md` §2의 권장 기본 세트에서 출발해, 이 프로젝트에 안 맞는 건 빼고 필요한 건 더한다. flow류(cross-stack 서사) type을 채택하면 그 사실을 기록(→ 5단계에서 작성 가이드 안내).
3. **도메인 용어 사전** — 코드의 enum·i18n 키·상수에서 핵심 용어를 추출해 제안("코드에서 `xxx_status` enum을 봤는데 이렇게 정리할까요?"). 헷갈리는 쌍(단계가 다른 개념)이 있으면 혼동 쌍으로 명시.
4. **(선택) 플랫폼/UX 특이성** — 모바일 vs PC, 티어 등 본질적으로 다른 모드가 있으면 §4에 규약, 없으면 그 절 삭제.

> grill처럼 **3~5턴 안에**, 매 턴 추천과 함께. 사용자가 "알아서 해"라고 하면 합리적 기본값으로 채우되 확정 전에 요약해 보여준다.

## 4. SCHEMA.md 작성 + 골격 완성

확정된 답으로:

1. **`SCHEMA.template.md` → `SCHEMA.md`** — `{{...}}` 자리를 채우고 안 쓰는 절·type 삭제. (`SCHEMA.template.md` 원본은 남겨둔다 — 엔진 소유, sync가 갱신.)
2. **`wiki-setting.yaml` prefix 최종 맞춤** — 2b에서 임시로 둔 경로 prefix 이름(fe/be/…)을 3단계에서 확정한 도메인과 **일치**시킨다. `SCHEMA.md` 도메인 ↔ `wiki-setting.yaml` prefix ↔ 본문 `<prefix>` 가 셋 다 같은 이름이어야 한다.
3. **`AGENTS.md` 헤더** — 첫 줄 제목/소개의 "이 위키는…"을 프로젝트명으로 자연스럽게(선택). 본문 §0 원칙은 건드리지 마라.
4. **빈 골격 생성** — `index.md`(빈 카탈로그), `log.md`(빈 로그), `pages/<도메인>/` 디렉토리(도메인마다).
5. **첫 commit** — `git add -A && git commit -m "wiki-init: <프로젝트> 위키 초기화 (engine <ENGINE-VERSION>)"`. (`wiki-setting.yaml`은 gitignored라 안 들어간다 — 정상.)

## 5. 다음 단계 안내

사용자에게:
- "초기화 완료 — 이제 `ingest`로 원본을 넣으면 됩니다." 첫 ingest 대상을 제안(가장 핵심적인 코드/문서).
- flow류 type을 채택했으면: "유저 흐름 페이지는 `type-kit/writing-guides/flow.md`를 따릅니다."
- 엔진 업데이트는 나중에 `wiki-sync`.

## 손대지 않는 것

- 엔진 파일(`AGENTS.md` §0·`SCHEMA-CORE.md`·`commands/`·`type-kit/`·stub)의 **내용**은 고치지 마라 — sync가 덮는다. wiki-init은 `SCHEMA.md`·`wiki-setting.yaml`·`index.md`·`log.md`·`pages/`만 만든다.

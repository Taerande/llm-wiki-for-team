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

## 2. 원본 경로 — wiki-setting.yaml 채우기

사용자에게 묻는다: **"이 위키가 거울로 삼을 원본(SSOT)은 어디 있나요? 코드·문서 경로를 알려주세요."**

- 답을 받아 `wiki-setting.example.yaml`을 복사해 `wiki-setting.yaml` 생성(gitignored).
- `me`(핸들)·`mode`(기본 solo) 확인. 원본 경로를 도메인 prefix로 매핑.
- 경로가 실재하는지 확인(읽기 전용). 없는 건 비워둔다.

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
2. **`AGENTS.md` 헤더** — 첫 줄 제목/소개의 "이 위키는…"을 프로젝트명으로 자연스럽게(선택). 본문 §0 원칙은 건드리지 마라.
3. **빈 골격 생성** — `index.md`(빈 카탈로그), `log.md`(빈 로그), `pages/<도메인>/` 디렉토리(도메인마다).
4. **첫 commit** — `git add -A && git commit -m "wiki-init: <프로젝트> 위키 초기화 (engine <ENGINE-VERSION>)"`.

## 5. 다음 단계 안내

사용자에게:
- "초기화 완료 — 이제 `ingest`로 원본을 넣으면 됩니다." 첫 ingest 대상을 제안(가장 핵심적인 코드/문서).
- flow류 type을 채택했으면: "유저 흐름 페이지는 `type-kit/writing-guides/flow.md`를 따릅니다."
- 엔진 업데이트는 나중에 `wiki-sync`.

## 손대지 않는 것

- 엔진 파일(`AGENTS.md` §0·`SCHEMA-CORE.md`·`commands/`·`type-kit/`·stub)의 **내용**은 고치지 마라 — sync가 덮는다. wiki-init은 `SCHEMA.md`·`wiki-setting.yaml`·`index.md`·`log.md`·`pages/`만 만든다.

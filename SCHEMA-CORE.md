# 위키 규약 — CORE (도구·도메인 중립)

`AGENTS.md` §0 원칙에서 **못 끌어내는 것 중, 어느 프로젝트에나 공통인 것**만 모았다 — YAML 안전·파일명·링크·디렉토리·본문 규약. razor가 "아니오"로 보내는 곳의 절반.

> **이 파일은 엔진 소유다.** `wiki-sync`가 업스트림에서 갱신한다 — 직접 고치지 마라(고치면 sync가 덮는다). 이 프로젝트만의 도메인·type·용어는 `SCHEMA.md`에 있다.
> **언제 읽나**: 페이지를 쓰거나·분류하거나·이름 짓거나·frontmatter를 채우기 전.

---

## 1. frontmatter & YAML 안전

```yaml
---
type: <SCHEMA.md가 정의한 type>
domain: <SCHEMA.md가 정의한 도메인>   # 풀네임. 약어 금지
status: stable             # stable / draft / deprecated
created: 2026-01-01
last_updated: 2026-01-01
tags:                      # 블록 리스트 강제. 인라인 [a,b] 금지. kebab-case, 공백 금지
  - <tag>
sources:                   # 블록 리스트 + 큰따옴표
  - "<prefix>/path/to/source"
related:
  - "[[다른-페이지]]"
---
```

**반드시 큰따옴표가 필요한 값** (Obsidian 파싱): `<`로 시작(`<fe>`), `[`로 시작(`[[링크]]`), 그리고 `: # & * ! | > ' " % @ \`` 를 시작/포함. `type`/`domain`/`status`/날짜는 따옴표 불필요.

**type별 선택 필드**(본문에 못 녹일 때만): 어떤 type이 어떤 필드를 갖는지는 `SCHEMA.md`가 정의한다. 역방향 링크 목록(`uses_components` 등)은 적지 마라 — `related`로 충분.

> **출처 메타 태그 금지.** `inferred-from-X`/`verified-from-Y` 류 적지 마라 — **도메인이 곧 출처다**(BE 페이지는 정의상 BE 기반). stub은 `status: draft` + 본문 첫 줄 `> ⚠️ ...`로 표시. 사람이 답할 항목을 추적하는 태그(예: `*-todo`)만 유지.

## 2. SSOT — 원본이 진실, 위키는 거울

위키는 SSOT가 **아니다.** 원본(코드·문서·발화)이 SSOT, 위키는 거울. 모순 시 SSOT 기준으로 위키를 갱신.

도메인별 SSOT 매핑은 `SCHEMA.md`가 정의한다(보통 "코드 도메인 → 해당 코드", "정책/기획 도메인 → 문서+발화"). Cross-domain 사실은 결정 위치에 본문, 다른 도메인 페이지는 `[[링크]]` + "일치" 한 줄.

## 3. 파일명·링크·이미지·길이·시각화

- **파일명**: kebab-case 또는 해당 언어(`로그인-화면.md`). type prefix는 `SCHEMA.md` 목록을 따른다.
- **링크**: `[[페이지명]]` (파일명 기준, 폴더 경로 안 씀). alias는 `[[페이지명|표시명]]`.
- **이미지**: `_attachments/`에 두고 `![[image.png]]`. 파일명은 페이지 파일명과 1:1(`screen-로그인.png`), 변형은 접미사(`-mobile`). 맥락 없는 짧은 이름(`home.png`) 금지.
- **본문 길이**: 한 페이지 300줄 이내. 원본 통째 복사 금지 — 핵심 라인 + 경로(`<prefix>/...`).
- **시각화**: 마크다운 표로 안 보이면 Obsidian 테마 변수(`var(--text-muted)` 등)를 쓴 raw HTML 허용. 단 같은 내용의 마크다운 미러를 `<details>`로 동반(grep·diff용).

## 4. 원본 & 로컬 설정 (`wiki-setting.yaml`)

원본(코드·회의록·기획·디자인)은 **git 외부**, 위키만 git. 위키 안에 raw 폴더·루트 raw 파일 두지 마라. 원본은 읽기만, 절대 수정 금지.

각자 위키 루트의 `wiki-setting.yaml`(gitignored, 템플릿 `wiki-setting.example.yaml`)에 머신 설정:

```yaml
me: <내 핸들>       # inbox 폴더명 / distill provenance의 contributor
mode: solo          # solo = 정식 위키 직행 / collab = inbox→distill
# 원본 경로 prefix → 실제 경로 (prefix 목록은 SCHEMA.md 도메인을 따른다)
# 예) fe: ../my-frontend   be: ../my-api   service: ../docs
```

본문에선 경로 대신 짧은 prefix(`<fe>`·`<be>`·`<service>` 등)를 쓴다. **구체 prefix 목록은 `SCHEMA.md`의 도메인 정의를 따른다** — 실제 경로는 `wiki-setting.yaml`에만.

`mode`가 협업 분기를 결정(AGENTS §3): `solo`면 ingest/query가 정식 위키 직행, `collab`이면 `inbox/<me>/`에만 쓴다(폴더 없으면 자동 생성).

## 5. 디렉토리 구조

```
사용자 머신/
├── <원본들>/                       ← 외부, git 밖, 경로는 사용자마다 (wiki-setting.yaml)
└── wiki/                           ← git repo + Obsidian vault
    ├── AGENTS.md (척추) · SCHEMA-CORE.md (엔진) · SCHEMA.md (프로젝트)
    ├── CLAUDE.md · .cursor/ · .claude/  (도구 stub)
    ├── commands/                   연산 단일 출처
    ├── wiki-setting.yaml           로컬 설정 (gitignored)
    ├── index.md / log.md
    ├── pages/<도메인>/             도메인은 SCHEMA.md가 정의
    ├── inbox/<user>/               collab capture (create-only)
    └── _attachments/               이미지
```

도메인 안쪽 하위 폴더는 미리 만들지 마라 — lint가 응집도(cross-link 군집·공통 태그/sources) 보고 자동 폴더화.

## 6. 본문 작성 규약 — 검증

**강제 template은 없다** (§0 "사람이 읽는다"에서 파생). 원본 성격에 맞춰 짠다 — 짧은 문단 + 표 + 핵심 코드 인용. 빈 양식이 아니라 **잘 쓰인 기존 페이지(모범 예시)를 보고 학습**한다(예시 목록은 `SCHEMA.md` §5).

> **프로세스·서사형 페이지** (여러 단계를 거치는 흐름을 설명하는 페이지): 비개발자도 읽을 수 있게 쓴다 — ① 다이어그램(mermaid 등)을 글 설명 **위에** 두어 단계·분기를 한눈에 ② 노드/문장은 유저 행동·상태 용어로 ("user가 X페이지 진입" ❌ / "사용자가 X를 만든다" ⭕) ③ 구현 디테일(컴포넌트명·HTTP·라이브러리·토큰)은 본문에서 빼고 끝의 "관련 기술" 링크로. (프로젝트가 이런 type을 따로 정의했다면 그 작성 규약은 `SCHEMA.md` §4에.)

> **색인 페이지**: 한 주제가 너무 커서 sub-concept N장으로 분산할 때, 그 N장으로 가는 입구 + 큰 그림(스택/구조/분담 표·다이어그램)만 담는 상위 페이지. 사실을 다 박지 않고 **표·색인·링크로 분배만** 한다.

> **sources 검증** (§0 "거울이지 원본 아니다"의 구체화): `sources`에 적은 파일은 실제로 읽었어야 하고, 본문의 모든 구체 단정(단계 수·enum 값·동작 순서·UI 텍스트)이 그 안에 있어야 한다. dead code(import만, 미렌더링)에 주의. 의심스러우면 ⚠️ "검증 미완료" + `status: draft`.
> 흔한 실패 패턴(학습): ① 비슷한 다른 페이지의 패턴을 추측 복사(실제 단계 수와 불일치) ② import만 있고 실행 안 되는 dead code를 동작한다고 단정 ③ 코드가 실제로 가는 목적지와 다른 곳으로 간다고 서술. 전부 sources를 *실제로 열어 확인*하면 막힌다.

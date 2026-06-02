# llm-wiki — LLM이 유지하는 위키 엔진

이 repo는 **위키 엔진의 source-of-truth**다. 새 프로젝트에 `git clone`해서 위키를 부트스트랩하고, 나중에 `wiki-sync`로 엔진 갱신을 받아간다.

> 이 README는 엔진을 설명한다. 새 프로젝트에 clone한 뒤엔 그 프로젝트의 README/`index.md`가 진입점이 된다.

---

## 1. 이게 뭔가 — LLM Wiki 패턴

대부분의 LLM + 문서 사용은 **RAG**: 파일을 올려두고 질문마다 chunk를 찾아 답을 새로 짜맞춘다 — 누적이 없다.

이 위키는 다르다. **LLM이 점진적으로 위키를 만들고 유지한다.** 새 자료를 넣으면 검색용 인덱스가 아니라 **읽고 분해해서 기존 위키에 흡수**시킨다. 관련 페이지를 갱신하고, 모순을 표시하고, 종합을 강화한다. 지식이 한 번 컴파일되고 *계속 최신 상태로 유지된다*. 사람은 자료·질문·방향만 던지고, LLM이 요약·교차참조·정리·관리를 한다.

> 패턴 원본: Andrej Karpathy — https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## 2. 2층 구조 — 엔진 vs 프로젝트

| 레이어 | 파일 | 소유 | 갱신 |
|---|---|---|---|
| **엔진** (모든 위키 공통) | `AGENTS.md`(척추) · `.engine/SCHEMA-CORE.md` · `.engine/commands/` · 도구 stub | 이 repo | `wiki-sync`가 업스트림에서 |
| **프로젝트** (위키마다 고유) | `SCHEMA.md` · `pages/` · `index.md` · `log.md` · `wiki-setting.yaml` | 각 위키 | `wiki-init` 작성, sync가 절대 안 덮음 |

이 분리가 핵심 — 엔진 개선은 모든 위키에 전파되고, 프로젝트 고유 내용은 보호된다.

## 3. 새 프로젝트에 깔기

```bash
# ① 받기 (루트가 곧 위키 모양 → 한 방에 정렬)
git clone <이 repo> wiki

# ② 이 wiki/ 폴더에서 에이전트(Claude Code / Cursor / …)를 열고:
#    /wiki-init   (또는 ".engine/commands/wiki-init.md 따라줘")
#    → git 히스토리 분리 · 원본 경로 질문 · 코드 읽고 도메인/type/용어 제안→확정 · SCHEMA.md 작성

# ③ 이후
#    /ingest <대상>   원본을 위키로 흡수
#    /query <질문>    위키 종합 답변 + file-back
#    /lint            자동 점검·재조정

# ④ 엔진 갱신
#    /wiki-sync       CORE·연산만 덮고 SCHEMA·pages 보존
```

> `/wiki-init`은 clone한 `wiki/` 폴더에서 에이전트를 열어야 보인다(도구는 현재 폴더의 `.claude/`·`.cursor/`를 읽으므로).

## 4. 연산 (도구 중립 단일 출처 = `.engine/commands/`)

| 작업 | 절차 | 한 줄 |
|---|---|---|
| `wiki-init` | `.engine/commands/wiki-init.md` | 신규 부트스트랩 (1회) |
| `ingest` | `.engine/commands/ingest.md` | 원본 → 위키 흡수 |
| `query` | `.engine/commands/query.md` | 위키 기반 답변 + file-back |
| `lint` | `.engine/commands/lint.md` | 자동 점검·재조정 (ingest의 반대추) |
| `distill` | `.engine/commands/distill.md` | inbox → 정식 위키 (collab 전용) |
| `wiki-sync` | `.engine/commands/wiki-sync.md` | 엔진 업스트림 갱신 |

도구별 호출은 얇은 stub이 `.engine/commands/`를 가리킨다 — Claude Code `.claude/skills`(자동 트리거)+`.claude/commands`, Cursor `.cursor/commands`, 그 외 도구의 해당 메커니즘. 사람이 *".engine/commands/<op>.md 따라줘"* 라고만 해도 동작.

## 5. 규칙은 어디에

- `AGENTS.md` — **척추**. §0 단 하나의 원칙(정원사)에서 거의 모든 규칙이 파생. 모든 도구·연산의 단일 진실.
- `.engine/SCHEMA-CORE.md` — 도구 중립 규약(YAML·파일명·디렉토리·검증). 엔진 소유.
- `SCHEMA.md` — 이 프로젝트의 도메인·type·용어. `wiki-init`이 작성.

거슬리면 `git revert`. 안전망은 git 자체.

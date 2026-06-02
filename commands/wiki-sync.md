# wiki-sync — 엔진 업스트림 갱신

엔진(원칙·연산·중립 규약·작성 보조)의 최신 버전을 이 위키에 반영한다. **엔진 소유 파일만 덮고, 프로젝트 소유(`SCHEMA.md`·`pages/`·`index.md`·`log.md`·`wiki-setting.yaml`)는 절대 안 건드린다.** git pull이 아니라 *선택 복사*다 — 그래서 네 작업물이 안 날아간다.

> 트리거: "엔진 업데이트해줘", "wiki-sync", "/wiki-sync".

## 1. 엔진 출처 확인

- `.engine-source` 파일이 있으면 거기서 엔진 git URL/경로를 읽는다.
- 없으면 사용자에게 묻고(`예: https://github.com/<org>/llm-wiki`) `.engine-source`에 저장(commit).

## 2. 최신 엔진을 임시로 가져오기

```bash
# 임시 폴더에 얕은 clone (위키 폴더 밖)
git clone --depth 1 <engine-source> <temp>/llm-wiki-upstream
```
- 현재 `ENGINE-VERSION`과 업스트림 `ENGINE-VERSION`을 비교. 같으면 "이미 최신" 보고 후 종료.

## 3. 엔진 소유 파일만 덮어쓰기 (manifest 기반)

업스트림의 **`.engine-manifest`** 가 덮어도 되는 경로 목록이다. 그 목록의 파일/폴더만 임시 clone에서 현재 위키로 복사한다:

- 복사 대상(예): `AGENTS.md` · `SCHEMA-CORE.md` · `SCHEMA.template.md` · `commands/` · `type-kit/` · `.claude/` · `.cursor/` · `CLAUDE.md` · `ENGINE-VERSION` · `.engine-manifest`.
- **절대 안 건드림**: `SCHEMA.md` · `pages/` · `index.md` · `log.md` · `wiki-setting.yaml` · `_attachments/` · `inbox/` · `README.md` · `.gitignore`.
- manifest에 없지만 업스트림에서 바뀐 엔진-인접 파일(README·.gitignore 등)은 **자동 복사하지 말고** "업스트림에서 변경됨 — 수동 검토" 로 보고만.

> 안전 점검: 복사 전에 `git status`가 깨끗한지 확인(미커밋 변경 있으면 사용자에게 먼저 commit/stash 안내). 복사 후 변경 파일을 `git diff`로 요약.

## 4. 호환성 점검

- `SCHEMA-CORE.md`/`commands/`의 구조가 바뀌어 `SCHEMA.md`가 참조하는 절 번호·용어가 어긋나면 보고(자동 수정 X — 프로젝트 소유). 예: CORE 절 재배치로 `SCHEMA.md`의 "CORE §X" 참조가 깨짐.
- 새 type/연산이 추가됐으면 사용자에게 "이번 엔진에 X가 추가됨 — 채택할까요?" 안내.

## 5. commit + 보고

```
git add -A && git commit -m "wiki-sync: engine <old>→<new>"
```
보고: 갱신된 파일 수, ENGINE-VERSION 변화, 수동 검토 항목, 호환성 경고. 거슬리면 `git revert`.

## 손대지 않는 것

프로젝트 소유 일체. sync는 엔진 로직만 최신화하는 단방향 연산 — 이 위키에서 발견한 개선을 엔진으로 되돌리지 않는다(엔진 repo에서 직접).

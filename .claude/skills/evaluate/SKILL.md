---
name: evaluate
description: 이 위키가 llm-wiki 패턴의 목적을 얼마나 달성했는지 EVAL-GUIDE 기준(다섯 질문 + 질의 배터리 hit율 + 원본 대조 drift율)으로 자가 채점하고 점수를 매긴다. 비교가 아니라 자기 위키 절대 평가 — 원본을 직접 열어 검증하고, 결과를 self-contained HTML 리포트(eval/<날짜>-eval.html)와 log 한 줄(추세)로 남긴다. "위키 평가해줘 / 점수 내줘 / 얼마나 잘 됐어 / evaluate" 같이 말할 때 트리거.
---

# evaluate (stub)

이 스킬의 절차는 도구 중립 단일 출처에 있다. **`.engine/commands/evaluate.md`를 읽고 그대로 따른다.** (채점 기준은 `.engine/EVAL-GUIDE.md`.)
(규칙·절차를 여기 복제하지 마라 — AGENTS.md §2.)

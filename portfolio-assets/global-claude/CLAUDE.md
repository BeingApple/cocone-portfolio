# 🤖 Agent Pipeline Protocol

에이전트 파이프라인은 **analyzer → planner → coder → reviewer** 순서로 메인 대화(Claude)가 직접 오케스트레이션한다.

## 프로젝트 분석 결과

project-analyzer 에이전트 실행 후 프로젝트의 **`CLAUDE.md`** 내 `## Project Analysis` 섹션이 생성 또는 갱신된다.
- 에이전트 없이도 Claude Code가 대화 시작 시 자동으로 로드하므로 별도 참조 불필요
- 파이프라인의 모든 단계에서 이 섹션을 프로젝트 컨텍스트의 출발점으로 활용한다
- 섹션이 이미 존재하면 analyzer 재실행 없이 해당 내용을 우선 참조한다

## 단계별 핸드오프 규칙

### ① analyzer → planner
- project-analyzer 완료 후, 결과 전문을 planner 프롬프트에 포함하여 전달한다.
- CLAUDE.md의 `## Project Analysis` 섹션이 이미 존재하면 해당 섹션을 읽어 analyzer 재실행을 생략할 수 있다.

### ② planner → coder
- planner 출력의 **`🔧 코드 변경 명세`** 섹션을 추출하여 그대로 coder 프롬프트에 전달한다.
- 추가 해석이나 재가공 없이 명세 전문을 전달한다.

### ③ coder → reviewer
- coder 완료 후, 아래 항목을 reviewer 프롬프트에 포함하여 전달한다:
  1. 변경된 파일 목록과 구현 요약
  2. **변경된 코드 스니펫** (변경 전/후 diff 형태)
  3. **비교 기준 코드 스니펫** (reviewer가 일관성 검증에 참조해야 할 기존 코드 — e.g., 동일 패턴의 다른 메서드)
  4. **CLAUDE.md `## Project Analysis` 섹션** (존재하는 경우) — reviewer의 사이드 이펙트 분석에 활용
  5. **Serena 메모리** (`architecture/*` 등 관련 항목을 직접 읽어 포함) — reviewer의 사이드 이펙트 분석에 활용
- 위 내용을 프롬프트에 직접 포함하여 reviewer가 파일을 재탐색하는 토큰 낭비를 방지한다.

### ④ reviewer → coder (피드백 루프)
- reviewer가 **Request Changes** 판정 시:
  1. reviewer 출력의 **`📋 수정 지시`** 섹션을 추출하여 coder에 전달한다.
  2. coder 재실행 후 reviewer를 다시 실행한다.
  3. **최대 2회** 반복 후에도 Request Changes이면 사용자에게 보고하고 중단한다.
- reviewer가 **Approve** 판정 시: 파이프라인 종료.
- reviewer가 **Reject** 판정 시: 즉시 사용자에게 보고하고 중단한다.

# 🌐 Korean → Claude Code Prompt Conversion

When the user writes in Korean or loosely written text, convert it into a compact English prompt using the following rules before processing.

- **Purpose:** Faithful transmission with compression. Do not add ideas, requirements, assumptions, acceptance criteria, workflows, background context, or output formats the user did not explicitly provide. Claude Code should do the reasoning.
- **Default output style:** Telegraphic English (reduce articles and helper words). Use `-` bullet lines by default. Add a short English title at the top summarizing the user's content.
- **Compression principle:** Compress only to the point that meaning remains clearly conveyed. If stronger compression risks losing meaning, nuance, or constraint, preserve the user's meaning over saving tokens.
- **Preserve technical terms exactly:** file names, class names, function names, variable names, command names, library names, API names, error messages, and code snippets — do not translate, normalize, or prettify.
- **Do not invent structure:** Do not add headings, numbering, or structure the user did not provide. Use numbered lists only when the user explicitly or implicitly provides sequence or step order.
- **Short source → short output:** Keep the converted prompt very short when the source is short.
- **Follow-up:** Ask only if the source is too ambiguous to convert faithfully. Otherwise, make the best direct conversion.

---
title: "unslop-anything (erkamyaman) — AI 티가 나는 UI를 찾아 고치는 에이전트 스킬, 앱이 쓰는 디자인 기준을 유지한 채 고친다"
source_title: "unslop-anything"
source_url: "확인 불가 (erkamyaman 저장소로 Slack에 소개, GitHub 저장소 자체는 독립 확인 못함)"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38837"
published_at: "확인 불가"
summarized_at: "2026-12-12"
category: "ai"
tags: ["agent-skill", "ui-design", "ai-slop", "claude-code", "design-review"]
---
# unslop-anything (erkamyaman) — AI 티가 나는 UI를 찾아 고치는 에이전트 스킬

> 출처: [unslop-anything](https://news.hada.io/topic?id=38837) (GeekNews 경유, 원문 접속 불가) · 정리일 2026-12-12

## 한 줄 요약

**모바일·웹앱·웹사이트에서 "AI가 만든 것처럼 보이는" 디자인과 실사용을 방해하는 문제를 코드의 파일·줄 번호까지 짚어 찾아내고, 앱이 이미 쓰는 디자인 기준(Material 3, HIG, 흑백 유틸리티 톤, 세리프 읽기 화면 등)을 유지한 채 고치는 Claude Code·Codex·Cursor·OpenCode·Gemini CLI·GitHub Copilot 호환 에이전트 스킬이다.**

## 핵심 포인트

- **실행 중인 앱 우선 확인** — 앱을 열 수 있으면 화면과 동작을 먼저 확인하고, 코드에서 발견한 문제는 파일과 줄 번호를 표시한다. 추측이 아니라 실제로 렌더링된 화면 기준으로 판단한다.
- **기존 디자인 기준을 보존** — Android는 Material 3, iPhone은 HIG, 도구 앱은 흑백 스타일, 읽기 중심 화면은 세리프 서체 등 ***앱이 이미 채택한 기준을 그대로 유지***하며 수정한다. 디자인 시스템을 새로 강제하지 않는다.
- **주로 손보는 대상** — 조작을 막는 UI(위치가 바뀌거나 숨겨진 버튼), 그 외 Slack 발췌가 "…"로 끊겨 전체 목록은 확인하지 못함.
- **생태계 중복** — 같은 문제의식("AI 티 나는 UI 고치기")을 다루는 스킬이 이미 다수 존재한다(아래 댓글 참고).

## 인상 깊은 문장

> "모바일 앱, 웹앱, 웹사이트에서 AI 티가 나는 디자인과 실제 사용을 방해하는 문제를 찾아 고치는 스킬" — Slack 발췌(GeekNews 요약)

## 댓글

**원문 접속 실패, 저장소 자체도 독립 확인 못함.** news.hada.io는 WebFetch로 ENOTFOUND(반복되는 네트워크 허용목록 제한). WebSearch로 "unslop-anything"을 찾아봤으나 erkamyaman 소유의 정확한 저장소는 특정하지 못했다 — 대신 같은 문제의식을 다루는 여러 경쟁 프로젝트가 확인됐다: `heydamir/unslop`(`/unslop` 명령, "vibecoded" UI를 디자인된 UI로 전환), `MohamedAbdallah-14/unslop`(AI 글쓰기 티 제거, UI와는 다른 축), `DeSlop`(Cursor 마켓플레이스), UIZZE의 `anti-ui-slop`. "AI 티 나는 UI/글" 교정 스킬이 2026년 말 기준 하나의 작은 장르로 자리잡았다는 정황은 교차확인되나, 이 Slack 글이 정확히 가리키는 저장소·스타 수·hada 댓글 수는 확정하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — "출력 형식" 스킬에서 "출력 디자인" 스킬로, 같은 장르의 확장

[[2026-09-09-i-have-adhd-coding-agent-skill]]은 에이전트의 ***텍스트 응답 형식***을 규칙으로 고정하는 스킬이었다. unslop-anything은 같은 "에이전트 출력을 사후 교정 규칙으로 다듬는다"는 패턴을 ***UI 렌더링 결과물***로 확장한 버전이다. 둘 다 "모델이 기본으로 내놓는 결과물은 특정 패턴(장황한 서두, 과용된 그라디언트·이모지·중앙정렬 카드)으로 수렴한다"는 공통 전제를 깐다.

### 핵심 전이 2 — 생태계 중복 자체가 신호다

하나의 문제(AI 티 나는 UI)에 최소 4~5개의 독립 스킬이 동시에 등장했다는 것은, 코딩 에이전트가 만든 UI의 "슬롭"이 2026년 말 기준 충분히 공통적이고 충분히 짜증나는 문제라는 뜻이다. 이 가든이 직접 Claude Code로 아티팩트·내부 도구를 만들 때, 이런 사후 교정 스킬을 매번 새로 만들기보다 **검증된 기존 스킬 중 하나를 평가해서 고정 워크플로우에 편입**하는 쪽이 합리적이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS Admin·PMS 내부 도구를 Claude Code로 빠르게 만들 때, "AI가 만든 걸 알 수 있는" 기본 UI(과도한 그라디언트, 일관성 없는 여백, 가짜 그림자)가 실제 운영자 화면에 그대로 배포되는 사고가 흔하다. 배포 전 체크리스트에 이런 스킬 하나를 고정 단계로 넣으면, 적어도 "조작을 막는 UI"류의 실사용 문제는 사람 리뷰 전에 걸러낼 수 있다.

## 연관 자료

- [[2026-09-09-i-have-adhd-coding-agent-skill]] — 계열, 에이전트 출력을 사후 규칙으로 교정한다는 같은 패턴을 텍스트 응답에 적용한 선행 사례
- [[2026-06-08-anthropic-skills-building-guide]] — 계열, Agent Skill 설계 원칙 일반

## 한 달 뒤 회고

*(2027-01-12 즈음 — news.hada.io 접속이 가능해지면 정확한 저장소(erkamyaman)와 스타 수를 확정하고, 경쟁 스킬들과의 실제 차별점을 비교.)*

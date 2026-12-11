---
title: "CLI-Anything (HKUDS, GitHub) — AI 에이전트가 기존 앱을 조작할 수 있게 CLI를 만들어주는 도구, 7단계 파이프라인으로 소스코드를 통째로 Agent-Native로 바꾼다"
source_title: "HKUDS/CLI-Anything: Making ALL Software Agent-Native"
source_url: "https://github.com/HKUDS/cli-anything"
source_name: "GitHub"
referrer_url: "https://news.hada.io/topic?id=38774"
published_at: "확인 불가"
summarized_at: "2026-12-11"
category: "ai"
tags: ["agent-skill", "cli", "claude-code", "mcp-alternative", "skill-md", "agent-tooling"]
---
# CLI-Anything (HKUDS, GitHub) — AI 에이전트가 기존 앱을 조작할 수 있게 CLI를 만들어주는 도구

> 출처: [HKUDS/CLI-Anything](https://github.com/HKUDS/cli-anything) (GitHub, GeekNews 경유) · 정리일 2026-12-11

## 한 줄 요약

**CLI-Anything은 소스코드나 API 문서를 주면 코딩 에이전트가 7단계 파이프라인(분석→설계→구현→테스트→문서화→패키징)을 거쳐 실제 백엔드를 호출하는 CLI와, 다른 에이전트가 그 CLI를 쓰는 법을 읽는 `SKILL.md`를 함께 생성해주는 "Agent-Native화" 도구다.**

## 핵심 포인트

- **입력은 소스코드 경로 또는 저장소 URL** — `/cli-anything` 명령에 소프트웨어의 소스코드나 GitHub URL을 넘기면, 소스가 없을 때는 오픈소스 대안을, API 문서·SDK 자료가 있으면 여러 엔드포인트를 묶은 CLI를 만든다.
- **대체 구현이 아니라 실제 백엔드 호출** — 생성된 CLI는 LibreOffice headless, Blender, sox 같은 ***실제 소프트웨어를 그대로 호출***한다고 명시한다 — 흉내만 내는 래퍼가 아니라 원본 기능을 그대로 쓴다는 점이 신뢰성의 핵심.
- **SKILL.md를 Phase 6.5에서 자동 생성** — `skill_generator.py`가 Click 데코레이터·setup.py·README에서 메타데이터를 추출해 에이전트 탐색용 YAML 프런트매터, 명령 그룹, 사용 예시, JSON 출력·오류 처리 지침을 담은 `SKILL.md`를 만든다. 저장소 기준 정식 경로는 `skills/cli-anything-<software>/SKILL.md`.
- **CLI-Hub — 생성물의 재유통 계층** — 한 번 만든 CLI를 커뮤니티가 `cli-hub install <name>`으로 검색·설치할 수 있게 하는 메타 허브도 함께 운영한다. Claude Code, Cursor, Codex, OpenCode, GitHub Copilot CLI 등 SKILL 호환 에이전트 다수를 지원 대상으로 명시한다.
- **규모** — WebFetch로 직접 확인한 바로는 72.7k stars, 6.7k forks — GeekNews에 오를 만큼 커뮤니티 반응이 큰 프로젝트다.

## 인상 깊은 문장

> "Making ALL Software Agent-Native" — HKUDS/CLI-Anything README 소개 문구 (WebFetch로 직접 확인)

## 댓글

**원문(GeekNews 토픽)은 WebFetch ENOTFOUND로 접속 불가**했으나, GitHub 저장소 자체는 WebFetch로 직접 열람해 star 수·파이프라인·SKILL.md 생성 방식을 1차 확인했다(README 전체 11만 자 중 10만 자까지 읽음, 나머지는 미열람). hada 댓글 수·반응은 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — mirroir-mcp와 "탐색을 컴파일한다"는 같은 패턴, 대상이 다르다

[[2026-12-10-mirroir-mcp-iphone-control-agent]]는 API가 없는 아이폰 화면을 OCR+비전으로 탐색해 `SKILL.md`로 컴파일했다. CLI-Anything은 **소스코드나 API 문서가 있는 앱**을 대상으로 같은 "탐색→SKILL.md 컴파일" 패턴을 반복한다. 둘을 나란히 놓으면 이 패턴이 "API 유무와 무관하게" 성립하는 더 일반적인 설계 원칙임이 드러난다 — API가 있으면 CLI-Anything처럼 문서를 분석해 래핑하고, 없으면 mirroir-mcp처럼 화면을 직접 탐색한다.

### 핵심 전이 2 — 사용자(Claude Code 사용자) 활용 관점: 반복 작업이 있는 서드파티 도구에 직접 적용 가능

이 사용자는 이미 Claude Code로 이 가든 자체를 운영한다. CLI-Anything 같은 도구는, GUI만 제공하는 사내 도구나 레거시 관리자 콘솔을 Claude Code가 반복적으로 다뤄야 할 때 "매번 화면을 읽게 하는 대신 한 번 CLI로 컴파일해두는" 선택지를 제공한다 — 단, 생성된 CLI가 실제 백엔드를 그대로 호출한다는 점에서 **삭제·설정 변경 같은 위험한 명령에는 반드시 확인 게이트를 넣어야** mirroir-mcp 류의 안전 기본값과 같은 수준이 된다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — PMS·CRS 벤더 중 API 문서는 있지만 공식 CLI/SDK가 없는 경우가 흔하다. API 문서를 CLI-Anything에 넘겨 반복 조회·배치 작업용 CLI를 자동 생성하면, 에이전트가 매번 API 명세를 다시 읽는 대신 한 번 컴파일된 도구를 재사용할 수 있다. 다만 결제·예약 취소 등 되돌리기 어려운 엔드포인트는 생성 CLI에서 기본 비활성화하는 안전장치가 필요하다.

## 연관 자료

- [[2026-12-10-mirroir-mcp-iphone-control-agent]] — 계열, "탐색을 SKILL.md로 컴파일한다"는 같은 패턴을 API 없는 환경(아이폰 화면)에 적용한 대응판
- [[2026-06-08-anthropic-skills-building-guide]] — 계열, Agent Skill 설계 원칙 일반
- [[2026-10-26-flava-mcp-hub-ly-corporation-ai-infrastructure]] — 대조, MCP 서버 카탈로그 운영과 CLI-Hub라는 다른 유통 모델의 비교

## 한 달 뒤 회고

*(2027-01-11 즈음 — 실제로 CLI-Anything을 PMS 벤더 API 문서에 돌려보고, 생성된 CLI의 안전장치(위험 명령 확인 게이트)가 기본값으로 충분한지 점검.)*

---
title: "mirroir-mcp - AI 에이전트가 내 아이폰을 조작하는 MCP 서버(jfarcand, GitHub) — 한 번 탐색한 절차는 SKILL.md로 '컴파일'되어, 재생할 땐 AI가 필요 없다"
source_title: "jfarcand/mirroir-mcp"
source_url: "https://github.com/jfarcand/mirroir-mcp"
source_name: "GitHub"
referrer_url: "https://news.hada.io/topic?id=38708"
published_at: "2026-12-10"
summarized_at: "2026-12-10"
category: "ai"
tags: ["mcp", "claude-code", "ios", "device-automation", "agent-skill"]
---
# mirroir-mcp - AI 에이전트가 내 아이폰을 조작하는 MCP 서버(jfarcand, GitHub) — 한 번 탐색한 절차는 SKILL.md로 '컴파일'되어, 재생할 땐 AI가 필요 없다

> 출처: [jfarcand/mirroir-mcp](https://github.com/jfarcand/mirroir-mcp) (GitHub) · 정리일 2026-12-10

## 한 줄 요약

**mirroir-mcp는 macOS의 아이폰 미러링 기능을 통해 Claude Code·Codex·Cursor 같은 에이전트가 실제 로그인된 아이폰 화면을 읽고 조작하게 하는 MCP 서버이며, 탐색한 절차를 `SKILL.md`로 저장해 이후에는 AI 없이 그대로 재생할 수 있게 한다.**

## 핵심 포인트

- **별도 앱·탈옥 불필요** — macOS의 아이폰 미러링 기능만 쓰기 때문에 아이폰에 앱을 설치하거나 개발자 모드를 켤 필요가 없다. 이미 로그인해 둔 앱을 그대로 쓴다는 점이 핵심 — 테스트 계정을 따로 만들거나 재로그인할 필요가 없다.
- **기본은 OCR, 막히면 AI 비전** — Mac에서 화면의 글자와 위치를 OCR로 먼저 파악하고, 필요할 때만 AI 이미지 인식으로 아이콘·스위치 상태를 읽는다. macOS 26부터는 앱에서 재생되는 음성도 텍스트로 변환한다.
- **33개 도구, Claude Code 네이티브 설치 경로** — README에 따르면 `claude mcp add` 한 줄로 stdio 기반 서버(`npx -y mirroir-mcp`)를 등록할 수 있고, Claude Code 플러그인 설치 경로도 별도로 제공한다. macOS 15 이상과 화면 기록·손쉬운 사용 권한이 필요하다.
- **SKILL.md — 탐색을 "컴파일"한다** — `generate_skill` 도구가 앱을 한 번 탐색하며 절차를 `SKILL.md`로 기록하고, 이를 실행용으로 변환하면 CLI에서 AI 개입 없이 그대로 재생할 수 있다. 즉 첫 실행의 탐색 비용은 AI가 지불하고, 반복 실행은 결정적 스크립트로 공짜가 된다.
- **안전 기본값 — 비밀번호·설정 변경엔 멈춘다** — SKILL.md 지침은 모델에게 비밀번호·PIN을 입력하지 말고 요청 없이 iOS 설정을 열지 말라고 명시한다. 플러그인 설명에는 전송·구매·삭제·설정 변경 전에 반드시 확인을 구하라는 지시도 포함된다.

## 인상 깊은 문장

> "You need macOS 15 or later with an iPhone connected through iPhone Mirroring... A compiled skill can replay from the CLI with no AI in the loop." — WebSearch로 교차확인한 README 요약 (jfarcand/mirroir-mcp)

## 댓글

**원문(GeekNews 토픽)은 이 세션에서 ENOTFOUND로 접속 불가.** GitHub 레포 자체는 직접 WebFetch로 열리지 않아(동일 네트워크 제약 추정) WebSearch로 여러 미러/디렉터리 사이트(glama.ai, claudemarketplaces.com 등)를 교차확인해 재구성했다 — 공식 README 원문을 1차로 읽은 게 아니라는 한계가 있다. hada 댓글 수·반응도 원문 접속 실패로 확인하지 못했다. 패키지명이 `mirroir-mcp`/`iphone-mirroir-mcp` 등으로 디렉터리마다 갈려 있어, 설치 전 공식 레포 README를 직접 읽는 게 안전하다는 점도 WebSearch 결과 자체가 지적한 주의사항이다.

## 내 생각 · 적용점

### 핵심 전이 1 — Android용 ARTEMIS의 iOS 대응판, 같은 "접근성 우선, 비전은 fallback" 원칙

[[2026-09-11-google-artemis-android-automation]]은 Android에서 좌표·XPath 대신 접근성 트리를 우선하고 막힐 때만 시각 모델로 넘어간다. mirroir-mcp는 OCR을 우선하고 아이콘·스위치처럼 텍스트로 안 잡히는 요소만 AI 비전에 넘긴다 — **플랫폼이 달라도 "저렴하고 결정적인 방법을 먼저, AI 비전은 최후 수단"이라는 같은 설계 원칙**이 반복된다.

### 핵심 전이 2 — SKILL.md는 "AI 탐색 비용의 1회성화"라는 더 넓은 패턴의 사례

이 레포 자체가 Claude Code의 Agent Skill 메커니즘을 적극 쓰는데, mirroir-mcp의 `generate_skill`은 그 메커니즘을 모바일 UI 탐색에 적용한 구체 사례다. 한 번 AI가 탐색해 만든 절차를 결정적 스크립트로 "컴파일"해두면, 이후 반복 실행에서는 토큰 비용도, 비결정성도 사라진다 — [[2026-11-27-aws-bedrock-device-farm-nl-test-automation]]의 "자연어 테스트를 RAG로 학습시켜 유지보수 부담을 줄인다"는 접근과 방향은 다르지만 목표는 같다(1회성 AI 비용으로 반복 실행을 값싸게 만들기).

### 핵심 전이 3 — "MCP가 틀린 아이디어였을까"라는 질문에 대한 반례

[[2026-09-22-mcp-was-always-a-bad-idea]]는 모델이 강해질수록 API를 감싼 MCP 서버보다 직접 호출이 이긴다고 주장한다. 하지만 아이폰 화면 조작처럼 **공개 API가 없는 영역**에서는 MCP가 유일한 통합 경로다 — "API가 있을 때"와 "API가 없을 때"로 그 논쟁을 나눠야 한다는 반례로 쓸 만하다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — PMS·CRS 중 상당수는 모바일 앱 전용 기능(예: 객실 키 발급 앱, 하우스키핑 모바일 앱)을 API 없이 제공한다. mirroir-mcp 류의 "화면 미러링 + OCR/비전 + SKILL 컴파일" 접근은, API가 없는 벤더 모바일 앱의 반복 작업(상태 확인, 알림 처리)을 한 번 탐색해 스크립트로 고정하는 방식으로 응용할 여지가 있다. 다만 비밀번호 입력·결제·설정 변경은 안 되게 막는 안전 기본값을 그대로 가져와야 한다.

## 연관 자료

- [[2026-09-11-google-artemis-android-automation]] — 계열, Android용 대응판(접근성 트리 우선·비전 fallback)
- [[2026-11-27-aws-bedrock-device-farm-nl-test-automation]] — 계열, 자연어 테스트 자동화의 엔터프라이즈 버전
- [[2026-09-22-mcp-was-always-a-bad-idea]] — 반증/대조, "API가 없을 때 MCP가 유일한 경로"라는 반례
- [[2026-10-26-flava-mcp-hub-ly-corporation-ai-infrastructure]] — 계열, MCP 서버가 늘어날 때의 카탈로그·게이트웨이 운영 문제

## 한 달 뒤 회고

*(2027-01-10 즈음 — 공식 README를 직접 열어 33개 도구 목록과 SKILL.md 포맷을 1차 확인하고, Claude Code Agent Skill 생태계에서 비슷한 "탐색→컴파일" 패턴이 다른 도메인에도 퍼졌는지 확인.)*

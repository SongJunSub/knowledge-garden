---
title: "JetBrains, '기존 IDE는 사라지고 있다' — 차세대 통합 개발 환경 Focus와 IDE CLI 발표, Netflix 20~30% 효율 수치는 단일 보도"
source_title: "제목 미확인 (JetBrains 공식 블로그로 추정, 직접 접근 실패)"
source_url: ""
source_name: "JetBrains (공식 블로그 추정) · 2차 보도(TheNewStack, ITHome, Hakky)"
referrer_url: "https://news.hada.io/topic?id=39547"
published_at: "2026-12-15 (2차 보도 기준, 공식 발표 직접 확인 실패)"
summarized_at: "2026-12-24"
category: "engineering"
tags: ["jetbrains", "ide", "agentic-coding", "developer-tools", "netflix"]
---

# JetBrains, '기존 IDE는 사라지고 있다' — Focus와 IDE CLI 발표

> 출처: 공식 발표 원문 미확인 (JetBrains 블로그로 추정, 직접 접근 실패) · GeekNews 경유 · 정리일 2026-12-24
>
> **출처 한계.** news.hada.io 전면 차단. JetBrains 공식 블로그 URL도 WebSearch로 특정하지 못해 WebFetch 시도조차 못했다. 아래 내용은 TheNewStack·ITHome·Hakky(일본어) 등 2차 보도 3곳 이상이 공통으로 보도하는 내용만 추렸고, ***Netflix 효율 20~30% 개선 수치는 Hakky 단독 보도***라 별도로 표시했다.

## 한 줄 요약

**26년간 IDE를 만들어온 JetBrains가 "AI 에이전트가 기존 IDE 사용 방식 자체를 대체한다"고 보고, 모든 언어·저장소·에이전트를 하나로 묶는 새 IDE Focus와, 에이전트가 GUI 없이 코드 분석 엔진을 직접 호출하는 IDE CLI로 전략을 전면 재편한다.**

## 핵심 포인트

- Focus는 기존 IntelliJ 계열(IntelliJ IDEA, PyCharm, GoLand 등)의 ***후속 플랫폼***으로 제시되며, JetBrains Air와 내장 버전 관리를 기반으로 한 무료 경량 에디터가 기본 계층이고, 언어별 코드 인텔리전스는 필요에 따라 플러그인으로 추가된다.
- IDE CLI는 에이전트가 터미널이나 CI에서 ***GUI 없이*** JetBrains의 코드 분석 엔진(사용처 검색, 라이브러리 간 심볼 해석, 진단, 안전한 리팩터링)을 직접 호출하게 하는 도구다.
- 현재 여러 기업과 함께 Java/Kotlin 대상으로 테스트 중이며, 다른 언어 지원은 추후 확대 예정 — 정식 출시일은 아직 공개되지 않았다.
- **[단독 보도, 미교차확인]** Hakky 보도에 따르면 Netflix가 IntelliJ IDEA 코드 분석 엔진을 자체 CLI로 Claude Code·Codex에 연결해 Java/Kotlin 코드에 검증한 결과, 토큰 소비·작업 시간에서 ***20~30% 효율 개선***을 기록했다고 한다 — TheNewStack 등 다른 매체에서는 이 수치를 확인하지 못했다.
- 기존 라이선스는 대응하는 플러그인에 그대로 쓸 수 있으며, Focus·IDE CLI를 하나의 구독으로 묶을 가능성이 임원 발언으로 언급됐으나 구체적 가격은 미공개.
- 보도마다 세부가 엇갈린다 — 어떤 보도는 C#·C++가 초기 지원에서 빠질 수 있다 하고, 다른 보도는 C#·Java·Kotlin·Go·SQL을 코드 엔진 지원 언어로 나열한다.

## 인상 깊은 문장

> "기존 IDE는 사라지고 있다" (GeekNews 번역 제목, 원문 발언 직접 인용은 미확인)

## 댓글

hada 댓글 수 확인 불가. HN 큐레이션 여부 미확인.

## 내 생각 · 적용점

핵심 전이는 [[2026-12-21-coding-agent-orchestration-patterns]]와의 연결이다 — 그 노트가 정리한 "에이전트 오케스트레이션 패턴"은 결국 에이전트가 코드베이스를 얼마나 정확히 파악하느냐에 성패가 갈리는데, JetBrains가 내놓은 IDE CLI는 바로 그 "코드 이해" 레이어를 전용 엔진으로 떼어내 에이전트에 공급하겠다는 시도다. 다만 Netflix 수치가 단일 출처라는 점은 [[2026-12-23-hanwha-vision-awsops-chapter3-cost-visibility]] 같은 벤더 사례 노트들에서 반복돼온 "재현 불가능한 수치는 마케팅으로 간주" 원칙을 다시 적용해야 한다는 신호다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성은 멀다(제한적). 온다의 코딩 에이전트가 레거시 CRS 코드베이스에서 "사용처 검색·안전한 리팩터링"을 더 정확히 하게 해주는 전용 코드 분석 엔진이라는 아이디어 자체는 참고할 만하지만, 현재는 JetBrains 생태계(Java/Kotlin 중심) 한정이라 스택이 다르면 직접 적용은 어렵다. Focus/IDE CLI의 정식 출시 이후 다시 검토.

## 연관 자료

- [[2026-12-21-coding-agent-orchestration-patterns]] — 에이전트가 코드베이스를 이해하는 레이어의 중요성이라는 같은 축.
- [[2026-12-23-hanwha-vision-awsops-chapter3-cost-visibility]] — "벤더 단독 보고 수치는 보류" 원칙이 반복되는 사례.

## 한 달 뒤 회고 (2027-01-24)

JetBrains 공식 블로그 원문을 직접 확인할 수 있는지, Netflix 수치가 공식적으로 재확인됐는지, EAP(얼리 액세스)가 시작됐는지 점검.

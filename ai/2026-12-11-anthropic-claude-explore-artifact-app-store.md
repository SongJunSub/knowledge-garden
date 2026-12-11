---
title: "Anthropic, 동료의 Claude 아티팩트를 찾아 쓰고 복제하는 Explore 발표(GeekNews 경유, WebSearch 교차확인) — 7,000개 아티팩트를 만든 Klaviyo가 보여주는 건 '재사용'보다 '발견 비용'이 문제였다는 사실"
source_title: "Anthropic launches Explore for sharing Claude tools at work"
source_url: "https://9to5mac.com/2026/12/09/anthropic-launches-explore-for-sharing-claude-tools-at-work/"
source_name: "9to5Mac 외 다수(WebSearch 교차확인)"
referrer_url: "https://news.hada.io/topic?id=38757"
published_at: "2026-12-09"
summarized_at: "2026-12-11"
category: "ai"
tags: ["anthropic", "claude", "artifacts", "claude-explore", "no-code", "internal-tooling"]
---
# Anthropic, 동료의 Claude 아티팩트를 찾아 쓰고 복제하는 Explore 발표(GeekNews 경유, WebSearch 교차확인)

> 출처: [Anthropic launches Explore for sharing Claude tools at work](https://9to5mac.com/2026/12/09/anthropic-launches-explore-for-sharing-claude-tools-at-work/) (9to5Mac 외, WebSearch 교차확인) · [GeekNews](https://news.hada.io/topic?id=38757) 경유 · 정리일 2026-12-11

## 한 줄 요약

**Claude Explore는 동료가 공유한 아티팩트(계산기·대시보드 등 Claude로 만든 소형 도구)를 찾아 그대로 쓰거나 "Make your own"으로 비공개 복제해 코딩 없이 자연어로 수정하게 하는 기능으로, Team은 기본 활성화·Enterprise는 수동 활성화이며 EU·영국에서는 공개 페이지가 제공되지 않는다.**

## 핵심 포인트

- **회사 전용 갤러리 + Anthropic이 고르는 공개 갤러리** — 조직 내부에서는 동료가 만든 아티팩트를 모아볼 수 있는 전용 페이지가 제공되고, 별도로 Anthropic이 선별한 예시를 소개하는 공개 Explore 페이지도 운영된다. 관리자는 조직 페이지 상단에 유용한 도구를 고정(pin)할 수 있다.
- **"Make your own" — 복제 후 자연어로 수정** — 아티팩트를 비공개로 복제해 "변경할 내용"을 설명하면 코드를 직접 건드리지 않고 수정할 수 있다. 데스크톱에서는 적격 아티팩트를 Mac/Windows 앱으로 설치하는 기능과도 묶여 있다.
- **베타 범위가 플랜별로 다르다** — 웹·데스크톱 베타로 제공되며 Team은 기본 활성화, Enterprise는 소유자가 수동으로 켜야 한다. 공개 페이지는 EU·영국에서 이용할 수 없고, HIPAA 준수 조직에는 아직 제공되지 않는다고 WebSearch 결과가 전한다.
- **Klaviyo가 1년간 아티팩트 7,000개 이상을 만들었다는 수치** — Anthropic이 사례로 든 이 숫자는 "아티팩트를 만드는 건 쉬운데 찾아 쓰는 게 어려웠다"는 문제를 보여준다. Explore는 **생성 비용이 아니라 발견·재사용 비용을 줄이는 기능**이라는 점이 핵심이다.
- **공유 설정은 아티팩트별 opt-in** — 만든 사람이 아티팩트마다 "Show on Explore"를 켜야 공개 갤러리에 올라간다. 전사 공개가 아니라 창작자가 매번 선택하는 구조다.

## 인상 깊은 문장

> "A new Explore page helps your team find what coworkers share, plus a public page for ideas." — WebSearch로 교차확인한 Anthropic/Claude 공식 발표 요약

## 댓글

**원문(GeekNews 토픽)은 이 세션에서 ENOTFOUND로 접속 불가.** Anthropic/Claude 공식 블로그(`anthropic.com/news/build-artifacts`, `claude.com/blog/build-artifacts`)는 WebFetch로 열렸지만 2025년 7월 아티팩트 일반 공개 발표 페이지였고, 2026년 12월 Explore 전용 발표 원문은 이 세션에서 찾지 못했다. 위 내용은 9to5Mac·iClarified·letsdatascience·alphasignal·cryptobriefing 등 WebSearch 스니펫 교차확인으로 재구성했다 — **1차 공식 발표문을 직접 읽은 게 아니라는 한계**가 있다. hada 댓글 수·HN/Lobsters 큐레이션 여부도 원문 접속 실패로 확인 불가.

## 내 생각 · 적용점

### 핵심 전이 1 — "컴파일된 SKILL"과 "복제 가능한 아티팩트"는 같은 재사용 문제의 두 해법

[[2026-12-10-mirroir-mcp-iphone-control-agent]]의 `generate_skill`은 한 번 탐색한 절차를 SKILL.md로 "컴파일"해 AI 개입 없이 재생하게 한다. Claude Explore의 "Make your own"은 접근이 다르다 — **절차를 고정하는 대신 결과물(아티팩트) 자체를 복제해 다시 커스터마이즈**하게 한다. 둘 다 "한 번 만든 걸 어떻게 값싸게 재사용하는가"라는 같은 문제를 코딩 에이전트 생태계 전체가 각자 다른 방식으로 풀고 있다는 증거다.

### 핵심 전이 2 — Google Antigravity의 인터랙티브 아티팩트와 경쟁 구도

[[2026-08-28-antigravity-interactive-ui-artifacts]]는 Google Antigravity가 채팅에 HTML 아티팩트를 인라인 렌더링하는 기능을 내놓은 사례다. Anthropic의 Explore는 "렌더링"을 넘어 "조직 내 발견·공유·재사용 레이어"까지 제품화했다는 점에서 한 단계 더 나간 경쟁 수다 — 아티팩트 경쟁이 "만들기"에서 "찾기·재사용하기"로 옮겨가는 흐름을 보여준다.

### Claude 활용 관점

사용자가 Claude를 실무에 쓰는 입장이라면 이 기능은 직접 체크해볼 가치가 크다. 이 레포처럼 반복 작업(요약 노트 생성, 인덱스 갱신 등)을 하는 팀이라면, 한 번 만든 아티팩트(예: 대시보드·체크리스트)를 Explore로 공유하고 동료가 "Make your own"으로 변형해 쓰는 흐름이 사내 도구 확산 비용을 크게 줄일 수 있다. 다만 Team/Enterprise 활성화 방식이 다르므로 조직 플랜을 먼저 확인해야 한다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS/PMS 운영팀 내부에서 반복적으로 쓰는 소형 도구(예: 환율 변환기, 객실 요금 비교 계산기, 특정 리포트 포맷터)를 아티팩트로 만들어 Explore로 팀 내 공유하면, 매번 새로 요청하지 않고 "Make your own"으로 변형해 재사용할 수 있다. 다만 민감한 투숙객 데이터를 다루는 도구는 공개 설정(Show on Explore)을 켜지 않도록 운영 가이드라인이 필요하다.

## 연관 자료

- [[2026-12-10-mirroir-mcp-iphone-control-agent]] — 계열, "한 번 만든 걸 재사용"하는 다른 해법(SKILL.md 컴파일 vs 아티팩트 복제)
- [[2026-08-28-antigravity-interactive-ui-artifacts]] — 경쟁/대조, Google Antigravity의 인터랙티브 아티팩트 렌더링 기능

## 한 달 뒤 회고

*(2027-01-11 즈음 — Anthropic 공식 발표 원문을 직접 확인해 EU/UK 제한 이유와 HIPAA 미지원 배경을 재확인하고, 실제로 Explore를 업무에 써봤는지 점검.)*

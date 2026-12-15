---
title: "Tear, 재현하기 어려운 동시성 버그를 찾아내고 다시 실행하는 테스트 도구 (Anomaly, GitHub·GeekNews 경유) — 실패를 최소 재현 케이스로 자동 축소한다"
source_title: "anomalyco/tear: Deterministic simulation and model-based testing"
source_url: "https://github.com/anomalyco/tear"
source_name: "GitHub (Anomaly)"
referrer_url: "https://news.hada.io/topic?id=39012"
published_at: "2026-12-10 전후 (GitHub 생성 시점 기준 추정)"
summarized_at: "2026-12-15"
category: "engineering"
tags: ["testing", "deterministic-simulation", "model-based-testing", "concurrency", "opencode", "agent-skill"]
---
# Tear, 재현하기 어려운 동시성 버그를 찾아내고 다시 실행하는 테스트 도구 (Anomaly, GitHub·GeekNews 경유)

> 출처: [anomalyco/tear](https://github.com/anomalyco/tear) (GitHub · GeekNews 경유) · 정리일 2026-12-15

> **출처 한계**: `news.hada.io` egress 차단으로 원문 토픽·댓글은 확인하지 못했다. GitHub 저장소 자체는 WebSearch로 교차확인했지만, **스타 수가 소스마다 711~1,800개로 들쭉날쭉**하고(스냅샷 시점 차이로 추정), 3자 요약 중 하나는 "TypeScript, Rust, Swift를 지원한다"고 적은 반면 저장소 자체 표기 언어는 TypeScript 단일이라 ***언어 지원 범위는 확정하지 못했다***.

## 한 줄 요약
**OpenCode를 만든 Anomaly가 공개한 결정론적 시뮬레이션·모델 기반 테스트 도구로, 실제 애플리케이션을 수천 가지 실행 순서로 돌려 동시성 버그를 찾아내고, 발견한 실패를 최소 재현 케이스로 자동 축소해 다시 실행할 수 있게 한다.**

## 핵심 포인트
- 클라이언트·서버, 브라우저·백엔드 등을 함께 실행하면서 ***비동기 스케줄링·네트워크·시간(clock)을 직접 제어***해 실제 애플리케이션이 겪을 수 있는 수천 가지 동작 순서를 탐색
- 버그를 찾으면 ***동일한 오류가 재현되는 최소한의 입력·실행 단계로 자동 축소***(shrink)하고, 실패마다 재현용 토큰을 발급해 다른 컴퓨터에서도 같은 오류를 다시 실행 가능
- 속성 기반 테스트(property-based testing)를 결합해 "예상 상태와 실제 상태 비교"를 자동화
- Bun·Vitest·Jest·Cargo test 등 **기존 테스트 러너에 통합**되는 방식(3자 요약 기준, 저장소 자체 문서로 전부 확인하지는 못함)
- MIT 라이선스, npm 패키지 `@anomaly/tear`로 배포, 전역 `tear` CLI 제공
- ***OpenCode와 Claude Code를 포함한 코딩 에이전트용 agent skill(`skills/tear`)을 함께 제공*** — 에이전트가 직접 테스트를 작성·실행·재생(replay)할 수 있도록 설계
- planted-bug 시나리오가 포함돼 있어 `npx tear test shop/shop.tear.ts --plant-bug` 같은 명령으로 도구의 버그 탐지 능력 자체를 시연 가능

## 인상 깊은 문장
> GitHub 저장소 설명: "Deterministic simulation and model-based testing. Verify your code." — 동시성 버그 재현이라는 악명 높은 문제를 "결정론적으로 만들어서" 푼다는 짧고 명확한 선언.

## 댓글
hada 원문 차단으로 ***GeekNews 댓글 수는 확인하지 못했다***. HN·Lobsters의 별도 큐레이션 여부도 미확인. GitHub 트렌딩에는 오른 것으로 보이나(trendshift.io 집계 확인), 이것이 커뮤니티 평가를 대변하지는 않는다.

## 내 생각 · 적용점
- 가장 직접적인 연결은 같은 Anomaly/OpenCode 팀이 만든 [[2026-10-15-opencode-2-0-code-mode-background-agents]] — Tear가 OpenCode·Claude Code용 agent skill을 함께 내놓은 것은, 이 팀이 "에이전트가 직접 도구를 다루게 만든다"는 같은 철학을 코딩 harness(OpenCode)에 이어 테스트 영역까지 확장한 것으로 읽힌다.
- [[2026-10-16-addy-osmani-agentic-verification-e2e-property-tests]]와도 같은 축 — 그 글이 "AI가 쓴 코드를 AI 자신이 검증하게 만들 때 mock이 아니라 E2E/속성 기반 테스트여야 한다"고 주장했는데, Tear는 바로 그 처방(속성 기반 테스트 + 결정론적 실행)을 실제 도구로 구현한 사례로 볼 수 있다.
- 동시성 버그는 전통적으로 "우연히 재현되면 운이 좋은 것"이었는데, 이 도구가 주장하는 ***"실패를 최소 케이스로 자동 축소하고 토큰으로 재생"***이 실제로 작동한다면 디버깅 워크플로우 자체를 바꿀 수 있는 방향이다 — 다만 3자 소스 간 세부 사항이 엇갈리는 만큼 직접 써보기 전까지는 유보.

## 호스피탈리티 / CRS 적용 포인트
적용 가능성 있음(제한적) — CRS/예약 시스템은 **동시 예약 경쟁 상태(오버부킹), 재고 차감 레이스 컨디션**처럼 동시성 버그가 실제 매출 손실로 이어지는 영역이다. "여러 클라이언트가 같은 객실을 동시에 예약 시도할 때의 실행 순서"를 결정론적으로 시뮬레이션하고 실패를 최소 재현 케이스로 축소하는 접근은, 오버부킹 방지 로직 테스트에 원칙 수준에서 참고할 만하다. 다만 이 도구 자체가 TypeScript/Node 생태계 중심으로 보여, CRS 백엔드 스택에 따라 직접 도입 가능성은 다를 수 있다.

## 연관 자료
- [[2026-10-15-opencode-2-0-code-mode-background-agents]] — 같은 Anomaly/OpenCode 팀의 코딩 harness, "에이전트가 도구를 직접 다룬다"는 같은 철학
- [[2026-10-16-addy-osmani-agentic-verification-e2e-property-tests]] — "mock 대신 E2E·속성 기반 테스트가 검증 오라클이 되어야 한다"는 처방의 실제 구현 사례

## 한 달 뒤 회고
2027-01-15 즈음: Tear를 실제로 써본 사례나 리뷰가 늘었는지, 언어 지원 범위(TypeScript 단일인지 Rust·Swift까지인지)가 명확해졌는지 확인.

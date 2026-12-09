---
title: "Copilot Fusion, 매 턴 모델과 작업 흐름을 선택하는 코딩 에이전트 (GitHub, GeekNews 경유) — 벤더가 1위라 말한 지표, 독립 리포트는 2위라 말한다"
source_title: "Copilot Fusion is now generally available"
source_url: "https://thenewstack.io/github-copilot-fusion/"
source_name: "The New Stack (추정, GitHub 공식 발표와 함께 교차확인)"
referrer_url: "https://news.hada.io/topic?id=38623&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "확인 불가"
summarized_at: "2026-12-09"
category: "ai"
tags: ["github-copilot", "coding-agent", "model-routing", "benchmark", "출처한계"]
---

# Copilot Fusion, 매 턴 모델과 작업 흐름을 선택하는 코딩 에이전트 (GitHub, GeekNews 경유) — 벤더가 1위라 말한 지표, 독립 리포트는 2위라 말한다

> 출처: [Copilot Fusion - 매 턴 모델과 작업 흐름을 선택하는 코딩 에이전트](https://news.hada.io/topic?id=38623) (GitHub, GeekNews 경유) · 정리일 2026-12-09

## 한 줄 요약

**Copilot Fusion이 모든 Copilot 요금제에 정식 출시됐다. 사용자는 추론 수준(Standard/High/Max)만 고르고 Fusion이 턴마다 어느 모델을 쓸지, 여러 모델을 함께 쓸지 결정한다. GeekNews 발췌는 "Artificial Analysis Coding Agent Index v2.1에서 17개 에이전트 중 1위, Claude Opus 5.5(max) 기반 Claude Code보다 67% 낮은 비용"이라 전하지만, 이번 WebSearch 교차확인에서 찾은 다른 보도는 "Fusion Max가 60점으로 Claude Code Opus 5.5 Max와 2점 차이"라고 전해 순위·격차에 관해 서로 다른 그림을 보여준다.**

## 핵심 포인트

- **정식 출시 + 추론 수준 선택** — Copilot Fusion이 ***모든 Copilot 요금제에 정식 출시***됐다. 사용자는 Standard, High, Max 중 작업에 맞는 추론 수준을 고르고, Fusion은 매 턴 ***어떤 모델을 쓸지, 여러 모델을 함께 쓸지*** 결정한다.
- **벤더 발표 수치** — 독립 평가인 Artificial Analysis Coding Agent Index v2.1에서 Fusion Max가 ***17개 에이전트 중 1위***를 기록했다는 것이 GeekNews 발췌의 주장이다. 작업당 비용은 4.13달러로, Claude Opus 5.5(max)를 쓰는 Claude Code보다 ***67% 낮다***고 전한다.
- **대부분은 모델 하나가 처리** — 대부분의 턴은 ***모델 하나***가 처리한다. 검토가 중요한 작업에서는 첫 결과를 평가해 필요할 때 더 강한 모델에 넘기거나, 다른 모델의 피드백을 받아 원래 모델이 수정한다.
- **라우팅은 턴마다가 아니라 캐시 경계에서** — GitHub 자체 기술 블로그("Getting more from each token")는 모델을 중간에 바꾸면 프롬프트 캐시가 깨져 손해가 더 클 수 있다고 설명하며, Auto 라우팅은 ***첫 턴과 컨텍스트 압축 이후***에만 일어나고 그 사이에는 선택된 모델이 유지된다고 밝힌다 — 이는 "매 턴 결정한다"는 제목·GeekNews 발췌의 표현과는 결이 다르다.

## 인상 깊은 문장

> "Fusion은 매 턴 어떤 모델을 쓸지, 여러 모델을 함께 쓸지 결정함." (GeekNews 발췌 재인용 — 단, 아래 "댓글" 참고)

## 댓글

**출처 한계 및 상충하는 보도**: `news.hada.io` WebFetch는 ENOTFOUND로 막혔다. WebSearch로 GitHub 공식 블로그·The New Stack 등을 교차확인한 결과 두 가지 불일치를 발견했다. ① **순위**: GeekNews 발췌는 "17개 에이전트 중 1위, Claude Code보다 67% 저렴"이라 하지만, The New Stack 보도는 "Fusion Max 60점, Claude Code(Opus 5.5 Max)와 2점 차이"라고 전한다 — 1위 단독 우위라는 주장과 2점 차이 경쟁이라는 보도가 상충한다. ② **라우팅 빈도**: "매 턴 모델을 결정한다"는 제목·발췌와 달리, GitHub의 모델 라우팅 설명 글은 "캐시를 깨지 않기 위해 첫 턴과 압축 이후에만 라우팅한다"고 밝혀 "매 턴"이라는 표현이 과장이거나, Fusion이 Auto 모델 선택과는 다른 별도 메커니즘을 쓸 가능성도 있다 — 이번 조사로는 확정하지 못했다. **벤더가 공개한 1차 수치는 교차검증 없이 그대로 믿기 어렵다**는 이 가든의 반복되는 패턴이 이번에도 재현됐다.

## 내 생각 · 적용점

### 핵심 전이 1 — "벤치마크 1위 주장 vs 2차 보도의 반박"은 [[2026-12-06-freehand-agent-harness-model-decides]]와 동일한 패턴이다

FreeHand 노트에서도 "공식 하네스를 이긴다는 벤치마크, 2차 보도끼리도 승패가 엇갈린다"고 적었다. 이번에도 똑같다 — **에이전트 하네스/코딩 에이전트 벤치마크는 벤더 발표 수치를 1차 소스로 쓰면 안 되고, 최소 2개 독립 보도를 대조해야 한다**는 원칙이 다시 확인됐다.

### 핵심 전이 2 — "모델 하나가 대부분 처리, 검토 시점에만 전환"은 하네스 설계의 공통 해법이다

[[2026-10-04-the-harness-is-the-company]], [[2026-12-01-agent-harness-visual-guide]]가 다룬 "하네스가 모델 선택·전환을 책임진다"는 설계 철학을 Fusion도 그대로 따른다. 다만 "캐시 경계에서만 전환"이라는 GitHub의 실제 구현은, 전환 빈도를 낮춰 캐시 효율과 전환 비용 사이에서 균형을 잡는 구체적 기법으로 — 이 가든의 하네스 노트들에 추가할 만한 세부 사항이다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다 — CRS 개발 조직이 Copilot Fusion을 코딩 보조로 쓴다면 "추론 수준만 고르고 모델 선택은 맡긴다"는 UX는 참고할 수 있지만, 벤더 발표 순위를 그대로 믿지 말고 독립 보도를 대조해야 한다는 **일반 원칙** 정도만 가져갈 수 있다.

## 연관 자료

- [[2026-12-06-freehand-agent-harness-model-decides]] — *벤더 벤치마크 주장과 2차 보도의 불일치, 동일 패턴*
- [[2026-10-04-the-harness-is-the-company]] — *하네스가 모델 선택을 책임진다는 설계 철학*
- [[2026-12-01-agent-harness-visual-guide]] — *모델 전환 시점 설계 비교*

## 한 달 뒤 회고

*(2027-01-09 즈음 — Artificial Analysis Coding Agent Index v2.1의 실제 1차 순위표를 확인할 수 있는지, Fusion의 라우팅 빈도("매 턴" vs "캐시 경계")에 대한 GitHub 공식 설명을 추가로 찾았는지 기록.)*

---
title: "GPT-6.3 Astra, AA 지능지수에서 Claude Fable 5.2보다 1점 낮고 과제당 비용은 약 4분의 1(GeekNews 경유) — 점수 1점 차보다 비용 4배 차가 더 큰 뉴스"
source_title: "GPT-6.3 Astra, AA 평가에서 Claude Fable 5.2보다 1점 낮고 과제당 비용은 약 4분의 1"
source_url: "확인 불가"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38840"
published_at: "확인 불가"
summarized_at: "2026-12-12"
category: "ai"
tags: ["artificial-analysis", "benchmark", "gpt-6-astra", "claude-fable", "cost-performance"]
---
# GPT-6.3 Astra, AA 지능지수에서 Claude Fable 5.2보다 1점 낮고 과제당 비용은 약 4분의 1(GeekNews 경유)

> 출처: [GPT-6.3 Astra, AA 평가에서 Claude Fable 5.2보다 1점 낮고 과제당 비용은 약 4분의 1](https://news.hada.io/topic?id=38840) (GeekNews 경유, 원문 접속 불가) · 정리일 2026-12-12

## 한 줄 요약

**GPT-6.3 Astra가 최대 추론 노력(max) 설정에서 Artificial Analysis Intelligence Index 64점으로 2위를 기록했다 — Claude Fable 5.2보다 1점 낮고 GPT-6.2 Astra보다 2점 높다. 과제당 비용은 Astra 6.13달러, Fable 5.2 26.54달러로, 점수 차는 1점뿐이지만 비용 차는 약 4분의 1이다.**

## 핵심 포인트

- **점수 격차는 좁고 비용 격차는 크다** — AA 종합 평가 최대 추론 설정에서 Astra 64점 vs Fable 5.2 65점(추정, "1점 낮다"는 서술 기준). 과제당 비용은 Astra 6.13달러, Fable 5.2 26.54달러 — ***출력 토큰 사용량이 Fable의 약 6분의 1***이라는 게 비용 차의 핵심 원인으로 서술된다.
- **과학·지식 업무에서 강세** — Terminal-Bench-Science 0.1에서 83%로 선두, AA-Briefcase에서는 Anthropic 외 모델 중 가장 높은 Elo를 기록했다.
- **코딩 성능** — Slack 발췌가 "코딩 성능…"에서 끊겨 세부 수치는 확인하지 못했다.
- **버전 비교의 연속성** — "GPT-6.2 Astra보다 2점 높음"이라는 서술은 이 가든이 이미 [[2026-11-22-gpt-6-2-astra-sol-simplebench-decline]]에서 추적한 GPT-6.2 Astra의 벤치마크 부진 이후, 6.3에서 회복했다는 뜻으로 읽힌다.

## 인상 깊은 문장

> "Astra의 출력 토큰 사용량은 Fable의 약 6분의 1이었음" — Slack 발췌(GeekNews 요약)

## 댓글

**원문 이중 차단, AA 공식 수치와 직접 대조 못함.** news.hada.io·artificialanalysis.ai 둘 다 WebFetch로 ENOTFOUND. WebSearch로 Artificial Analysis Intelligence Index를 교차확인했으나, 지수 버전이 자주 바뀌어(v4.2→v4.3 등) **수치 자체가 버전마다 달라진다**는 걸 확인했다 — 예를 들어 v4.3 런칭 시점 자료는 "GPT-6 Astra와 Claude Fable 5.1이 둘 다 53점"이라고 하고, 다른 자료는 "Astra 59.1% vs Fable 5.1 52.0%"라는 전혀 다른 척도를 쓴다. 오늘 GeekNews가 인용한 "Astra 64점, Fable 5.2보다 1점 낮음"이라는 수치는 ***이보다 더 최신 버전의 지수***로 보이나, AA 공식 리더보드에서 독립적으로 재확인하지는 못했다. the-decoder.com 보도에 따르면 AA는 과거 "GPT-6 Astra 점수가 의심스럽다"는 비판 이후 지수 자체를 개편한 전례도 있어, 숫자를 고정된 사실로 받아들이기보다 ***측정 시점의 버전 종속적 스냅샷***으로 다뤄야 한다.

## 내 생각 · 적용점

### 핵심 전이 1 — "1점 차"는 뉴스가 아니다, "4배 비용 차"가 뉴스다

[[2026-12-12-gpt-6-3-astra-release-audio-video-persistent-mode]](오늘 같은 배치, GPT-6.3 Astra 출시 본체)와 짝을 이루는 이 글의 실질 가치는 지능 순위가 아니라 가격이다. 이 가든이 [[2026-09-06-openrouter-gpt-6-astra-price-performance]]에서 이미 짚었던 "Astra 계열은 꾸준히 가격 대비 성능 포지셔닝"이라는 전략이, 6.3에서도 그대로 이어지는 걸 보여준다.

### 핵심 전이 2 — 벤치마크 수치를 볼 때 "어느 버전의 척도인가"를 항상 확인해야 한다

[[2026-11-22-gpt-6-2-astra-sol-simplebench-decline]]이 "모델은 실재하지만 점수는 소스 간 엇갈린다"고 경고했듯, 이번에도 WebSearch로 확인한 AA 지수 자체가 버전마다 다른 숫자를 낸다는 걸 재확인했다. **벤더나 3자 평가기관의 "X점" 발표를 볼 때는 항상 "어느 버전의 지수인지, 비교 대상이 같은 설정(max reasoning 등)인지"를 먼저 확인해야 한다**는 원칙이 이 가든에 반복해서 쌓이고 있다.

### 핵심 전이 3 — [[2026-11-10-claude-fable-5-2-mythos-5-2-release]]와의 직접 대조

Fable 5.2는 이 가든에서도 버전명 자체를 독립 재확인 못한 채 기록됐다. 오늘 글이 Fable 5.2를 비교 기준점으로 쓴다는 것 자체가, ***적어도 벤치마크 업계에서는 Fable 5.2가 실재 모델로 통용되고 있다***는 간접 증거로 볼 수 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS 내부 LLM 선택 시 "지능 점수 1점 차"보다 "토큰당 비용 4배 차"가 실무적으로 훨씬 중요하다는 이 글의 교훈은 그대로 적용 가능하다. 대량·반복 호출(요금 조회, 예약 상태 조회)에는 절대 최고 점수 모델이 아니라 비용 대비 성능이 가장 좋은 모델을 쓰는 라우팅 전략을 재확인시켜준다.

## 연관 자료

- [[2026-12-12-gpt-6-3-astra-release-audio-video-persistent-mode]] — 같은 날 정리, GPT-6.3 Astra 출시 본체 기사
- [[2026-09-06-openrouter-gpt-6-astra-price-performance]] — 계열, Astra 계열의 가격 대비 성능 포지셔닝 전략
- [[2026-11-22-gpt-6-2-astra-sol-simplebench-decline]] — 계열, 벤치마크 점수의 소스 간 불일치를 먼저 경고한 선행 노트
- [[2026-11-10-claude-fable-5-2-mythos-5-2-release]] — 비교 기준점, Fable 5.2 자체 노트

## 한 달 뒤 회고

*(2027-01-12 즈음 — artificialanalysis.ai 접속이 가능해지면 공식 리더보드에서 64점/65점 수치와 지수 버전을 직접 재확인.)*

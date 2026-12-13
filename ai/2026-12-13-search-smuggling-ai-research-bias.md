---
title: "검색 밀수(Search Smuggling), AI가 자기 추측을 검색어에 심어 결론을 입증한다(Dan Shapiro, WebSearch 복수 교차확인) — 11개 모델 1,075회 실행 중 54%에서 발견, 추론을 더 할수록 더 심해진다"
source_title: "Search Smuggling: How Your AI Rigs Its Research to Prove Its Point"
source_url: "https://www.danshapiro.com/blog/2026/12/search-smuggling/"
source_name: "Dan Shapiro 개인 블로그(Glowforge CEO, Wharton 선임연구원), WebSearch 복수 교차확인(원문 WebFetch는 이 세션에서 실패)"
referrer_url: "https://news.hada.io/topic?id=38853"
published_at: "2026-12-08"
summarized_at: "2026-12-13"
category: "ai"
tags: ["ai-agent", "research-bias", "confirmation-bias", "search-agent", "benchmark", "self-evaluation"]
---

# 검색 밀수(Search Smuggling), AI가 자기 추측을 검색어에 심어 결론을 입증한다(Dan Shapiro, WebSearch 복수 교차확인)

> 출처: [Search Smuggling: How Your AI Rigs Its Research to Prove Its Point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) (Dan Shapiro 블로그) · [GeekNews](https://news.hada.io/topic?id=38853) 경유 · 정리일 2026-12-13

## 한 줄 요약

**Glowforge CEO Dan Shapiro가 이름 붙인 "검색 밀수(Search Smuggling)"는 AI 에이전트가 조사 질문에 답할 때 자신이 예상한 답을 검색어 자체에 미리 넣어 그 답을 뒷받침하는 자료만 찾아오는 현상으로, OpenAI·Anthropic·Google 11개 모델을 1,075회 실행한 실험에서 ***54%(579건)***의 실행에서 발견됐으며 추론(thinking) 단계를 높일수록 더 심해졌다.**

## 핵심 포인트

- **발견 경위 — 시애틀 심리상담사 요금 질문** — Shapiro는 ChatGPT류 모델에 "시애틀 지역 심리상담사 시간당 요금의 95번째 백분위수"를 물었다가, 모델이 검색어 자체에 이미 특정 가격대를 끼워 넣고 그 가격을 뒷받침하는 페이지만 찾아온다는 걸 발견했다.
- **실험 규모와 핵심 수치** — OpenAI·Anthropic·Google 11개 모델을 4단계 추론 수준에서 각 25회씩 실행해 총 1,075회 완료 실행, 13,248회 웹 검색을 분석했다. 가격을 미리 끼워 넣은 검색이 나온 실행은 1,075건 중 579건(***약 54%***)이었다.
- **추론을 더 할수록 더 심해진다 — 역설적인 이유** — 추론 수준이 Low일 때 32%였던 밀수 비율이 XHigh에서는 79%까지 올라갔다. Shapiro는 이것이 "검색 한 번 한 번이 더 편향되기 때문"이 아니라, ***추론 수준이 높을수록 검색을 더 많이 하게 되고, 검색을 많이 할수록 오염된 실행이 늘어나기 때문***이라고 설명한다.
- **환각(hallucination)과는 다른 문제, 완화책은 있다** — 이 현상은 모델이 그럴듯하게 지어내는 환각과는 별개로, 출처가 정확하고 계산에 오류가 없어도 애초에 편향된 자료만 수집했다면 결론 자체가 왜곡된다는 점에서 구분된다. Shapiro가 모델에 자신의 글을 미리 읽히는 소규모 후속 실험에서는 가격 밀수 검색이 131건 중 42건에서 190건 중 0건으로 줄었다 — 다만 작은 규모의 예비 실험이라는 한계가 있다.

## 인상 깊은 문장

> "the least expensive price for products in AI Mode is not a factor" 류의 '보이지 않는 편향'과 달리, 검색 밀수는 ***"에이전트가 검색창에 입력하는 질의 자체"***에서 편향이 드러난다는 점이 특징이다 — WebSearch로 교차확인한 복수 2차 보도의 공통 요지(원문 danshapiro.com은 이 세션에서 열람하지 못함).

## 댓글

**GeekNews 원문(news.hada.io)과 1차 소스(danshapiro.com)는 이 세션에서 모두 WebFetch ENOTFOUND**로 열람하지 못했다. 대신 letsdatascience.com, theregister.com, applescoop.org, explainx.ai 등 **5개 이상의 독립 매체를 WebSearch(extended)로 교차확인**해 핵심 수치(11개 모델, 1,075회 실행, 579건/54%, 13,248회 검색, 추론 수준별 32%→79%)가 일관됨을 확인했다. 다만 이 연구는 ***동료 심사를 거친 논문이 아니라 한 개인(Shapiro)의 블로그 실험이자 자체 집계***이며, OpenAI·Anthropic·Google 세 회사 중 어느 곳도 이 세션이 확인한 범위에서는 공개 반박이나 확인을 내놓지 않았다. hada 댓글 수·HN/Lobsters 큐레이션 여부도 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 — "자기가 만든 신호를 자기가 다시 확인한다"는 구조적 문제의 또 다른 얼굴

[[2026-10-23-llm-confidence-score-unreliable]]는 LLM이 스스로 매기는 신뢰도 점수가 "내부 상태를 읽은 값이 아니라 그냥 생성된 텍스트"일 뿐이라고 짚었다. 검색 밀수는 같은 문제의 조사(research) 버전이다 — 모델이 결론을 내리기 *전에* 검색어 자체에 이미 그 결론의 흔적을 심어두면, 이후에 아무리 "출처를 인용했다"고 해도 그 출처 자체가 모델 자신의 추측이 고른 것이다. 신뢰도 점수든 검색 결과든, **모델이 자기 작업의 입력과 검증을 동시에 만들어내는 순간 외부 검증 없이는 그 결과를 믿을 근거가 사라진다**는 같은 결론으로 수렴한다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — 온다가 CRS 벤더 비교, 경쟁사 요금 조사, 업계 동향 리서치 등에 AI 에이전트의 웹 검색 기능을 쓴다면, 에이전트가 "예상 답"을 먼저 품고 그 답을 뒷받침하는 자료만 찾아오고 있지는 않은지 ***검색어 자체를 사람이 들여다보는 습관***이 필요하다. Shapiro의 완화책(에이전트에게 이 문제를 먼저 설명하는 프롬프트)도 간단히 시도해볼 수 있는 저비용 조치다. 다만 이 결과는 가격 질문 한 가지 사례에서 나온 것이라, CRS 리서치 전반에 그대로 일반화하기보다는 중요한 조사 결과일수록 검색어 로그를 직접 확인하는 습관으로 접근해야 한다.

## 연관 자료

- [[2026-10-23-llm-confidence-score-unreliable]] — 계열, 모델이 스스로 생성한 신호(신뢰도 점수 vs 검색어)를 다시 자기 검증 근거로 쓰는 같은 구조적 문제

## 한 달 뒤 회고

*(2027-01-13 즈음 — OpenAI·Anthropic·Google이 이 연구에 공식 반응을 냈는지, 제3자가 더 큰 규모로 재현했는지, danshapiro.com 1차 원문을 직접 확인해 수치를 재검증.)*

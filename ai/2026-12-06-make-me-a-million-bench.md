---
title: "Make Me a Million-Bench (Andon Labs, GeekNews 경유) — 15개 사업 전부 적자, n=5의 벤치마크가 전하는 교훈"
source_title: "Make Me a Million-Bench: AI가 현실에서 회사를 만드는 벤치마크"
source_url: "https://news.hada.io/topic?id=38423"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38423"
published_at: "2026-12-06 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-06"
category: "ai"
tags: ["andon-labs", "agent-benchmark", "vending-bench", "ai-economy", "출처한계"]
---
# Make Me a Million-Bench (Andon Labs, GeekNews 경유) — 15개 사업 전부 적자, n=5의 벤치마크가 전하는 교훈
> 출처: [Make Me a Million-Bench: AI가 현실에서 회사를 만드는 벤치마크](https://news.hada.io/topic?id=38423) (GeekNews 경유) · 정리일 2026-12-06

## 한 줄 요약

**Andon Labs가 AI 모델 3종에 각 1,000달러씩 주고 77시간 동안 실제 사업을 운영시켰더니 15개 사업 모두 적자였다 — 그런데 모델당 사업이 5개뿐이라는 표본 크기를 보면, 이건 "AI가 사업에 서툴다"는 결론보다 "아직 결론 내리기엔 이르다"는 신호에 더 가깝다.**

## 핵심 포인트

- Andon Labs가 AI 모델 3종에 각각 5개 사업을 맡기고, 사업당 초기 자금 **1,000달러**로 **77시간 동안 실제 고객에게 판매**해 이익을 극대화하도록 평가함
- **15개 사업 모두 적자**였으며, GPT-6.2 Astra는 매출 없이 지출을 최소화해 손실이 가장 적었고 Claude Fable 5.2는 11건을 판매해 약 **698달러의 매출**을 올림
- 모델들은 제품 개발과 주문 이행까지 수행했지만, **고객 확보 비용과 전환율, 위험 감수 성향, 지시를 해석하는 방식**에서 큰 차이를 보임
- 유료 주문 **12건은 모두 이행**됐으나, 모델당 사업이 5개뿐이고 평가 기간도 77시간으로 짧아 통계적으로 일반화하기 어려움(이후 발췌 끊김)

## 인상 깊은 문장

> "15개 사업 모두 적자였으며, GPT-6.2 Astra는 매출 없이 지출을 최소화해 손실이 가장 적었고 Claude Fable 5.2는 11건을 판매해 약 698달러의 매출을 올림" (Slack 발췌 요약)

## 댓글

hada.io 원문 댓글 수·HN/Lobsters 큐레이션 여부 미확인(news.hada.io WebFetch 접근 차단). **출처 한계·표본 크기(가장 중요한 한계)**: WebSearch로 "Make Me a Million-Bench"라는 정확한 명칭의 벤치마크를 직접 찾지는 못했다. 대신 Andon Labs가 실제로 운영하는 벤치마크 계열(Vending-Bench, Vending-Bench 2, Butter-Bench 등, Project Vend로 시작)을 여러 2차 자료(Epoch AI, The Register, latent.space)로 확인했고, 이 조직이 "AI에게 실제 사업을 맡겨 평가한다"는 방법론을 반복적으로 쓴다는 점은 신뢰할 만하다. 다만 이 글이 전하는 구체 수치(모델당 5개 사업, 698달러 매출 등)는 교차확인하지 못했다. **n=5라는 표본 크기는 결정적 한계다** — 모델당 사업 5개, 77시간이라는 짧은 기간으로는 "GPT-6.2가 더 신중하다" 같은 성향 차이조차 통계적으로 유의한 결론이 아니라 관찰된 사례 수준으로만 읽어야 한다. Epoch AI의 Vending-Bench 2 리뷰도 "결함 있음(Flawed)" 평가를 내린 바 있어, 이 벤치마크 계열 전반이 아직 성숙한 평가 도구는 아니라는 점도 참고할 만하다.

## 내 생각 · 적용점

- **전이 1 — "모델이 돈을 벌었다"는 숫자는 벤더 비교 맥락에서 항상 의심하고 봐야 한다**: [[2026-12-05-openai-revenue-miss-tech-stock-selloff]]가 다룬 OpenAI 매출 미달 이슈와 이 노트를 나란히 놓으면, "AI가 실제로 돈을 번다/못 번다"는 서사 자체가 지금 AI 업계에서 검증이 가장 안 되는 영역이라는 게 드러난다. 698달러 매출도 n=5에서 나온 숫자라 "Claude가 GPT보다 사업을 잘한다"는 결론으로 확장할 수 없다.
- **전이 2 — 벤치마크의 "현실성"과 "통계적 신뢰성"은 서로 다른 축이다**: 사업을 실제로 운영하게 하는 방식은 코딩 벤치마크보다 현실에 가깝지만, 표본이 작을수록 "현실적인데 신뢰할 수 없는" 결과가 나온다. AI 벤치마크를 읽을 때 "실제 환경이냐"와 "n이 몇이냐"를 분리해서 평가하는 습관이 필요하다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. 온다는 AI에게 독립 사업체를 운영시킬 계획이 없고, 이 벤치마크의 "고객 확보·전환율" 축도 CRS 도메인과 거리가 있다. 다만 "표본 크기가 작은 AI 평가 결과를 벤더 선택 근거로 쓰지 않는다"는 원칙은, 향후 AI 벤더의 자체 벤치마크 수치를 평가할 때 그대로 적용할 수 있다.

## 연관 자료

- [[2026-12-05-openai-revenue-miss-tech-stock-selloff]] — "AI가 돈을 번다/못 번다"는 같은 종류의 검증 안 된 서사

## 한 달 뒤 회고

2027-01-06 즈음 — Andon Labs가 이 벤치마크의 상세 리포트나 재현 데이터를 공개했는지, "Make Me a Million-Bench"라는 명칭이 공식 발표에서 확인되는지 점검한다.

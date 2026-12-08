---
title: "AI 수학은 어떤 모습인가: n log n보다 빠른 정수 곱셈 알고리듬 살펴보기 (Vitalik Buterin 추정) — 이론적으로는 이겼지만 변환을 묶는 부가비용 때문에 현실에서는 아직 못 쓴다"
source_title: "확인 불가 (Vitalik Buterin 블로그 글로 추정, 정확한 제목·URL 미특정)"
source_url: "https://news.hada.io/topic?id=38550"
source_name: "GeekNews, 원문 미확인"
referrer_url: "https://news.hada.io/topic?id=38550&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "확인 불가"
summarized_at: "2026-12-08"
category: "ai"
tags: ["integer-multiplication", "ai-math", "schonhage-strassen", "vitalik-buterin", "algorithmic-innovation", "출처한계"]
---

# AI 수학은 어떤 모습인가: n log n보다 빠른 정수 곱셈 알고리듬 살펴보기 (Vitalik Buterin 추정)

> 출처: GeekNews [id=38550](https://news.hada.io/topic?id=38550) 경유, 원문 매체·저자 미특정(이더리움 공동 창립자 Vitalik Buterin으로 Slack 발췌가 추정) · 정리일 2026-12-08
>
> **출처 한계**: `news.hada.io`가 egress 차단으로 막혀 원문을 열람하지 못했다. WebSearch로 Vitalik Buterin의 정확한 블로그 글(제목·URL)을 특정하지 못했다 — 저자가 정말 Buterin인지조차 Slack 발췌의 "이더리움 공동 창립자"라는 서술에만 의존한다. 대신 배경 사건은 교차확인됐다: 2021년 Harvey·van der Hoeven이 증명한 O(n log n) 정수 곱셈 알고리듬(Schönhage-Strassen 1971년 추측 확인)이 공식 최선 경계였는데, 이후 더 나은 (log n)^ε 항의 개선을 주장하는 논문이 나와 그 2021년 알고리듬의 공동 저자 David Harvey 본인이 "2주간 검토 후 타당해 보인다(plausible)"고 평가했다는 보도가 있다. 이 사건이 Slack이 말하는 "AI가 발견한 알고리듬"과 동일한 사건인지는 확정하지 못했다.

## 한 줄 요약

**AI가 발견한 정수 곱셈 알고리듬은 입력이 커질 때 이론적으로는 `n log n`보다 느리게(= 더 좋게) 늘어나지만, 여러 변환을 묶는 과정에서 부가 비용이 커져 현실적인 입력 크기에서는 아직 쓸 수 없다는 글.**

## 핵심 포인트

- Vitalik Buterin(이더리움 공동 창립자)의 글로 추정되며, AI가 발견한 정수 곱셈 알고리듬이 ***이론적으로는 더 빠른데도 실제로 쓰기 어려운 이유***를 다룸
- AI가 발견한 알고리듬은 입력이 커질 때 계산량이 `n log n`보다 ***느리게*** 늘어남(= 점근적으로 더 좋은 복잡도). 다만 여러 변환을 묶어 연산을 줄이는 과정에서 부가 비용이 커져, 현실적인 입력 크기에서는 실용적이지 않음
- 핵심은 FFT를 ***Walsh 변환*** 묶음으로 바꾸고, 중간 계산 상태를 공유하는 복잡한 구성을 통해 비선형 연산 일부를 선형 덧셈·뺄셈으로 대체하는 것(Slack 발췌가 여기서 끊김)
- (WebSearch 교차확인) 2021년 Harvey·van der Hoeven의 O(n log n) 알고리듬이 지금까지의 공식 최선 경계였고, 2026년 한 논문이 그보다 나은 (log n)^ε 항 개선을 주장했으며, 공동 저자 David Harvey 본인이 "타당해 보인다"고 평가했다는 보도가 있다. 다만 "AI가 발견"이라는 주체가 정확히 어떤 시스템인지는 교차확인하지 못했다

## 인상 깊은 문장

(원문 미확보, 1차 인용 없음. Slack 발췌 핵심 구절만 위 핵심 포인트에 보존)

## 댓글

hada 댓글 수·HN/Lobsters 큐레이션 여부 확인 불가. 더 근본적인 한계: Vitalik Buterin의 정확한 블로그 글(제목·URL)을 WebSearch로 특정하지 못했다는 점을 분명히 밝힌다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-10-12-ai-models-struggle-human-algorithmic-innovation]]의 "AI는 개방형 발견에 약하다"는 결론과 정면으로 부딪히는 반대 사례

10월 노트는 Epoch AI의 InnovationEval에서 AI가 3,000 GPU시간을 받고도 인간이 이미 찾은 학습 기법(SDPO)을 독립적으로 재발견하는 데 2~15%밖에 성공하지 못했다고 보여줬다. 이 글(이 추정이 맞다면)은 정반대로 ***AI가 수십 년간 인간이 풀지 못한 이론적 개선을 찾아냈다***는 사례다. 두 글을 나란히 놓으면 "AI는 열린 문제에 약하다"는 단순 명제가 아니라 — ***문제의 종류(학습 기법 재발명 vs 순수 수학적 복잡도 개선)에 따라 AI의 발견 능력이 크게 갈린다***는 더 정교한 가설로 다듬어진다.

### 핵심 전이 2 — [[2026-11-26-scott-aaronson-ai-math-scale]]가 경고한 "당사자의 신중함과 보도의 과장 사이 간극"이 여기서도 반복된다

이 글 자체가 "이론적으로는 빠른데 실제로는 못 쓴다"는 ***신중한 단서를 스스로 달고 있다*** — 원 저자(Buterin로 추정)부터 과장 없이 한계를 짚는 드문 사례로 보인다. 다만 이 레포의 원문 미확인 상태에서는 이 평가 자체도 조심스럽게 남겨야 한다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 순수 이론전산학 알고리듬 복잡도 개선은 CRS/호스피탈리티 도메인에 직접 전이할 지점이 없다. 다만 "이론적 개선이 현실 입력 크기에서 부가비용 때문에 못 쓰인다"는 구조 자체는 — 온다 내부에서 "Big-O가 좋아 보이는 최적화"를 실제 운영 규모(호텔 체인 재고 건수, 예약 트래픽 규모)에서 검증 없이 채택하지 말라는 원칙만 느슨하게 참고할 수 있다.

## 연관 자료

- [[2026-10-12-ai-models-struggle-human-algorithmic-innovation]] — "AI는 개방형 발견에 약하다"는 결론과 정반대 방향의 사례, 문제 종류에 따라 갈린다는 가설 보강
- [[2026-11-26-scott-aaronson-ai-math-scale]] — AI 수학 성과 보도의 과장 경계 패턴, 이 글은 드물게 스스로 한계를 짚는 사례

## 한 달 뒤 회고

2027-01-08 즈음 — Vitalik Buterin의 정확한 원문(vitalik.eth.limo 등)을 찾아 제목·날짜·AI 시스템 이름을 확정하고, "AI가 발견"의 주체가 어떤 모델/연구인지 재확인한다.

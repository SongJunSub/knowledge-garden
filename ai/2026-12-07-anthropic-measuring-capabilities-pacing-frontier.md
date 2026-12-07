---
title: "최첨단 AI 개발 속도를 조절하기 위한 모델 역량 측정 (Jared Kaplan, Anthropic) — 손실 곡선이 같아도 AECI는 130에서 140으로 뛴다"
source_title: "Measuring capabilities to pace the frontier"
source_url: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
source_name: "Anthropic (공식 리서치 블로그)"
referrer_url: "https://news.hada.io/topic?id=38474"
published_at: "2026-12-04"
summarized_at: "2026-12-07"
category: "ai"
tags: ["anthropic", "ai-pacing", "aeci", "alignment", "jared-kaplan"]
---
# 최첨단 AI 개발 속도를 조절하기 위한 모델 역량 측정 (Jared Kaplan, Anthropic)
> 출처: [Measuring capabilities to pace the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) (Anthropic) · 정리일 2026-12-07

## 한 줄 요약

**Anthropic 공동창립자 Jared Kaplan이 12월 4일 사전학습 손실 곡선을 공개하며, 손실만으로 AI 개발 속도를 조절하면 강화학습(RL)발 역량 향상을 놓치므로 종합 역량(AECI)·모니터 회피 능력·AI 연구 가속도를 함께 측정해야 한다고 제안했다.**

## 핵심 포인트

- OpenAI의 Jakub Pachocki가 2026년 11월 22일 사전학습 손실 추세를 공개하고 속도조절(pacing) 기준으로 쓰자고 제안한 데 대한 응답으로, Kaplan이 ***Anthropic의 손실 곡선을 처음 공개***함
- 사전학습 손실은 모델 역량을 한 숫자로 보여주는 유용한 연구 도구지만, 속도 제한 기준으로는 두 가지 한계가 있음 — ***(1) 강화학습으로 얻는 역량 향상을 거의 반영하지 못하고, (2) 학습 일정·목적함수만 바꿔도 손실을 조작(Goodhart)할 수 있음***
- 실증 사례: Claude 3.5, 3.6, 3.7 Sonnet은 사전학습 손실이 거의 동일했지만, 내부 종합역량 지표 ***AECI 점수는 130 → 133 → 140으로 상승***함(OpenAI GPT-4o 127, o1 142.5, o3 149, GPT-4.5 137)
- 사전학습에만 상한을 두면 연구 자원이 ***RL 쪽으로 쏠려 더 위험한 경로***가 될 수 있다고 경고하며, 대신 종합역량(ECI/AECI)·모니터 회피 평가·AI의 AI연구 가속 정도(+인간 개입 수준)를 함께 추적하자고 제안함
- Anthropic은 Claude가 내부 AI R&D 업무의 ***26%를 "주도"***하고 있다고 별도로 공개했고, 자동 감사 기반 오정렬 점수(낮을수록 좋음)는 모델이 클수록 낮아지는 경향(Haiku 5.5 3.19, Sonnet 5.5 3.10, Opus 5.5 2.79, Fable 5.2 2.67)을 보여, 사전학습 중심 확장이 RL 중심 확장보다 안전할 수 있다는 예비 증거로 제시함(저자는 이를 "예비적·정황적"이라고 명시)

## 인상 깊은 문장

> "손실 곡선은 회사마다 데이터셋과 측정 코드베이스가 달라, Anthropic과 OpenAI의 수치를 직접 비교할 수 없다." (WebFetch로 확인한 원문 요지)

## 댓글

GeekNews 원문(id=38474) 자체는 news.hada.io WebFetch 접근 차단으로 읽지 못했으나, Anthropic 공식 원문(anthropic.com)은 WebFetch로 직접 접속·확인했다. **출처 한계**: 손실 곡선의 구체 축 범위(Anthropic 약 0.22~0.32, OpenAI 약 0.70~1.00)는 원문 기준이며 두 회사 간 직접 비교가 불가능하다는 점을 저자 스스로 명시했다. AECI/ECI 점수는 Anthropic의 자체 내부 지표라 제3자 재현은 불가능하다. 저자 Jared Kaplan은 Anthropic 공동창립자·CSO로, 자사 안전 담론을 자사에 유리하게 서술할 이해관계가 있다는 점을 감안해 읽어야 한다. hada.io 댓글 수·HN/Lobsters 큐레이션 여부는 미확인.

## 내 생각 · 적용점

- **전이 1 — Claude를 "버전 번호"가 아니라 "역량 지표 추이"로 추적해야 한다**: 내(사용자)가 Claude를 도구로 쓸 때, 단순히 Sonnet/Opus/Fable이라는 이름보다 AECI 같은 종합역량 추이가 각 버전 사이에 실제로 얼마나 벌어지는지를 보면 "다음 버전으로 갈아탈 가치가 있는가"를 더 근거 있게 판단할 수 있다. 이 글이 공개한 수치(3.5→3.7 Sonnet의 AECI 130→140)는 같은 "Sonnet" 라인 안에서도 체감 성능 차이가 왜 나는지 설명해준다.
- **전이 2 — AI 속도조절 담론의 계열**: [[2026-12-06-anthropic-falls-short-of-its-ideals]]가 "Anthropic이 말과 행동의 간극이 있다"고 비판한 것과 나란히 놓으면, 이 글은 Anthropic이 스스로 속도조절 지표를 공개구조화하려는 ***구체적 시도***라는 점에서 반증까지는 아니지만 "그 비판에 대한 하나의 응답 데이터"로 읽을 수 있다. [[2026-12-01-dario-amodei-pace-the-frontier-part2]](사전학습 6주 연기 실험)와는 같은 "속도조절" 계열로, 이번 글은 그 계열의 ***측정 방법론 쪽***을 보강한다.

## 호스피탈리티 / CRS 적용 포인트

멀다. AI 안전·속도조절 담론은 B2B CRS와 직접 접점이 거의 없다. 다만 "벤더(Claude/GPT)의 역량 수준이 모델 이름이 같아도 계속 바뀐다"는 전제를 깔고 AI 연동을 설계해야 한다는 원칙 정도만 가볍게 참고할 만하다 — 예를 들어 CRS에 LLM 기반 기능(응대 자동화 등)을 붙일 때, 벤더가 "같은 모델"이라고 불러도 내부적으로 역량이 달라질 수 있다는 점을 회귀 테스트 주기에 반영.

## 연관 자료

- [[2026-12-06-anthropic-falls-short-of-its-ideals]] — Anthropic의 안전 담론과 실제 행동 사이 간극을 비판한 글, 이 글은 그 비판에 대한 구체적 대응 데이터로 읽을 수 있음
- [[2026-12-01-dario-amodei-pace-the-frontier-part2]] — 같은 "프론티어 속도조절" 계열, 사전학습 지연이라는 실행 쪽을 다룸
- [[2026-12-01-anthropic-cirg-lattice-cryptography-assessment]] — 같은 주(12월 초) Anthropic이 공개한 또 다른 기술 평가 글, 조직이 현재 "공개적 자기평가"를 늘리는 흐름의 일부로 묶어 볼 수 있음

## 한 달 뒤 회고

2027-01-07 즈음 — OpenAI가 Anthropic의 AECI 공개에 대응해 자체 종합역량 지표를 공개했는지, 업계가 "손실 곡선 대신 종합역량 지표"를 속도조절 표준으로 받아들이는 움직임이 있는지 점검한다.

---
title: "SpaceX, 코딩과 엔지니어링용 AI Grok 5 베타 출시"
source_title: "SpaceX, 코딩과 엔지니어링용 AI Grok 5 베타 출시"
source_url: "확인 불가"
source_name: "xAI/SpaceX 공식 발표 (GeekNews 경유)"
referrer_url: "Slack #개발-뉴스-dev-news (GeekNews 봇), news.hada.io/topic?id=40096"
published_at: "2027-01-01 (추정)"
summarized_at: "2027-01-01"
category: "ai"
tags: ["grok", "spacex", "xai", "로켓공학ai", "벤치마크", "트랜스포머"]
---

# SpaceX, 코딩과 엔지니어링용 AI Grok 5 베타 출시

> 출처: [SpaceX, 코딩과 엔지니어링용 AI Grok 5 베타 출시](https://news.hada.io/topic?id=40096) (GeekNews) · 정리일 2027-01-01
>
> **출처 한계**: news.hada.io 접속 불가(ENOTFOUND)로 Slack GeekNews 봇 요약이 1차 소스다. WebSearch로 시리즈 흐름(Grok 4.5 베타 2026-06, Grok 4.7 출시 2026-09)은 교차확인했지만 검색 결과는 "Grok 5는 아직 개발 중"이라는 시점(검색 데이터 기준)까지만 확인되고, 오늘 발표된 Grok 5 베타 자체의 독립 보도는 찾지 못했다 — 시리즈의 자연스러운 다음 단계로는 앞뒤가 맞지만, 벤치마크 수치(94.8%, AA Briefcase 점수, 학습 비용 등)는 전적으로 Slack 봇 요약에 의존하며 검증하지 못했다.

## 한 줄 요약

**SpaceX Super Intelligence가 차량 제어 소프트웨어 수정부터 브라우저용 3D 세계 제작까지 맡길 수 있는 Grok 5를 베타로 출시했고, 로켓 유도·항법·제어 평가에서 이전 모델 대비 적은 토큰으로 더 높은 점수를, 전문 지식 평가에서는 GPT-6.3 Astra보다 낮은 비용으로 더 높은 점수를 기록했다고 주장한다.**

## 핵심 포인트

- SpaceX Super Intelligence가 차량 제어 소프트웨어 수정부터 브라우저용 3D 세계 제작까지 맡길 수 있는 ***Grok 5를 베타로 출시***.
- SpaceX 자체 로켓 유도·항법·제어 평가에서 Grok 4.7보다 적은 토큰을 출력하고도 ***61.7%p 높은 94.8%***를 기록.
- 전문 지식 업무 평가 AA Briefcase에서 GPT-6.3 Astra보다 높은 점수를 내면서 ***작업당 비용은 55% 낮았음***.
- ***1.8조 매개변수의 루프형 트랜스포머***로, NVIDIA GPU 22만 개를 동원해 ***100조 토큰을 11일 만에 학습***하고 GPU당 추론 처리량을 Grok 4.7의 5배로 높임.

## 인상 깊은 문장

> "NVIDIA GPU 22만 개를 동원해 100조 토큰을 11일 만에 학습." (Slack GeekNews 봇 재요약)

## 댓글

hada 댓글 수는 원문 비접속으로 확인 불가. 모든 벤치마크 수치(94.8%, 55% 비용 절감, 추론 처리량 5배)가 ***SpaceX/xAI 자체 발표·자체 벤치마크***라는 점을 분명히 해둔다 — 독립 기관의 검증이나 제3자 재현 결과는 이 시점에 확인되지 않았다. 이 가든에는 [[2026-12-31-spacex-trained-grok-on-claude-distillation.md]](SpaceX가 경쟁사 Claude를 증류해 Grok을 학습시키다 적발된 사건)가 바로 전날 정리돼 있는데, 그 사건과 겹쳐 보면 "자체 발표 벤치마크"에 대한 신뢰는 한층 더 보수적으로 읽을 필요가 있다.

## 내 생각 · 적용점

바로 전날 정리한 [[2026-12-31-spacex-trained-grok-on-claude-distillation.md]]은 SpaceX가 벤더 약관을 어기고 Claude를 증류해 Grok을 훈련시킨 정황이 드러난 사건이었다. 그 사건 바로 다음 날 SpaceX가 "로켓 공학 특화 최신 모델"을 베타로 내놨다는 건 공교로운 타이밍이다 — 이 증류 논란이 오늘 발표된 Grok 5의 학습 데이터·방법론에 실제로 영향을 줬는지는 이 요약만으로 알 수 없지만, 같은 회사의 연속된 두 사건으로서 함께 추적할 가치가 있다. "1.8조 매개변수 루프형 트랜스포머"라는 아키텍처 선택은 같은 배치의 [[2027-01-01-river-ai-4-person-team-2-66t-param-model]](MoE 구조로 활성 파라미터를 2%로 줄인 River AI)와 대조하면, "거대 모델을 다루는 두 가지 다른 전략(루프형 재사용 vs MoE 희소 활성화)"을 나란히 볼 수 있는 좋은 쌍이다.

## 호스피탈리티 / CRS 적용 포인트

**직접 적용은 멀다.** 로켓 유도·제어 특화 벤치마크는 CRS와 접점이 없다. 다만 "자사 벤치마크만으로 성능을 주장하는 발표를 어떻게 읽을 것인가"라는 태도 차원의 원칙은, 온다가 외부 AI 벤더의 "우리 모델이 N% 더 정확하다"는 영업 자료를 검토할 때도 그대로 적용된다 — 독립 검증 여부를 먼저 확인하는 습관.

## 연관 자료

- [[2026-12-31-spacex-trained-grok-on-claude-distillation.md]] — 바로 전날 정리한, 같은 회사의 벤더 약관 위반 증류 사건.
- [[2027-01-01-river-ai-4-person-team-2-66t-param-model]] — 같은 날 정리한, 다른 아키텍처 전략(MoE)의 초대형 모델 사례.
- [[2026-09-22-grok-4-7-release-2x-faster-half-price.md]] — 전 세대 모델(Grok 4.7) 출시 노트.

## 한 달 뒤 회고

2027-01-31 즈음: Grok 5 베타의 독립 벤치마크 검증 결과가 나왔는지, 그리고 Claude 증류 논란이 이 모델 개발에 실제로 연루됐는지에 대한 후속 보도를 확인.

---
title: "정답 데이터 500개로 나만의 의사결정 모델 학습시키기 (Gradiated, linden-1) — 출력 토큰 0개짜리 확률 분류기가 OpenRouter 요청의 21%를 차지한다"
source_title: "you probably want to train your own decision model"
source_url: "https://techbytes.app/posts/you-probably-want-to-train-your-own-decision-model/"
source_name: "techbytes.app (WebFetch 직접 접근 실패, WebSearch 경유 교차확인)"
referrer_url: "https://news.hada.io/topic?id=39609"
published_at: "확인 불가"
summarized_at: "2026-12-25"
category: "ai"
tags: ["decision-model", "fine-tuning", "classifier", "small-data", "openrouter", "gradiated", "linden-1"]
---

# 정답 데이터 500개로 나만의 의사결정 모델 학습시키기 (Gradiated, linden-1)

> 출처: [you probably want to train your own decision model](https://techbytes.app/posts/you-probably-want-to-train-your-own-decision-model/) (techbytes.app) · GeekNews 경유(news.hada.io/topic?id=39609) · 정리일 2026-12-25
>
> **출처 한계.** `news.hada.io`와 `techbytes.app` 둘 다 이 세션에서 WebFetch가 egress 차단(ENOTFOUND)으로 막혀 원문을 직접 읽지 못했다. WebSearch 결과가 techbytes.app 본문을 반영한 요약을 돌려줬고, 그 요약과 Slack 봇 발췌가 핵심 수치(500개, 171 토큰 vs 0 토큰, OpenRouter 21%)에서 서로 일치해 큰 줄기는 신뢰할 만하다. 다만 "linden-1이 Jev를 능가한다"는 성능 주장은 Gradiated 자신의 Hacker News 게시물에 근거한 자체 평가이고, OpenRouter 자체 페이지에서 linden-1 리스팅이나 21% 수치의 1차 근거를 찾지 못했다(검색에 걸린 OpenRouter 페이지는 ScaleDown의 `classify-1`이라는 다른 모델이었다). WebFetch로 openrouter.ai 자체도 이 세션에서 접근이 막혀 있었다.

## 한 줄 요약

**콘텐츠 검토·보안 점검·고객 문의 분류처럼 "같은 판단을 대량 반복"하는 업무에는 범용 LLM 대신, 정답 데이터 500개 안팎으로 직접 학습시킨 소형 "의사결정 모델(decision model)"이 더 유리할 수 있다 — Gradiated의 linden-1은 Gemma 4 31B가 171개 토큰을 생성해 답하던 객관식 판단을 ***출력 토큰 0개***로, 선택지별 확률만 반환한다.**

## 핵심 포인트

- **의사결정 모델 = 자유 텍스트 생성이 아니라 확률 반환 분류기** — 주어진 선택지 각각이 정답일 확률만 반환하는 범용 분류기 형태. Slack 발췌에 따르면 ***OpenRouter 전체 요청의 21%***를 이미 차지할 만큼 빠르게 성장했다고 주장된다(위 출처 한계 참고 — 1차 확인은 못 했음).
- **linden-1의 토대** — WebSearch 요약에 따르면 linden-1은 Google Gemma 4 31B를 어댑트한 "KnowLine-31B" 위에서 ***하루(1일)짜리 풀 파인튜닝***으로 만들어졌다. 같은 객관식 질문에 Gemma 4 31B는 171개 토큰을 생성한 반면, linden-1은 ***출력 토큰 0개***로 선택지별 확률을 바로 반환한다.
- **"500개"라는 숫자의 맥락** — 글의 제목과 Slack 발췌는 500개를 기준선으로 제시하지만, WebSearch로 읽은 본문 권고는 다소 결이 다르다: 500~수천 개 수준의 ***작은*** 데이터셋에서는 과적합 위험 때문에 풀 파인튜닝보다 ***frozen base(고정된 기반 모델) + trainable head(학습 가능한 헤드)*** 방식을 권장한다고 한다 — 정작 linden-1 자체는 풀 파인튜닝으로 만들어졌다는 점과는 살짝 긴장 관계에 있다.
- **성능 주장은 자체 평가** — "하루 학습한 linden-1이 Jev를 능가한다"는 주장은 Gradiated가 올린 Hacker News 게시물에 근거하며, 독립적인 제3자 벤치마크는 확인되지 않는다.

## 인상 깊은 문장

> "Our linden-1, after one day of training, outperforms Jev." (Gradiated의 Hacker News 게시물, WebSearch 경유 — 원문 직접 확인은 못 했다.)

## 댓글

**hada 댓글 수 확인 불가**(news.hada.io 접속 차단). Hacker News에 Gradiated 자신의 게시물이 있었다는 것만 교차확인했고, 그 스레드의 반응(동의/반박 비율)은 이번 세션에서 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든에 이미 "decision model" 하나의 장르가 생겼다

[[2026-12-22-cloudflare-clef-2-qwen4-decision-model]]을 비롯해 이 가든에는 Jev·Kev·Jeff·Laya·Strands Decider·Qwen 기반 decision model 등 같은 계열 노트가 2026년 9~12월 내내 반복적으로 쌓였다. linden-1은 그 계열의 최신 사례이되, "범용 오픈 모델을 그대로 쓴다"가 아니라 ***우리 회사만의 500개 라벨로 직접 학습시킨다***는 쪽에 가깝다는 점에서 결이 조금 다르다 — 플랫폼형 decision model(Clef-2 등)과 자체 제작형 decision model(linden-1) 두 갈래로 이 장르가 갈라지고 있다는 신호로 읽힌다.

### 핵심 전이 2 — "소량 데이터로 프런티어/범용 모델을 이긴다"는 같은 패턴의 반복

[[2026-08-02-500-dollar-finetune-beats-frontier-models]]는 17만여 개 검수 에피소드 기반 디지털 트윈으로 GRPO 미세조정한 9B 모델이 프런티어 모델 구성보다 저렴하면서 더 높은 점수를 냈다는 사례였다. 이번 글의 "500개 라벨 → 의사결정 모델"은 규모는 훨씬 작지만 ***"변하지 않는 판단 기준만 가중치에 새기고, 나머지는 범용 모델에 맡기지 않는다"***는 동일한 원칙의 더 가벼운 버전이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음.** 온다 CRS/B2B 호스피탈리티 도메인에는 "같은 판단을 대량 반복"하는 업무가 실제로 많다 — 예약 문의 자동 분류(환불·변경·문의·클레임), 중복/이상 예약 탐지, 채널별 요금 동기화 오류의 심각도 분류 같은 작업이다. 이런 업무에 매번 범용 LLM을 호출해 긴 텍스트를 생성시키는 대신, 과거 처리 이력에서 500건 안팎의 라벨 데이터를 뽑아 "선택지별 확률만 반환하는" 소형 분류기를 직접 학습시키면 지연시간·비용을 크게 줄일 수 있다. 다만 이 글 자체가 권고하듯, 데이터가 작을수록 풀 파인튜닝보다 **frozen base + trainable head** 방식으로 과적합을 피하는 쪽이 더 안전한 출발점이다.

## 연관 자료

- [[2026-12-22-cloudflare-clef-2-qwen4-decision-model]] — 같은 "decision model" 계열, 플랫폼형 공개 모델이라는 다른 갈래.
- [[2026-08-02-500-dollar-finetune-beats-frontier-models]] — "변하지 않는 판단 기준만 가중치에 새긴다"는 같은 원칙의 더 큰 스케일 사례.

## 한 달 뒤 회고

- 2027-01-25 즈음: `techbytes.app`·`openrouter.ai` 접근이 가능해졌다면 OpenRouter 21% 수치와 linden-1 리스팅을 1차 확인하고, CRS 예약 문의 분류 같은 반복 판단 업무에 500건 라벨 기반 소형 분류기 PoC를 실제로 검토했는지 기록.

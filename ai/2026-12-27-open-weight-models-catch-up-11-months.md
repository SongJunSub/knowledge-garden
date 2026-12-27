---
title: "노트북에서 돌아가는 오픈 웨이트 모델, 프런티어를 평균 11.2개월 뒤에 따라잡는다 (Epoch AI, 2차 보도 경유)"
source_title: "What's the best model you can run on a laptop? (laptop-open-models-eci-gap)"
source_url: "https://epoch.ai/data-insights/laptop-open-models-eci-gap"
source_name: "Epoch AI (data insight, 저자 Avery Yen) — 이 세션에서 epoch.ai 직접 접속 차단, 2차 보도로 교차확인"
referrer_url: "https://news.hada.io/topic?id=39748"
published_at: "2026-12-22 (Epoch AI 발행, 2차 보도 기준)"
summarized_at: "2026-12-27"
category: "ai"
tags: ["open-weight", "epoch-ai", "eci", "llm-benchmark", "on-device-inference", "muse-glimmer", "출처한계"]
---

# 노트북에서 돌아가는 오픈 웨이트 모델, 프런티어를 평균 11.2개월 뒤에 따라잡는다

> 출처: [laptop-open-models-eci-gap](https://epoch.ai/data-insights/laptop-open-models-eci-gap) (Epoch AI, 2차 보도 다수 경유, 원문 직접 접속 실패) · GeekNews 경유(news.hada.io/topic?id=39748) · 정리일 2026-12-27

## 한 줄 요약

**Epoch AI가 Epoch Capabilities Index(ECI)로 측정한 결과, 40B 이하(노트북 실행 가능) 오픈 웨이트 모델은 프런티어 폐쇄형 모델의 성능을 평균 11.2개월 늦게 따라잡지만, 이 평균은 능력별로 크게 갈린다. 코딩·과학 추론은 5~7개월 차이인 반면 외부 검색 없는 사실 응답(SimpleQA Verified)은 28.5개월이나 뒤처진다.**

## 핵심 포인트

- Epoch AI는 40B 이하 파라미터(노트북급 실행의 대리 지표)인 오픈 웨이트 모델이 ECI 기준 프런티어 폐쇄형 모델의 점수에 도달하기까지 ***평균 11.2개월***이 걸린다고 측정했다(2024년 1월 이후 데이터 기준).
- 다만 이 격차는 벌어지는 추세다 — 2차 보도에 따르면 같은 측정의 격차가 2024년 1월 6.3개월에서 2026년 12월 16.2개월로 커졌고, "11.2개월"은 그 전체 기간의 평균이지 현재 시점 격차가 아니다.
- 현재 노트북급 선두는 Meta의 Muse Glimmer 1.5(30B, Apache 2.0, 2026-12-18 공개)로 ECI ***156.3점***을 기록해 40B 이하 모델 중 최고점을 세웠다(4비트 양자화판은 154.7점으로 오차범위 내 동일). Slack 발췌의 "Claude Opus 4.6과 Gemini 3.1 Pro에 근접"이라는 표현은 2차 보도에서 독립적으로 재확인하지는 못했다.
- 능력별 격차가 다르다는 점이 핵심이다 — Terminal-Bench 4.1·FrontierCode 2.0·CritPt v2 같은 에이전틱 코딩·STEM 추론 벤치마크에서는 프런티어와 ***5~7개월***밖에 차이가 안 나지만, 외부 검색 없이 암기한 사실로 답해야 하는 SimpleQA Verified에서는 ***28.5개월*** 뒤처진다.
- 사실 응답 격차는 출시 시점보다 파라미터 수와 더 강하게 연결된다 — 2차 보도는 "29개 오픈 모델의 SimpleQA 점수 분산 중 73%를 파라미터 수가 설명하고, 출시일은 거의 설명하지 못한다"고 전한다.
- Epoch은 48GB MacBook Pro(M5 Pro) 한 대에서 Muse Glimmer 1.5·Inkling 2 Mini·Qwen4 35B-A3B 세 모델로 실제 코딩 에이전트 작업(약 1시간 분량)을 외부 API 없이 돌렸고, 2차 보도는 세 모델 모두 256K 토큰 이상의 컨텍스트를 실사용 가능했다고 전한다. 다만 초당 38~157토큰 생성 속도 수치는 Slack 발췌에만 있고 2차 보도 다수에서 독립적으로 재확인하지 못했다.
- 이 추세가 이어지면 Epoch은 2027년 중반(90% 신뢰구간 5~11월)쯤 노트북급 모델이 Claude Fable 5급 능력에 도달할 것으로 전망한다고 2차 보도는 전한다.

## 인상 깊은 문장

(epoch.ai 원문 직접 인용은 접속 차단으로 불가. 2차 보도 종합 인용으로 대체함)

> "Epoch's data insight ... estimates that since January 2024, the most capable open-weight models small enough to fit on a 48GB MacBook Pro took 11.2 months on average to match frontier models' capabilities ... On SimpleQA Verified, a test of factual recall without web access, they trail by 28.5 months." (WebSearch 종합, 2차 보도 요약)

## 댓글

hada.io 댓글 수·HN/Lobsters 큐레이션 여부 모두 미확인(news.hada.io 세션 전체 차단). 출처 한계가 다중이다. Epoch AI 원문도 이 세션에서 네트워크 차단되어 WebFetch로 직접 열지 못했다. 이 노트는 WebSearch가 긁어온 10여 개 2차 보도의 종합으로만 작성됐고, 서로 숫자가 미세하게 엇갈린다("28개월" vs "28.5개월", "11개월" vs "11.2개월" 등). ECI·Terminal-Bench 4.1·FrontierCode 2.0·CritPt v2·SimpleQA Verified 모두 Epoch AI 자체 집계 지수이며, 모델 벤더(Meta 등)의 자체 발표 수치는 아니지만 그 Epoch 지수 자체를 외부 기관이 다시 검증했는지는 확인하지 못했다. "Meta Muse Glimmer 1.5"는 실재 모델로 교차확인됐다(Meta 공식 개발자 페이지·X 공지 확인). 생성 속도(초당 38~157토큰) 수치만 2차 보도에서 재확인하지 못해 Slack 발췌 의존으로 남는다.

## 내 생각 · 적용점

같은 "오픈 웨이트 추격 속도" 주제인데 지수가 다르면 그림이 또 달라진다. [[2026-12-04-open-weight-models-catch-up-speed]]는 Artificial Analysis Progress Index v1로 "2~6개월" 격차를 보고했는데, 이 글은 Epoch ECI로 "평균 11.2개월(현재는 16.2개월)"을 보고한다. 측정 지수·모델 크기 기준(전체 오픈 웨이트 vs 40B 이하로 한정)이 다르면 같은 질문에 대한 답이 2~6개월에서 16개월까지 벌어질 수 있다. 지수 이름과 비교 모집단을 항상 먼저 확인해야 한다는 교훈이 여기서도 재확인된다.

"능력별 격차"가 평균 하나보다 훨씬 유용하다. 코딩·추론(5~7개월)과 사실 암기(28.5개월) 사이의 격차 차이는, "오픈 웨이트가 몇 개월 뒤처진다"는 한 줄 평균보다 실무적으로 중요하다. 이는 [[2026-12-26-open-weight-model-guide-harness-provider-choice]]가 작업 성격별로 모델을 갈라 추천한 것과 같은 결의 결론이다.

이번 Epoch 테스트에 쓰인 "Qwen4 35B-A3B"는 [[2026-12-05-qwen4-35b-a3b-multimodal-moe]]에서 이미 명명 자체를 의심해둔 모델명이다. 두 독립 출처가 같은 이름을 쓰는 걸 보면 실제로 존재할 가능성이 높아졌지만, 여전히 Qwen 공식 채널에서 직접 확인한 적은 없다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 제한적이지만 구체적 참고점은 있다. 온다가 망분리·온프레미스 환경의 CRS 모듈에 LLM을 붙여야 한다면, 이 글의 "48GB 메모리 노트북 한 대로 25만 토큰 이상 컨텍스트와 외부 API 없는 코딩 에이전트"라는 실측은 "소형 서버 한 대로 자체 호스팅 추론이 실무적으로 가능한 수준에 와 있다"는 참고 사례가 된다. 다만 CRS 도메인 지식(호텔 요금 규정, 과거 예약 이력 등)에 대한 "사실 응답"이 필요한 용도라면, 이 글의 사실 암기 격차(28.5개월)가 경고 신호다 — 오픈 웨이트 소형 모델에 도메인 사실을 외부 검색 없이 암기시켜 답하게 하는 설계는 피하고, RAG처럼 외부 검색·DB 조회를 붙이는 구조로 가야 한다는 원칙만 남긴다.

## 연관 자료

- [[2026-12-04-open-weight-models-catch-up-speed]] — 같은 주제를 다른 지수(Artificial Analysis Progress Index v1)로 측정해 다른 숫자(2~6개월)를 내놓은 선행 노트.
- [[2026-12-26-open-weight-model-guide-harness-provider-choice]] — "작업 성격별로 모델을 갈라 써야 한다"는 결론이 이 글의 능력별 격차 차이와 같은 방향.
- [[2026-12-05-qwen4-35b-a3b-multimodal-moe]] — 이 글의 테스트에 쓰인 "Qwen4 35B-A3B"의 명명 자체를 먼저 의심해둔 노트.
- [[2026-12-25-jensen-huang-nvidia-frontier-ai-model-company]] — 프런티어 대 범용/특화 전략 논의와 맞닿는, 같은 주간에 정리한 오픈 웨이트·프런티어 격차 맥락.

## 한 달 뒤 회고

2027-01-27 즈음: epoch.ai 도메인 접속이 풀렸다면 원문을 직접 열어 11.2개월·28.5개월·초당 38~157토큰 수치를 1차 소스로 재확인한다. Epoch의 "2027년 중반 Claude Fable 5급 도달" 전망이 실제로 진행되는지, Meta Muse Glimmer 1.5 이후 더 강한 40B 이하 모델이 나왔는지도 점검한다.

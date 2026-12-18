---
title: "Amazon Chronos-3 (Amazon Science, GitHub 공식 확인), 103개 분위수로 불확실성을 내놓던 모델에 자연어로 적은 미래 사건을 직접 섞어 넣다"
source_title: "chronos-forecasting (Chronos-3)"
source_url: "https://github.com/amazon-science/chronos-forecasting"
source_name: "Amazon Science (GitHub 저장소, README 직접 확인)"
referrer_url: "https://news.hada.io/topic?id=39197"
published_at: "2026-12-06"
summarized_at: "2026-12-18"
category: "ai"
tags: ["chronos-3", "time-series", "forecasting", "foundation-model", "amazon", "claude", "text-conditioning"]
---

# Amazon Chronos-3 (Amazon Science, GitHub 공식 확인), 103개 분위수로 불확실성을 내놓던 모델에 자연어로 적은 미래 사건을 직접 섞어 넣다

> 출처: [chronos-forecasting (GitHub)](https://github.com/amazon-science/chronos-forecasting) (Amazon Science) · GeekNews 토픽 [id=39197](https://news.hada.io/topic?id=39197) 경유 · 정리일 2026-12-18
>
> **출처 한계**: 이 세션에서 `news.hada.io`는 접속이 막혀(ENOTFOUND) 원문과 hada 댓글을 직접 읽지 못했다. 다만 `github.com`은 열람 가능해 Amazon Science의 공식 저장소 README를 직접 읽고 모델 크기, 라이선스, 자연어 조건화 파이프라인을 1차 확인했다. hada 댓글 수와 HN/Lobsters 큐레이션 여부는 끝내 확인하지 못했다.

## 한 줄 요약

**Amazon이 공개한 시계열 파운데이션 모델 Chronos-3는 25M부터 1.5B까지 다섯 크기로 제로샷 예측을 하며, 숫자 데이터만으로는 알 수 없는 예정된 사건(장애 복구, 공사, 프로모션)을 자연어 메모로 적으면 Amazon Bedrock의 Claude가 이를 모델이 읽는 진술문으로 변환해 예측에 반영한다.**

## 핵심 포인트

- **다섯 가지 크기** — tiny(25M, 49.5MB, CPU·엣지용)부터 large(1.5B, 3.02GB, GPU 필요·최고 정확도)까지, 코어 수·GPU 유무에 따라 고를 수 있게 나뉘어 있다.
- **103개 분위수 출력** — 0.001부터 0.999까지 ***103개 분위수***로 확률적 예측을 내놓는다. 단일 예측값이 아니라 분포 전체를 출력하는 설계다.
- **최대 32K 스텝 컨텍스트**, 단변량·다변량·공변량 기반 예측을 모두 지원한다.
- **텍스트 조건화는 2단계 파이프라인** — 사용자가 적은 자연어 이벤트 설명을 ***Amazon Bedrock의 Claude***가 모델이 이해하는 진술문으로 먼저 변환하고, 그다음 `predict_df`가 이 진술문을 반영해 예측한다. (예시: 장애조치로 다른 리전에 몰렸던 트래픽이 특정 시점에 복귀할 때의 CPU 수요 예측.)
- **텍스트는 보조 신호라는 자기 진술** — README는 "텍스트 없이도 매우 정확하다"고 직접 밝혀, 텍스트 조건화를 핵심 기능이 아니라 부가 기능으로 포지셔닝한다.
- **벤치마크 자체 주장** — fev-bench, GIFT-Eval, TIME에서 최고 수준이라고 적혀 있으나 전부 벤더 자체 발표이며 제3자 검증은 확인하지 못했다.
- **라이선스 표기 불일치** — About 섹션·배지 링크는 Apache-2.0을 가리키지만 배지의 대체 텍스트에는 MIT로 적혀 있다. README 자체가 "정확한 조건은 LICENSE 파일을 확인하라"고 명시할 만큼 표기가 엇갈린다.

## 인상 깊은 문장

> "Chronos-3 is highly accurate even without it" — 텍스트 조건화 없이도 매우 정확하다는 README의 자체 진술.

## 댓글

GeekNews 댓글 수와 HN/Lobsters 큐레이션 여부는 `news.hada.io` 접속 차단으로 확인하지 못했다. 다만 GitHub 저장소 자체는 star 6.6k, fork 805개, watcher 48명으로 공개 당일 기준 활발히 참조되고 있어 모델 공개 자체의 신뢰도는 벤치마크 수치와 별개로 높다고 볼 수 있다.

## 내 생각 · 적용점

### 핵심 전이 1 — Timestral과 Chronos-3, 불확실성을 다루는 두 경쟁 전략

[[2026-10-20-timestral-mistral-time-series-foundation-model]]에서 정리한 Mistral의 Timestral은 5M~209M 네 크기로 21개 분위수를 내놓았고, 오늘의 Chronos-3는 25M~1.5B 다섯 크기로 103개 분위수를 내놓는다. 두 모델 모두 "불확실성을 숫자 하나로 뭉개지 않는다"는 같은 원칙에서 출발했지만, Chronos-3는 한 걸음 더 나아가 "애초에 숫자로 담기 힘든 불확실성(아직 일어나지 않은 사건)"을 자연어로 직접 주입하는 경로를 열었다. 같은 문제를 두 벤더가 "더 잘게 쪼갠 분포"와 "서술적 조건화"라는 다른 축으로 풀고 있는 셈이라, 두 글을 나란히 읽으면 시계열 예측 경쟁 구도가 더 또렷해진다.

### 핵심 전이 2 — LLM을 "해석 레이어"로 쓰는 패턴, 클로드 활용 설계에도 그대로 적용 가능

README가 명시한 파이프라인("자연어 이벤트 → Claude가 모델이 읽는 진술문으로 변환 → 숫자 모델이 예측")은 LLM을 최종 산출물이 아니라 중간 변환기로 좁혀 쓰는 전형적인 패턴이다. [[2026-12-17-whynot-media-webtoon-image-to-video-bedrock]]에서 본 "AI는 최종 산출물이 아니라 싸게 비교할 수 있는 중간 산출물을 만드는 역할"과 같은 계열로, LLM의 역할을 생성이 아니라 형식 변환·정규화로 한정하면 환각 리스크를 줄이면서 실용적 가치를 얻는다는 원칙이 여기서도 반복된다. 비정형 자연어 입력을 구조화된 하위 시스템 입력으로 바꾸는 전처리기로 클로드를 쓰는 설계는, 내가 업무 자동화를 설계할 때 바로 가져다 쓸 수 있는 패턴이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음(구체적)**: CRS 수요예측에서 "다음 달 15일부터 인근 대형 컨벤션으로 특정 구역 예약이 몰릴 것"이나 "보일러 공사로 3개 층 열흘간 판매 중단" 같은, 과거 데이터만으로는 읽을 수 없는 예정된 이벤트를 운영자가 자연어 메모로 남기면 수요예측에 바로 반영되는 구조는 지금의 운영 관행(스프레드시트·구두 전달)보다 분명히 발전된 형태다. [[2026-08-25-amazon-connect-decisions-agentic-demand-forecasting]]의 ADI·CV² 기반 패턴별 모델 자동선택과 결합하면 "패턴 진단 + 이벤트 조건화"를 함께 갖춘 수요예측 파이프라인을 그릴 수 있다. 다만 실제 Bedrock Claude 연동 비용과 정확도 실측은 별도 검증 과제로 남는다.

## 연관 자료

- [[2026-10-20-timestral-mistral-time-series-foundation-model]] — 경쟁 벤더의 불확실성 수치화 접근(분위수 21개 vs 103개)
- [[2026-08-25-amazon-connect-decisions-agentic-demand-forecasting]] — 같은 Amazon 생태계의 수요 패턴 진단 + 모델 자동선택 오케스트레이션
- [[2026-11-12-diningbrands-sagemaker-canvas-forecasting]] — Amazon 수요예측 제품군의 노코드 축

## 한 달 뒤 회고

*(2027-01-18 즈음 — Chronos-3의 Bedrock Claude 연동 실제 비용·지연시간을 확인했는지, CRS 수요예측 PoC에 이벤트 조건화를 실험해봤는지, 라이선스 배지 불일치가 README에서 정정됐는지 점검.)*

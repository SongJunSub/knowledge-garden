---
title: "Gemini Decision 2 - 멀티모달 판단 정확도 높이고 응답 시간을 단축한 의사결정 모델 (Google 공식 확인) — 전작보다 캘리브레이션은 오히려 나빠졌다, '더 많이 맞히는 것'과 '더 믿을 만한 것'은 다른 축이다"
source_title: "Gemini Decision 2: A frontier decision model"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
source_name: "Google (blog.google), Artificial Analysis Decision Index 교차확인"
referrer_url: "https://news.hada.io/topic?id=39091"
published_at: "2026-12-15"
summarized_at: "2026-12-17"
category: "ai"
tags: ["gemini-decision-2", "decision-model", "llm-judge", "multimodal", "calibration", "batch-evaluation"]
---

# Gemini Decision 2 - 멀티모달 판단 정확도 높이고 응답 시간을 단축한 의사결정 모델

> 출처: [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) (Google), [Artificial Analysis Decision Index](https://artificialanalysis.ai/decision-models/gemini-decision-2) 교차확인 · 정리일 2026-12-17
>
> **출처 한계**: `blog.google`·`artificialanalysis.ai` 모두 이 세션에서 WebFetch ENOTFOUND로 직접 열람은 못 했지만, WebSearch로 양쪽 소스의 핵심 수치(점수 79, 지연시간, 가격)가 서로 일치하는 것을 확인했다. news.hada.io 댓글 수는 확인하지 못함.

## 한 줄 요약

**Google이 2026년 12월 15일 공개한 Gemini Decision 2는 생성형 모델처럼 텍스트를 순차 생성하지 않고 예/아니요·객관식·등급 질문에 대한 선택지별 확률을 직접 반환하는 "판단 전용" 모델로, Artificial Analysis Decision Index에서 전작(Decision 1, 66점) 대비 13점 오른 79점으로 공동 1위를 기록하고 종단 지연시간 120~170ms를 유지했다 — 다만 제3자 평가(Artificial Analysis)는 "더 많은 문항을 맞히지만 그만큼 추측도 늘었다"는 캘리브레이션 저하를 지적한다.**

## 핵심 포인트

- **생성이 아니라 채점** — 텍스트·이미지·오디오·동영상·PDF를 하나의 입력으로 받아, 예/아니요·객관식·등급 평가 등 **고정된 질문에 대한 선택지별 확률/점수를 한 번의 순전파로 직접 반환**한다. 텍스트 생성, thinking 출력, 함수 호출, 캐싱, Batch API를 지원하지 않는다 — 판단 전용으로 설계를 좁힌 결과다.
- **최대 256K 토큰 입력** — 계약서나 대화 기록처럼 긴 문서에 여러 평가 기준을 동시에 적용할 수 있다.
- **벤치마크: 79점 공동 1위, 그러나 비용은 가장 싸지 않다** — Artificial Analysis Decision Index에서 전작(66점)보다 13점 오른 79점으로 Fastino의 GLiDE v1.3과 공동 1위를 기록했다. 다만 벤치마크 100만 작업당 비용은 Decision 2가 341달러로, GLiDE v1.3(142달러)보다 비싸다 — "가장 정확"하지만 "가장 저렴"하지는 않다.
- **속도·가격은 전작과 거의 동일** — 종단 간 API 지연시간 120~170ms, 입력 토큰당 $0.10/1M(출력 토큰 과금 없음)로 전작과 같은 가격을 유지했다.
- **캘리브레이션은 오히려 후퇴** — AA-Omniscience-Decision 테스트에서 Decision 2는 전작보다 더 많은 질문에 정답을 맞히지만, **동시에 추측(guess)할 가능성도 더 높아졌다고 Artificial Analysis가 지적**한다. 정확도 상승과 신뢰도 상승이 함께 가지 않았다는 뜻이다.
- **이미 실사용 규모** — Google은 API를 통해 팀들이 이미 300억 건 이상의 판단을 채점했다고 밝혔다(runtimewire.com 교차확인). Gemini Decisions API로 Google AI Studio 무료 프로토타이핑 티어 제공, Gemini for business에서는 공개 프리뷰 상태다.

## 인상 깊은 문장

> "Decision 2 answers more questions correctly than its predecessor, but [Artificial Analysis] also finds it more likely to guess." (Artificial Analysis 평가 — Decision 2는 전작보다 더 많은 질문에 정답을 맞히지만, 그만큼 추측할 가능성도 더 높아졌다.)

## 댓글

**댓글 수 미확인**(news.hada.io 접속 차단). 다만 이 글은 Google 공식 발표와 독립 평가기관(Artificial Analysis)의 수치가 서로 일치해 신뢰도가 상대적으로 높다. 다만 Google이 강조하는 "79점 공동 1위"와 Artificial Analysis가 덧붙인 "캘리브레이션 저하"라는 두 메시지의 **강조점이 다르다** — 벤더 발표는 좋은 수치만 전면에 내세우는 경향을 다시 확인할 수 있는 사례다.

## 내 생각 · 적용점

### 핵심 전이 1 — "판단 전용 모델" 계보의 세 번째 메이저 벤더 신버전

이 가든은 이미 [[2026-11-12-gemini-decision-1-batch-judge-api]](전작 Decision 1), [[2026-10-11-microsoft-decision-1-decision-model]](Microsoft), [[2026-11-11-amazon-sonnet-strands-decider-cost]](Amazon Strands Decider), [[2026-11-06-kakao-kanana-2-v-decide-decision-model]](카카오 Kanana-2-v-decide)까지 "생성 대신 판단만 반환해 속도·비용을 줄이는" 소형/전용 모델 계보를 추적해왔다. Decision 2는 이 계보에서 **빅테크가 같은 제품 라인을 벌써 2세대째 반복 출시**하는 첫 사례로, "판단 전용 모델"이 일회성 실험이 아니라 지속 투자되는 제품 카테고리로 굳어지고 있음을 보여준다.

### 핵심 전이 2 — "정확도"와 "신뢰도"는 같이 안 간다는 반복되는 경고

[[2026-11-12-gemini-decision-1-batch-judge-api]]에서 이미 "0~1 신뢰도는 측정값이 아니라 생성값"이라는 비판을 인용한 바 있는데, 이번 Decision 2의 "더 맞히지만 더 추측한다"는 Artificial Analysis 평가는 **같은 경고의 2세대 재확인**이다. 판단 모델을 자동화 파이프라인(사람 검토 생략 기준)에 쓸 때, 벤더가 공개한 정확도 점수만 보고 신뢰도 임계값을 설정하면 위험하다 — 자체 캘리브레이션 검증 없이는 "이 점수 이상이면 자동 승인"이라는 규칙 자체가 전작보다 더 위태로워졌을 수 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(구체적)**: Gemini Decision 2 같은 "판단 전용 모델"은 CRS/고객지원의 품질 평가 자동화에 직접적인 후보다 — 콜/채팅 로그를 "고객 불만 응대가 매뉴얼을 따랐는가(예/아니요)", "응대 톤이 적절했는가(등급)" 같은 **고정된 평가 기준 수백 개를 한 요청으로 동시에 채점**하는 용도에 맞는다. 다만 이 글의 핵심 경고를 그대로 가져와야 한다 — 벤더가 공개한 정확도 점수를 그대로 믿고 "자동 승인/반려" 임계값을 정하면 안 되고, 온다 자체 데이터로 캘리브레이션(이 점수가 실제로 얼마나 믿을 만한지)을 먼저 검증한 뒤, 모호한 사례(신뢰도 낮은 구간)는 반드시 사람 검토로 넘기는 구조를 설계해야 한다.

## 연관 자료

- [[2026-11-12-gemini-decision-1-batch-judge-api]] — *전작(Decision 1), 같은 제품 라인의 직전 세대*
- [[2026-10-11-microsoft-decision-1-decision-model]] — *같은 "판단 전용 모델" 계보의 Microsoft 버전*
- [[2026-11-11-amazon-sonnet-strands-decider-cost]] — *같은 계보의 Amazon 버전*
- [[2026-11-06-kakao-kanana-2-v-decide-decision-model]] — *같은 계보의 국내(카카오) 버전*
- [[2026-10-23-llm-confidence-score-unreliable]] — *"신뢰도 점수는 측정값이 아니라 생성값" — 이 글의 캘리브레이션 저하 문제의 이론적 배경*

## 한 달 뒤 회고

*(2027-01-17 즈음 — Gemini Decisions API를 온다 CRS 고객지원 로그 평가 파이프라인에 실제로 파일럿해봤는지, 자체 캘리브레이션 검증 없이 벤더 점수만 믿고 자동화 임계값을 정하지 않았는지 기록.)*

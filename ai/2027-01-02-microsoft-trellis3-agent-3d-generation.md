---
title: "마이크로소프트 TRELLIS.3 — AI 에이전트가 3D 모델을 만들고 스스로 다시 조각하는 통합 생성 모델(공식 프로젝트 페이지 접속 차단, WebSearch 교차확인)"
source_title: "TRELLIS.3: A Unified 3D Generation Model for the Agent Era"
source_url: "https://microsoft.github.io/TRELLIS.3/"
source_name: "GeekNews(id=40153) 경유"
referrer_url: "https://news.hada.io/topic?id=40153"
published_at: "확인 불가"
summarized_at: "2027-01-02"
category: "ai"
tags: ["microsoft", "3d-generation", "ai-agent", "trellis", "원문접속제한"]
---

# 마이크로소프트 TRELLIS.3 — AI 에이전트가 3D 모델을 만들고 스스로 다시 조각하는 통합 생성 모델

> 출처: [TRELLIS.3: A Unified 3D Generation Model for the Agent Era](https://microsoft.github.io/TRELLIS.3/) (Microsoft · GeekNews 경유 news.hada.io/topic?id=40153) · 정리일 2027-01-02
>
> **출처 한계**: 공식 프로젝트 페이지(`microsoft.github.io`)가 이 세션 egress 정책상 ENOTFOUND로 접속 불가. WebSearch 요약으로 프로젝트의 개괄(VAE 없이 명시적 지오메트리에서 동작하는 3D flow-matching 모델, 추론 시점에 연산을 체인으로 엮어 워크플로를 구성한다는 설계)은 확인했지만, Slack 발췌가 구체적으로 언급한 "불상 손가락이 붙은 걸 발견하고 해당 영역만 재조각" 예시는 WebSearch 요약에서 찾지 못했다 — 대신 "부서진 손잡이를 여러 각도에서 재생성하고 남은 틈을 다음 패스에서 목표로 삼는" 예시가 확인됐다. 두 사례가 같은 반복 보정 루프를 가리키는 것으로 보이나, 손가락 예시 자체는 1차 확인이 아니다. 댓글 수(hada)도 확인 불가.

## 한 줄 요약

**TRELLIS.3는 3D 모델의 생성·세부 묘사·부분 편집·부품 분리·장면 확장을 하나의 모델로 처리하며, AI 에이전트가 결과물을 스스로 검사하고 문제 영역만 다시 생성하는 반복 보정 루프를 핵심으로 내세운 통합 3D 생성 모델이다.**

## 핵심 포인트

- 생성부터 세부 묘사, 부분 편집, 부품 분리, 장면 확장까지 ***하나의 모델***로 처리한다는 것이 기존 3D 생성 모델 대비 핵심 차별점이다.
- 공식 예시 중 하나는 결과물에 남은 결함(부서진 손잡이 등)을 에이전트가 여러 각도에서 다시 보고, ***남은 틈만 targeted하게 재생성***하는 다음 패스를 거친다 — "만들고 끝"이 아니라 "만들고 검사하고 고치는" 루프.
- 시장(marketplace) 생성 예시에서는 도로가 자연스럽게 이어지도록 ***여러 구역을 한꺼번에 생성한 뒤*** 개별 상점 외관만 따로 정교화하는 2단계 접근을 쓴다 — 전체 일관성과 부분 디테일을 분리해서 푼다.
- 최대 8장의 참고 이미지(정면·측면·확대)를 조합해 텍스트 프롬프트와 함께 입력받는다.
- 원조 TRELLIS(2025 CVPR, 최대 20억 파라미터, 50만 개 객체로 학습된 rectified-flow transformer)의 후속작으로, "에이전트 시대"를 명시적으로 타깃한 버전이라는 포지셔닝이다.

## 인상 깊은 문장

> "A Unified 3D Generation Model for the Agent Era" (공식 프로젝트 페이지 부제)

## 댓글

`news.hada.io` 접속 차단으로 댓글 수·반응 확인 불가. **정직하게 밝혀야 할 한계**: Slack 발췌의 "손가락 재조각" 구체 사례는 이번 조사에서 1차 확인하지 못했다 — 부서진 손잡이 재생성 예시와 같은 범주(반복 보정 루프)로 보이지만 동일 사례인지는 불명확하다. 벤치마크나 정량 평가 수치도 이번 WebSearch 요약에는 없었다.

## 내 생각 · 적용점

이 가든에는 "사진 한 장 → 3D" 계열 모델이 최근 몰려 쌓이고 있다([[2026-12-26-dust-9b-image-to-3d-code-generation]], [[2026-12-26-google-gnm-3d-human-model-open-source]], [[2026-12-29-apple-flito-1-step-image-to-3d]], [[2026-12-31-comfy-tatami-image-to-pbr-material]]) — TRELLIS.3는 그 축과 다르게 "생성 품질"보다 ***에이전트가 스스로 결과를 검사·수정하는 루프***를 전면에 내세운다는 점에서, [[2026-12-17-sculta-3d-modeling-engine-for-ai-agents]](에이전트가 쓰기 쉬운 3D 엔진이라는 같은 문제의식)와 더 직접적으로 연결된다. 둘 다 "사람이 완성본을 만든다"가 아니라 "에이전트가 반복적으로 자가 검증하며 완성도를 높인다"는 같은 설계 철학을 공유한다 — 이건 3D 생성에 국한되지 않고, 코드 작성 에이전트가 테스트를 돌려 스스로 고치는 패턴과도 같은 계열이다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). 호텔 객실·시설의 3D 투어/VR 콘텐츠 제작에 이런 "생성 후 자가검증" 파이프라인을 적용하면, 사람이 매번 렌더링 결과를 눈으로 검수하는 대신 에이전트가 1차로 결함(가구가 벽을 뚫고 나온다든지)을 스스로 찾아 재생성하는 공정을 구성할 수 있다. 다만 CRS/PMS 코어 로직과는 접점이 없고, 콘텐츠 제작 보조 도구로서의 참고일 뿐이다.

## 연관 자료

- [[2026-12-17-sculta-3d-modeling-engine-for-ai-agents]] — "에이전트가 쓰기 좋은 3D 도구"라는 같은 문제의식, TRELLIS.3는 모델 자체가 반복 보정 루프를 내장.
- [[2026-12-31-comfy-tatami-image-to-pbr-material]], [[2026-12-26-dust-9b-image-to-3d-code-generation]], [[2026-12-26-google-gnm-3d-human-model-open-source]] — 같은 시기에 쏟아진 "사진/텍스트 → 3D" 계열, TRELLIS.3는 에이전트 자가검증이라는 차별점.

## 한 달 뒤 회고

2027-02-02 즈음: `microsoft.github.io` 접속이 가능해지면 손가락 재조각 예시의 실제 여부와 벤치마크 수치를 1차 확인해 보강한다.

---
title: "AWS 환경에서 Physical AI 모델 구축하기 (2) 모델 학습 (AWS 공식 기술 블로그) — 정책은 모방 학습과 강화학습, 두 엔진으로 돈다"
source_title: "AWS 환경에서 Physical AI 모델 구축하기 – (2) 모델 학습"
source_url: "https://aws.amazon.com/ko/blogs/tech/physical-ai-model-training/"
source_name: "AWS 공식 기술 블로그"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가 (원문 접근 차단)"
summarized_at: "2026-12-06"
category: "ai"
tags: ["aws", "physical-ai", "robotics", "imitation-learning", "reinforcement-learning", "출처한계"]
---
# AWS 환경에서 Physical AI 모델 구축하기 (2) 모델 학습 (AWS 공식 기술 블로그)
> 출처: [AWS 환경에서 Physical AI 모델 구축하기 – (2) 모델 학습](https://aws.amazon.com/ko/blogs/tech/physical-ai-model-training/) (AWS 공식 기술 블로그) · Slack #개발-뉴스-dev-news 경유 · 정리일 2026-12-06

## 한 줄 요약

**Physical AI 모델의 정책(policy)은 로봇의 상태와 언어 지시를 입력받아 물리적 액션을 출력하는 핵심부이며, 사람의 시연을 베끼는 모방 학습과 보상으로 스스로 개선하는 강화학습을 결합해 최적화하되, 로봇 파운데이션 모델을 먼저 사전 학습한 뒤 특정 태스크로 미세 조정하는 2단계 레시피가 효율의 핵심이라고 전한다.**

## 핵심 포인트

- **정책 = 상태 + 언어 지시 → 액션**: Physical AI 모델의 정책은 로봇의 현재 상태와 자연어 지시를 함께 입력받아 물리적 액션을 생성하는, 전체 파이프라인의 핵심 요소로 소개됨
- **모방 학습 + 강화학습의 이중 엔진**: 사람의 시연 데이터를 그대로 따라 배우는 모방 학습과, 보상 신호로 스스로 개선하는 강화학습을 함께 써서 정책을 최적화함 — 이는 시리즈 전체([[2026-11-26-aws-physical-ai-toolchain-intro]]가 소개한 AWS Physical AI Toolchain)의 "학습" 단계에 해당하는 것으로 보임
- **사전 학습 → 미세 조정의 2단계 레시피**: 로봇 파운데이션 모델을 먼저 범용으로 사전 학습한 뒤, 특정 태스크에 맞춰 미세 조정하는 방식이 효율적인 학습을 지원한다고 전함(이 지점에서 Slack 발췌가 끊겨, 구체적으로 어떤 알고리즘·시뮬레이터·벤치마크 수치를 쓰는지는 확인하지 못함)

## 인상 깊은 문장

> "로봇 파운데이션 모델을 사전 학습한 뒤 특정 태스크에 맞춰 미세 조정하는 방식이 효율적인 학습을 지원…" (Slack 발췌 요약)

## 댓글

AWS 공식 블로그라 원문 코멘트 체계가 없다. **출처 한계**: 이 세션 네트워크 정책상 `aws.amazon.com`이 WebFetch로 ENOTFOUND 차단되어 원문을 직접 열람하지 못했다. WebSearch로 "AWS 환경에서 Physical AI 모델 구축하기" 시리즈 자체는 확인됐고(1부-데이터, 2부-학습, 3부-시뮬레이션, 4부-에이전트 오케스트레이션으로 구성된 4부작으로 보임), 검색 결과에는 1부(데이터) 글만 걸렸을 뿐 이 글(2부-학습) 본문은 교차확인하지 못했다. 1부 노트가 아직 이 가든에 없어 시리즈 전체 연결은 미완성 상태다.

## 내 생각 · 적용점

- **전이 1 — 이 글은 Physical AI Toolchain의 추상적 5단계를 구체 레시피로 메운다**: [[2026-11-26-aws-physical-ai-toolchain-intro]]가 "URDF·teleoperation 데이터·작업 정의만 가져오면 인프라가 나머지를 처리한다"고 설명한 5단계 레퍼런스 아키텍처 중, "학습" 단계가 정확히 이 글의 모방 학습+강화학습 조합이다. 레퍼런스 아키텍처 소개 글과 시리즈 세부 글이 같은 AWS 전략(Physical AI 인프라의 단계별 세분화 공개)을 양쪽에서 채우고 있다.
- **전이 2 — "시연을 베끼고 보상으로 다듬는다"는 구조는 [[2026-09-03-physical-intelligence-generalist-robots-youtube]]의 범용 가치 함수 접근과 같은 축**: 그 노트가 "강화학습과 범용 가치 함수로 물리 세계의 오류 허용 범위를 좁힌다"고 짚었는데, 이 AWS 글의 모방 학습(사람 시연 모사)은 그 오류 허용 범위를 처음부터 좁게 잡아주는 사전 단계 역할을 한다 — 두 글을 합치면 "모방 학습으로 안전한 초기값을 잡고, 강화학습으로 미세 개선한다"는 업계 공통 패턴이 보인다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 물리 로봇의 모션 정책 학습은 온다의 B2B 호스피탈리티/CRS 도메인과 직접 접점이 없다. 다만 "범용 파운데이션 모델을 먼저 사전 학습하고 고객사별 태스크로 미세 조정한다"는 2단계 레시피 자체는, CRS에서도 범용 LLM을 고객사 PMS/요금 규칙 데이터로 가볍게 파인튜닝하거나 RAG로 특화하는 방식과 구조적으로 닮아 있어 원칙만 참고할 만하다.

## 연관 자료

- [[2026-11-26-aws-physical-ai-toolchain-intro]] — 이 글이 속한 AWS Physical AI 레퍼런스 아키텍처 전체 소개
- [[2026-09-29-aws-sagemaker-greengrass-physical-ai-pipeline]] — 같은 AWS Physical AI 학습 파이프라인을 다룬 또 다른 사례(SageMaker+Greengrass)
- [[2026-09-03-physical-intelligence-generalist-robots-youtube]] — 모방 학습·강화학습 조합의 결과물(범용 가치 함수)을 다룬 노트

## 한 달 뒤 회고

2027-01-06 즈음 — 이 시리즈의 1부(데이터)·3부(시뮬레이션)·4부(에이전트 오케스트레이션) 글도 공개·정리됐는지 확인하고, 이 가든에 시리즈 전체를 연결한다.

---
title: "신경망 없이 ImageNet에서 AlexNet을 이긴 코드 (Jiayi Weng, Astra 6.3 코딩 에이전트, WebSearch 교차확인)"
source_title: "Beating Neural Nets with Code"
source_url: "확인 불가 (원문 블로그 직접 접속 불가, 복수 2차 보도로 핵심 수치 교차확인)"
source_name: "Jiayi Weng 개인 블로그 (2차 보도 경유: alphasignal.ai, qbitai.com 등)"
referrer_url: "https://news.hada.io/topic?id=40015"
published_at: "2026-12-27"
summarized_at: "2026-12-31"
category: "ai"
tags: ["heuristic-learning", "coding-agent", "imagenet", "bitter-lesson", "교차확인"]
---

# 신경망 없이 ImageNet에서 AlexNet을 이긴 코드

> 출처: 원문(Jiayi Weng, "Beating Neural Nets with Code") 직접 접속 불가, WebSearch로 alphasignal.ai·qbitai.com 등 복수 2차 보도 교차확인 · 정리일 2026-12-31
>
> **출처 한계**: 원문 블로그·`news.hada.io` 모두 egress 차단. 다만 핵심 수치(정확도, 비교 기준)는 여러 독립 매체가 일치해 신뢰도가 높다.

## 한 줄 요약

**코딩 에이전트 Astra 6.3이 작성한, 신경망도 경사하강법도 없는 순수 코드(Fisher 벡터+릿지 회귀) 기반 분류기가 ImageNet-1K에서 66.0% top-1 정확도로 AlexNet(56.5%)을 앞섰다 — 단, 이 코드를 "짜는" 과정 자체엔 신경망(Astra)이 깊이 관여했다는 중요한 단서가 붙는다.**

## 핵심 포인트

- ***휴리스틱 학습(Heuristic Learning, HL)***: 신경망 가중치를 갱신하는 대신, 실행 결과를 보고 코드 자체를 반복 수정하는 방식(Slack 발췌, WebSearch 교차확인).
- 사용한 기법은 2012년 ImageNet 대회 준우승팀(ISI)도 썼던 ***Fisher 벡터***에 ***릿지 회귀***를 결합 — 완전히 새로운 알고리즘이 아니라 오래된 기법의 재발견에 가깝다(WebSearch 교차확인).
- ***66.0%(AlexNet 56.5% 상회, ResNet-18 69.8%엔 못 미침)***, 추론 속도는 ResNet-18과 비슷하다는 수치는 복수 매체 일치.
- **핵심 단서**: "신경망 없이"는 ***배포된 프로그램***이 신경망을 호출하지 않는다는 뜻이지, 그 프로그램을 생성한 ***Astra 자체가 신경망 모델***이라는 사실은 바뀌지 않는다 — 신경망이 "학습 단계"에서 "코드 작성 단계"로 옮겨갔을 뿐이라는 게 더 정확한 서술(WebSearch 교차확인).
- 다른 시각 인식 과제 4개(예: Fashion-MNIST 93.61% vs CNN 94.77%)에서는 모두 CNN에 소폭 뒤졌다는 한계도 함께 확인.
- 저자 본인이 ***"이전엔 에이전트가 ImageNet을 이런 식으로 풀 수 있다고 생각하지 못했다"***고 밝혔다는 점에서, 이 결과 자체가 매우 최근(2026-12-27 전후)의 단일 저자 글이며 동료 심사를 거치지 않았다.

## 인상 깊은 문장

> "신경망이 소리를 생성하는 게 아니라, 코드가 반복해서 스스로를 고친다." (WebSearch 재구성, "Heuristic Learning" 개념 설명)

## 댓글

`news.hada.io` 전면 차단으로 hada 댓글 확인 불가. 중국어권 매체(qbitai.com, sina.cn)와 영어권 매체(alphasignal.ai)가 독립적으로 같은 수치를 재인용하고 있어, 핵심 결과 자체는 날조가 아니라고 판단했다. 다만 단일 저자의 블로그 글이 유일한 1차 출처이며 동료 심사 전 단계라는 한계는 명확히 남는다.

## 내 생각 · 적용점

이 결과는 "The Bitter Lesson"(계산량을 늘리고 사람이 설계한 휴리스틱을 걷어내는 쪽이 결국 이긴다)의 통념을 정면으로 비트는 것처럼 보이지만, 자세히 보면 정반대다 — [[2026-12-24-bitter-lesson-continues-freehand-harness]]가 다루는 "Bitter Lesson"의 핵심은 사람이 수작업으로 설계한 특징(hand-crafted heuristic)보다 학습 기반 방법이 이긴다는 것인데, 여기서도 "코드"가 이긴 게 아니라 "신경망(Astra)이 만들어낸 Fisher 벡터+릿지 회귀 코드"가 이긴 것이다. 즉 신경망의 역할이 "직접 추론"에서 "추론 코드의 생성"으로 옮겨간 것뿐, Bitter Lesson의 전제(계산과 학습이 결국 이긴다)는 오히려 더 강화된 셈이다. 다른 시각 과제 4개에서 CNN에 소폭 뒤졌다는 사실도, "이 방법이 신경망을 완전히 대체한다"가 아니라 "ImageNet이라는 특정 벤치마크에서 우연히 유리한 특징 공학이 재발견됐다"는 해석에 더 부합한다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 컴퓨터 비전 벤치마크 연구라 CRS에 직접 적용할 지점은 없다. 다만 "AI가 만든 해법이 통계적 성능으로는 이기지만 범용성은 더 낮다"는 패턴은, 특정 벤치마크/KPI에 과최적화된 자동화 도구를 도입할 때 일반화 가능성을 별도로 검증해야 한다는 원칙 정도로만 남긴다.

## 연관 자료

- [[2026-12-24-bitter-lesson-continues-freehand-harness]] — Bitter Lesson(계산·학습이 수작업 설계를 이긴다)의 선행 노트, 이 결과가 그 원칙을 비트는 듯 보이지만 실제로는 재확인한다는 반증 자료.

## 한 달 뒤 회고

2027-01-31 즈음: 동료 심사·독립 재현 시도가 나왔는지, 다른 벤치마크로도 확장됐는지 확인.

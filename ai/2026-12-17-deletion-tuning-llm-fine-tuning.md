---
title: "설레지 않는 가중치는 버리세요 - 삭제 튜닝 (Jack Lu 외, NeurIPS 2026, GeekNews 경유) — 가중치의 0.05% 미만을 지우는 것만으로 전체 미세 조정과 맞먹고, 기존 능력은 더 잘 보존한다"
source_title: "The Surprising Effectiveness of Deleting Weights in LLM Post-Training"
source_url: "https://arxiv.org/pdf/2611.10866"
source_name: "arXiv (Jack Lu 외, NYU·University of Calgary, NeurIPS 2026 게재)"
referrer_url: "https://news.hada.io/topic?id=39137&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "2026-11-07"
summarized_at: "2026-12-17"
category: "ai"
tags: ["fine-tuning", "deletion-tuning", "pruning", "lora", "catastrophic-forgetting", "neurips-2026"]
---

# 설레지 않는 가중치는 버리세요 - 삭제 튜닝 (Jack Lu 외, NeurIPS 2026)

> 출처: [The Surprising Effectiveness of Deleting Weights in LLM Post-Training](https://arxiv.org/pdf/2611.10866) (Jack Lu 외, NYU·University of Calgary) · GeekNews [id=39137](https://news.hada.io/topic?id=39137) 경유 · 정리일 2026-12-17
>
> **출처 한계**: news.hada.io는 이 세션에서 접속 차단(ENOTFOUND)됐지만, WebSearch로 arXiv 원 논문(2611.10866)과 aiweekly.co·ICML 2026 리스팅 등 복수 2차 소스를 교차확인해 핵심 수치는 확인했다. 다만 Slack 발췌에 등장한 "Ian Barber가 LFM3-1.7B에 Wordle을 학습시킨 결과(삭제 튜닝 81%, 전체 미세 조정 69%, LoRA 68%)"라는 구체적 실험은 WebSearch로 독립 확인하지 못했다 — 논문 저자 본인의 실험이 아니라 제3자(커뮤니티)의 재현 실험으로 보이며, 수치의 출처를 특정하지 못했다는 점을 밝힌다. 또한 한 2차 소스(Digg, Lu의 X 스레드 인용)는 임계값을 "0.1%"로 다르게 표기했다 — 논문 원문은 0.05% 미만을 핵심 수치로 제시한다.

## 한 줄 요약

**"삭제 튜닝(Deletion Tuning)"은 LLM의 MLP 게이트 가중치 중 지울 가중치 하나당 학습 가능한 로짓 하나만 두고, 그 로짓으로 "무엇을 0으로 만들지"만 학습한다. 가중치의 0.05% 미만만 지워도 전체 미세 조정과 맞먹는 성능을 내고, 강화학습 환경에서는 전체 미세 조정·LoRA·무작위 스파스 튜닝보다 기존 능력을 더 잘 보존한다.**

## 핵심 포인트

- **방법** — 사전학습된 모델은 그대로 얼린 채, MLP 게이트 프로젝션의 가중치마다 학습 가능한 로짓 하나씩을 붙여 **"이 가중치를 지울지 말지"만 학습**한다. 본질적으로는 "학습된 비구조적 프루닝(learned unstructured pruning)"이며, ICML 2026 리스팅에서는 "Bit-Mask Tuning"이라는 이름으로도 소개됐다.
- **희소성 대비 성능** — 전체 가중치의 **0.05% 미만**만 0으로 만드는 것으로 RLVR(검증 가능한 보상 강화학습)·SFT·온폴리시 증류 전 과정에서 전체 미세 조정과 동등한 성능을 낸다.
- **망각 저항성(catastrophic forgetting 방지)** — RL 환경에서 전체 미세 조정·LoRA·무작위 스파스 튜닝은 기존 과제 정확도가 최대 5.4점 떨어졌지만, 삭제 튜닝은 기반 모델 수준을 거의 유지했다.
- **규모 의존성(한계)** — 1B 규모 모델에서는 삭제 튜닝(54.44)이 전체 미세 조정(60.50)에 못 미쳐, "동등 성능" 주장이 작은 모델에서는 약해진다 — 저자들도 인정하는 한계다.
- **(미확인) Wordle 재현 실험** — Slack 발췌는 Ian Barber가 LFM3-1.7B에 단어 맞히기 게임 Wordle을 학습시킨 결과 삭제 튜닝 81%, 전체 미세 조정 69%, LoRA 68%의 정답률을 보였다고 전하나, 이 세션은 이 실험의 1차 출처를 찾지 못했다.

## 인상 깊은 문장

> "Zeroing fewer than 0.05% of weights matches full fine-tuning across RL with verifiable rewards, SFT, and on-policy distillation." (aiweekly.co 요약 인용, 원 논문 핵심 주장)

## 댓글

**hada 댓글 수 미확인**(news.hada.io 접속 차단). HN·Lobsters 큐레이션 여부도 확인하지 못했다. 논문 자체의 정량 결과는 교차확인됐으나, GeekNews/Slack 발췌가 곁들인 "Ian Barber의 Wordle 실험"은 저자 블로그·X 스레드를 특정하지 못해 n=1 미확인 일화로 분리해 다뤘다 — **공식 벤치마크(논문 수치)와 커뮤니티 일화(Wordle 수치)를 섞지 않는 것**이 이 노트의 정직성 기준이다.

## 내 생각 · 적용점

### 핵심 전이 1 — "미세 조정 = 새 지식 추가"가 아니라 "미세 조정 = 선택적 제거"라는 재프레이밍

이 논문의 진짜 통찰은 수치가 아니라 **관점의 전환**이다 — 모델을 새로운 과제에 맞추는 것을 "무엇을 더할까"가 아니라 "무엇을 지울까"로 재정의하면, 변경 표면적이 압도적으로 작아지고 그만큼 기존 능력을 건드릴 여지도 줄어든다. 이는 [[2026-07-14-on-data-quality-basics]]가 다룬 "품질은 내재 속성이 아니라 목적에 조건화된 창발"이라는 관점과 결이 같다 — **모델의 "능력"도 절대적 총량이 아니라 특정 과제에 조건화해 선택적으로 깎아내는 것**이라는 발상.

### 핵심 전이 2 — LoRA·전체 미세 조정 경쟁에 추가된 세 번째 축

파라미터 효율적 튜닝(PEFT) 진영에서 LoRA가 "적은 파라미터로 새 능력을 더하는" 접근이었다면, 삭제 튜닝은 "적은 파라미터로 능력을 **빼는**" 접근이다. 두 접근이 상호 배타적이지 않다면, 향후엔 "추가할 어댑터 + 지울 가중치"를 함께 학습하는 하이브리드가 나올 가능성이 높다 — 이 가든에 누적된 [[2026-10-30-mistral-large-4-le-chonk-weights]] 등 오픈 가중치 모델 커스터마이징 흐름과 계속 교차 추적할 가치가 있는 축이다.

### 핵심 전이 3 — Claude 사용자로서의 실천적 함의

사용자가 직접 LLM을 파인튜닝할 상황은 드물겠지만, "기존 능력을 보존하면서 특정 과제에 좁게 맞추는 저비용 방법이 존재한다"는 사실은 **커스텀 GPT/Claude 프로젝트 지침을 설계할 때의 비유**로 쓸모 있다 — 시스템 프롬프트에 새 규칙을 쌓아 올리기보다, "하지 말아야 할 것을 정확히 깎아내는" 방향의 지침이 더 적은 개입으로 더 안정적인 동작을 낼 수 있다는 발상의 전이.

## 호스피탈리티 / CRS 적용 포인트

**직접 적용은 멀다.** 온다가 자체 LLM을 파인튜닝할 계획이 아니라면 이 논문의 기법 자체를 당장 쓸 일은 없다. 다만 전이 가능한 원칙은 있다 — CRS에 AI 기능(예: 문의 분류, 리뷰 요약)을 커스터마이징할 때, 범용 모델에 규칙을 계속 "추가"하기보다 **특정 상황에서 하지 말아야 할 응답을 선택적으로 "제거"하는 프롬프트/가드레일 설계**가 더 적은 변경으로 더 안정적인 결과를 낼 수 있다는 유추적 교훈 정도로 남긴다.

## 연관 자료

- [[2026-07-14-on-data-quality-basics]] — "절대 품질이 아니라 목적에 조건화된 창발"이라는 같은 계열의 재프레이밍
- [[2026-10-30-mistral-large-4-le-chonk-weights]] — 오픈 가중치 모델 커스터마이징 흐름

## 한 달 뒤 회고

*(2027-01-17 즈음 — 삭제 튜닝이 더 큰 모델·실무 벤치마크에 적용된 후속 연구가 나왔는지, Ian Barber Wordle 실험의 1차 출처를 찾았는지, LoRA와의 하이브리드 기법이 등장했는지 점검.)*

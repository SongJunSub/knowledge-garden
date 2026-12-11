---
title: "Meta, 5가지 뇌 활동 기록을 한 모델로 분석하는 Universal Brain Model 공개 (Meta AI·arXiv·GeekNews 경유) — EEG부터 fMRI까지, 측정 장비가 달라도 같은 모델이 읽는다"
source_title: "Universal Brain Model / NeuralBench"
source_url: "https://arxiv.org/abs/2605.08495"
source_name: "Meta AI, arXiv (WebSearch 교차확인)"
referrer_url: "https://news.hada.io/topic?id=38725"
published_at: "확인 불가"
summarized_at: "2026-12-11"
category: "ai"
tags: ["brain-computer-interface", "neuroai", "foundation-model", "meta-ai", "eeg", "fmri", "출처한계"]
---
# Meta, 5가지 뇌 활동 기록을 한 모델로 분석하는 Universal Brain Model 공개

> 출처: [Universal Brain Model](https://arxiv.org/abs/2605.08495) (Meta AI, WebSearch 교차확인) · 정리일 2026-12-11

## 한 줄 요약

**Meta의 Universal Brain Model은 EEG·MEG·두개내 EEG·fMRI·fNIRS 다섯 종류의 뇌 활동 측정 장비 기록을 하나의 모델로 분석하는 파운데이션 모델로, 3만 5천 명 이상·11만 3천 시간 분량의 기록으로 마스크 복원 학습을 했고 NeuralBench에서 5개 측정 방식 모두 1위를 기록했다고 주장한다.**

## 핵심 포인트

- **측정 장비 5종을 하나의 모델로** — EEG, MEG, 두개내 EEG(iEEG), fMRI, fNIRS는 측정 원리(전기 신호, 자기장, 혈류 산소 등)가 완전히 다른 장비다. 이들을 한 모델이 공통으로 다룬다는 건, 장비별로 따로 모델을 만들던 관행을 깨는 시도다.
- **마스크 복원 + 자극 예측의 이중 학습** — 기록의 일부를 가리고 복원하는 self-supervised 학습과, 참가자에게 제시된 텍스트·음성·이미지·영상 자극을 예측하는 학습을 함께 수행했다. Hugging Face에 공개된 것은 가장 작은 tiny 버전이며, 더 큰 버전은 추후 공개 예정이라고 한다.
- **벤치마크 수치는 소스 간 불일치** — Slack 발췌는 "NeuralBench 74개 과제, 기존 모델 60개 비교, 5가지 방식 모두 1위"라고 밝히지만, WebSearch로 찾은 Meta 자체 NeuralBench-EEG v1.0 발표는 "36개 과제·94개 데이터셋·8개 범주"로 다른 규모를 제시한다 — 같은 벤치마크의 다른 버전(최초 공개 vs 확장판)인지, 수치가 섞인 건지는 확인하지 못했다.
- **학습 데이터 규모** — 526개 연구에서 모은 공개 기록 11만 3천 시간, 3만 5천 명 이상이라는 수치는 일반적인 뇌신경 데이터셋 규모를 크게 웃돈다(의료 영상·뇌파 데이터는 통상 수백~수천 명 규모인 경우가 많다).

## 인상 깊은 문장

> "a single foundation model jointly trained on five recording devices of human brain activity: EEG, MEG, intracranial EEG (iEEG), fMRI and fNIRS" — Hugging Face 모델 카드 요약(WebSearch 교차확인)

## 댓글

**원문(`news.hada.io`)은 WebFetch ENOTFOUND로 직접 열람 불가**했다. arXiv 논문(2605.08495)과 Meta AI 공개 페이지는 WebSearch 스니펫으로만 교차확인했고, 직접 WebFetch는 시도하지 않았다. **벤치마크 규모 수치(74개 vs 36개 과제)가 소스마다 다르다**는 점을 그대로 남긴다 — 두 수치 중 어느 것이 이번 GeekNews 글이 가리키는 버전인지 확정하지 못했다. hada 댓글 수·반응도 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 — 음성·동작 신호 해석이라는 더 넓은 "비전통적 입력 채널" 흐름의 뇌신경 버전

[[2026-11-03-subvocal-silent-speech-smart-glasses]]는 소리 없이 입을 움직이는 신호를 캡처해 텍스트로 바꾸는 장치를 다뤘다. Universal Brain Model은 그보다 훨씬 깊은 층위 — ***뇌 신호 자체***를 여러 측정 방식에 걸쳐 통합 해석하는 시도다. 둘을 나란히 보면 "입력 장치가 점점 더 몸 안쪽으로 들어간다"는 흐름이 보인다: 키보드 → 음성 → 무음 발화 캡처 → 뇌 신호.

## 호스피탈리티 / CRS 적용 포인트

**멀다.** 뇌-컴퓨터 인터페이스 연구용 파운데이션 모델로, B2B 호스피탈리티/CRS 제품과 접점이 전혀 없다. 참고할 원칙도 억지로 끌어오지 않는다.

## 연관 자료

- [[2026-11-03-subvocal-silent-speech-smart-glasses]] — 느슨한 계열, 비전통적 신체 신호를 입력으로 캡처하는 더 넓은 흐름의 다른 층위

## 한 달 뒤 회고

*(2027-01-11 즈음 — arXiv 원문을 직접 읽어 NeuralBench 과제 수 불일치를 해소하고, 더 큰 base 모델이 실제로 공개됐는지 확인.)*

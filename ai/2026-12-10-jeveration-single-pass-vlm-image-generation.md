---
title: "Jeveration, 비전 언어 모델을 한 번만 실행해 512x512 이미지를 생성하다(NUS, arXiv 2611.24738·GeekNews 경유) — 멈춰 있는 VLM이 ***고정된 채*** 그림을 그린다"
source_title: "Jeveration: System One Models Now Generate"
source_url: "https://arxiv.org/pdf/2611.24738"
source_name: "NUS, arXiv 2611.24738(GeekNews 경유, WebSearch 교차확인)"
referrer_url: "https://news.hada.io/topic?id=38679"
published_at: "2026-12-10"
summarized_at: "2026-12-10"
category: "ai"
tags: ["image-generation", "vision-language-model", "jeveration", "qwen", "efficient-inference"]
---
# Jeveration, 비전 언어 모델을 한 번만 실행해 512x512 이미지를 생성하다(NUS, arXiv 2611.24738·GeekNews 경유) — 멈춰 있는 VLM이 ***고정된 채*** 그림을 그린다

> 출처: [Jeveration: System One Models Now Generate](https://arxiv.org/pdf/2611.24738) (NUS, arXiv) · 정리일 2026-12-10

## 한 줄 요약

**Jeveration은 Qwen3.5-4B의 기본 가중치와 비전 타워를 완전히 고정한 채, 공유 LoRA 어댑터만 학습시켜 단 한 번의 순전파로 512×512 이미지를 생성한다. H200 한 장에서 이미지 한 장을 77.8ms에 만들어 Janus-Pro-7B 대비 최대 122배 빠르다는 점이 핵심이다.**

## 핵심 포인트

- **고정 백본 + 공유 LoRA** — Qwen3.5-4B의 기본 가중치와 비전 타워는 ***그대로 고정***하고, 공유 rank-256 LoRA 어댑터와 작업별 출력 헤드만 학습한다. 전체 5.2B 파라미터 중 학습 대상은 약 1.0B뿐이다.
- **단일 순전파 생성** — 입력에 "결정 토큰" 128개를 추가해, 고정된 TA-TiTok 토크나이저가 만드는 이미지 코드 128개를 ***한 번의 순전파***로 동시에 예측한 뒤 이미지로 변환한다. 추론 시 추가 순전파가 필요 없다.
- **공유 무작위 상태로 일관성 확보** — 이미지마다 ***하나의 공유 무작위 상태***를 모든 위치(128개 코드)에 동일하게 적용해, 병렬 예측끼리 서로 어긋나지 않으면서도 다양한 이미지를 만든다. 단순히 각 위치를 독립적으로 병렬 예측하면 공간적으로 어긋난 결과가 나온다는 문제를 이렇게 풀었다.
- **2단계 학습** — 1단계는 마스킹된 이미지 코드 분포를 학습하는 모델(단독 1패스 성능은 GenEval 0.32에 불과)을 만들고, 2단계는 그 모델을 기준(reference)으로 써서 단일 패스 생성을 학습한다. 2단계 결과 GenEval ***0.74***까지 오른다.
- **속도와 범용성** — H200 한 장에서 512×512 이미지 한 장을 ***77.8ms***에 생성하며, 비교 표에서 가장 느린 Janus-Pro-7B 대비 최대 ***122배*** 빠르다. 같은 체크포인트가 텍스트-이미지, 이미지-이미지, 밀집 예측(dense prediction)까지 하나로 처리한다.

## 인상 깊은 문장

> "고정된 기본 가중치 위에 공유 LoRA 어댑터와 작업별 출력 헤드만 학습해, 결정 토큰을 더한 단일 순전파로 512×512 이미지를 생성한다" — 논문 abstract 교차확인 기반 재구성(직접 인용 아님)

## 댓글

**원문(news.hada.io) 접속은 실패, 논문 1차 소스는 WebSearch로 확인됨.** news.hada.io는 WebFetch로 ENOTFOUND였다. 다만 WebSearch로 arXiv 2611.24738(hyper.ai, alphasignal.ai, mer.vin, deeplearn.org 등 복수 2차 소스가 인용) 원문 페이지에 도달해, Qwen3.5-4B 백본·78ms 지연·122배 가속·GenEval 0.74 같은 핵심 수치를 교차확인했다. 다만 **일부 2차 집계 사이트가 주장하는 "Apache-2.0 라이선스, 2026년 11월 제출"은 arXiv 1차 페이지에서 직접 확인하지 못했다** — 이 부분은 미확정으로 남긴다. 코드는 github.com/Carol-lyh/Jeveration, 프로젝트 페이지는 carol-lyh.github.io/Jeveration로 확인되나 두 링크 모두 직접 열어보지는 못했다. GN 댓글 수·HN/Lobsters 큐레이션 여부도 미확인이다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든의 이미지 생성 경쟁 축에 "속도/효율"이라는 세 번째 전장이 생겼다

[[2026-12-06-flux-3-1-image-release]], [[2026-12-09-nano-banana-3-layered-image-editing]]은 품질·편집 기능(레이어 분리, 정밀 편집) 경쟁이었고, [[2026-09-21-qwen-image-2-1-release]]는 투명 배경 편집까지 포함한 통합 파이프라인 경쟁이었다. Jeveration은 **같은 품질 경쟁이 아니라 "얼마나 적은 연산으로 얼마나 빠르게"라는 효율 경쟁**이다 — 고정 백본에 LoRA만 더하는 방식은 학습 비용과 서빙 비용을 동시에 낮추는 전형적인 패턴이다.

### 핵심 전이 2 — "병렬 예측의 비일관성"을 공유 무작위 상태로 푸는 아이디어는 다른 병렬 생성 모델과도 공명한다

[[2026-10-20-mercury-3-diffusion-llm-parallel-generation]]은 디퓨전 LLM이 토큰을 병렬로 생성하면서도 일관성을 유지하는 방법을 다뤘다. Jeveration의 "공유 무작위 상태로 128개 이미지 코드를 동시에 예측해도 어긋나지 않게 만든다"는 해법은 **"병렬 생성 + 일관성 확보"라는 같은 문제의식을 이미지 영역에서 재현한 사례**로 읽힌다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 77.8ms급 실시간 이미지 생성은 OTA·호텔 자체 예약 페이지에서 ***객실 분위기·시즌 배경을 즉석으로 바꿔 보여주는 실시간 미리보기***(예: "가을 단풍 배경으로 보기")에 쓸 여지가 있다. 다만 이 모델이 512×512 저해상도에 특화돼 있어, 실제 마케팅용 고해상도 사진 품질까지 대체하긴 이르고 지금은 프로토타입 수준의 아이디어로만 남긴다.

## 연관 자료

- [[2026-12-06-flux-3-1-image-release]] — 품질·편집 기능 경쟁 축
- [[2026-12-09-nano-banana-3-layered-image-editing]] — 레이어 분리 편집 경쟁 축
- [[2026-09-21-qwen-image-2-1-release]] — 투명 배경 편집까지 포함한 통합 파이프라인
- [[2026-10-20-mercury-3-diffusion-llm-parallel-generation]] — "병렬 생성 + 일관성 확보"라는 같은 문제의식의 디퓨전 LLM 사례

## 한 달 뒤 회고

*(2027-01-09 즈음 — github.com/Carol-lyh/Jeveration 코드·프로젝트 페이지를 직접 열어 라이선스와 데모를 재확인하고, 512px 이상 해상도로 확장됐는지 추적.)*

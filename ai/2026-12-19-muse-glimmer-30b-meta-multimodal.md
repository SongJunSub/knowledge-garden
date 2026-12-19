---
title: "Muse Glimmer 30B, Mac이나 소비자용 GPU 한 장으로 돌아가는 Meta의 멀티모달 에이전트 모델 (Meta, 버전 표기 '1.5' 교차확인 실패) — 벤치마크가 아니라 로컬 실행이 공개의 핵심 전략"
source_title: "Muse Glimmer 1.5 - Mac이나 소비자용 GPU 한 장으로 실행하는 Meta의 30B 멀티모달 모델"
source_url: "https://news.hada.io/topic?id=39267"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39267"
published_at: "2026-08 (Hugging Face 모델 카드 기준, 아래 출처 한계 참고)"
summarized_at: "2026-12-19"
category: "ai"
tags: ["meta", "muse-glimmer", "multimodal", "local-llm", "open-weights", "computer-use", "출처한계"]
---

# Muse Glimmer 30B, Mac이나 소비자용 GPU 한 장으로 돌아가는 Meta의 멀티모달 에이전트 모델 (Meta, 버전 표기 '1.5' 교차확인 실패)

> 출처: [Muse Glimmer 1.5 - Mac이나 소비자용 GPU 한 장으로 실행하는 Meta의 30B 멀티모달 모델](https://news.hada.io/topic?id=39267) (GeekNews 경유) · 정리일 2026-12-19
>
> **출처 한계**: `news.hada.io` WebFetch가 ENOTFOUND로 막혀 원문을 못 읽었다. WebSearch로 Hugging Face·NVIDIA·OpenRouter 모델 카드를 교차확인한 결과, 실제 모델명은 **"Muse Glimmer 30B"**이고 "1.5"라는 버전 숫자는 어느 1차 출처에서도 확인하지 못했다 — Slack 봇/GeekNews 제목 쪽의 표기 오류이거나, 이 세션이 접근하지 못한 더 최신 서브버전일 가능성이 있다. 아래 내용은 "Muse Glimmer 30B"로 확인된 사실을 기준으로 정리했다.

## 한 줄 요약

**Meta가 약 30B 파라미터(비전 인코더 2B + 텍스트 디코더 28B)의 멀티모달 에이전트 모델을 Apache 2.0으로 공개해, Mac이나 소비자용 GPU 한 장에서 화면을 보고 도구를 조작하거나 문서를 읽는 로컬 에이전트를 돌릴 수 있게 했다 — 핵심은 벤치마크 1위가 아니라 "클라우드 없이 로컬에서 돌아간다"는 배포 형태 자체다.**

## 핵심 포인트

- **공개 형태**: Hugging Face Hub에 Apache 2.0으로 공개, Meta가 밝힌 라이선스 중 ***가장 허용적인 수준***(NVIDIA 체험 서비스는 별도 NVIDIA Open Model Agreement 적용).
- **크기와 구조**: 비전 인코더 약 2B + 텍스트 디코더 약 28B, 총 약 29.6B(NVIDIA 모델 카드 기준) — 소스마다 1.8B/2B로 인코더 크기 표기가 엇갈림.
- **입력**: 텍스트와 이미지를 interleaved로 받는 전용 perception encoder로, 스크린샷·차트·문서 처리에 초점.
- **에이전트 기능**: 화면을 보고 연결된 도구로 앱을 조작하거나 문서에서 필요한 정보를 추출, ***메모리를 직접 관리해 재시작 후에도 작업 상태를 유지***해 몇 시간짜리 작업을 이어감.
- **벤치마크**: Meta 자체 에이전트 평가 5종·코딩 평가 3종 결과는 Slack 발췌가 "…"로 끊겨 구체 수치 미확인. NVIDIA 카드의 MMMU Pro 74점, 일부 출처의 Artificial Analysis Intelligence Index 35점은 ***벤더·3자 제공치라 신뢰도에 편차***가 있음.
- **컨텍스트**: OpenRouter 기준 131,072 토큰.

## 인상 깊은 문장

> "에이전트가 메모리를 직접 관리하고 재시작 후에도 작업 상태를 유지해 몇 시간에 걸친 작업을 이어갈 수 있음" (Slack 봇 발췌)

## 댓글

GeekNews 댓글 수는 news.hada.io 차단으로 확인하지 못했다. **출처 한계(중요)**: "Glimmer 1.5"라는 버전 표기는 Hugging Face·OpenRouter·NVIDIA·lmstudio 등 어떤 1차 출처에서도 찾지 못했다 — 실제 모델은 "Muse Glimmer 30B" 하나뿐일 가능성이 높다. 이는 이번 배치의 "Mistral 5"·"Gemini Helium" 사례처럼, Slack 봇이나 GeekNews 쪽에서 제목에 버전 숫자를 임의로 붙이는 반복되는 패턴일 수 있다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-12-18-muse-ember-1-1-lightweight-multimodal]]과 같은 "Muse" 제품군, 반대 포지셔닝

어제 정리한 [[2026-12-18-muse-ember-1-1-lightweight-multimodal]](Muse Ember 1.1)은 "대량의 하위 작업을 병렬 처리"하는 경량 모델이었다. 이 Muse Glimmer 30B는 ***반대로 단일 로컬 디바이스에서 깊이 있는 에이전트 작업***을 노린다 — Meta가 같은 "Muse" 브랜드 아래 "가볍고 많이" 축과 "무겁고 로컬에서 하나 깊이" 축을 동시에 공략하는 투 트랙 전략으로 읽힌다.

### 핵심 전이 2 — 로컬 컴퓨터유즈 에이전트 군집의 새 멤버

[[2026-12-17-opensky-openai-skydive-alternative]], 그리고 이번 배치에서 함께 정리한 Dive Makeup(아래 연관 자료)과 마찬가지로 "클라우드 API 없이 로컬에서 화면을 보고 조작하는 에이전트"라는 흐름에 Meta까지 가세했다. 오픈소스 대안이 아니라 ***빅테크가 직접 로컬 우선 전략을 공식화***했다는 점이 다르다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**: 온프레미스 PMS/레거시 백오피스처럼 API가 없는 화면을 자동화해야 할 때, 클라우드로 화면을 전송하지 않고 로컬 GPU 한 장으로 처리할 수 있다는 점은 보안·망분리 요구가 있는 호텔 체인 환경에 의미가 있다. 다만 벤치마크 수치 자체가 교차확인되지 않아, 실제 업무 정확도는 별도 검증 없이는 판단 불가.

## 연관 자료

- [[2026-12-18-muse-ember-1-1-lightweight-multimodal]] — 같은 Meta "Muse" 제품군, 경량·병렬 축의 짝 모델
- [[2026-12-17-opensky-openai-skydive-alternative]] — 로컬 컴퓨터유즈 에이전트라는 같은 계열

## 한 달 뒤 회고

*(2027-01-19 즈음 — "Muse Glimmer 1.5"라는 버전명이 실제로 등장했는지, 로컬 멀티모달 에이전트 모델을 사내 PoC에 검토한 적 있는지 점검.)*

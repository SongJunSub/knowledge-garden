---
title: "Google, PC와 Mac에서 Gemma 4 추론을 가속하는 LiteRT 백엔드 3종 공개 (Google 공식 개발자 블로그 확인) — 1.6배라는 헤드라인은 서로 다른 기준선을 섞어 놓았다"
source_title: "Google, PC와 Mac에서 Gemma 4 추론을 가속하는 LiteRT 백엔드 3종 공개"
source_url: "https://news.hada.io/topic?id=39296"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39296"
published_at: "2026-12-17"
summarized_at: "2026-12-20"
category: "ai"
tags: ["on-device-ai", "litert", "gemma", "inference-optimization", "google"]
---

# Google, PC와 Mac에서 Gemma 4 추론을 가속하는 LiteRT 백엔드 3종 공개

> 출처: [Google, PC와 Mac에서 Gemma 4 추론을 가속하는 LiteRT 백엔드 3종 공개](https://news.hada.io/topic?id=39296) (GeekNews 경유) · 정리일 2026-12-20
>
> **출처 한계**: `news.hada.io` 차단으로 GeekNews 원문·댓글은 확인하지 못했지만, Google의 공식 개발자 블로그(`developers.googleblog.com`)와 이를 인용한 복수 매체(letsdatascience, xenospectrum, alphasignal)로 핵심 내용을 교차확인했다. 2026-12-17 발표로 확인된다.

## 한 줄 요약

**Google이 온디바이스 AI 런타임 LiteRT에 NVIDIA RTX GPU, Apple Neural Engine, Intel NPU용 가속 백엔드 3종을 추가해 Gemma 4를 윈도우·macOS·리눅스 데스크톱에서 더 빠르게 돌릴 수 있게 했는데, 각 플랫폼의 "더 빠르다"는 기준선이 서로 달라 하나의 숫자로 뭉뚱그리기 어렵다.**

## 핵심 포인트

- **공통 API로 가속기 추상화**: 개발자는 공통 LiteRT API로 가속기를 선택할 수 있어, 제조사별로 추론 코드를 다시 쓰거나 엔진을 직접 빌드할 필요가 없다. 기존에도 XNNPACK(CPU)·ML Drift(GPU) 백엔드가 있었고, 이번에 실리콘 파트너와 함께 만든 ***전용 GPU·NPU 백엔드***가 추가됐다.
- **NVIDIA — llama.cpp 대비 우위**: RTX 5080에서 Gemma 4 26B-A4B를 TensorRT RTX로 실행한 결과, 64K 컨텍스트에서 입력 처리(prefill)가 약 1.6배, 토큰 생성(decode)이 약 1.4배 빨랐다 — ***단, 비교 대상이 llama.cpp***라는 점에 유의해야 한다. 256K 컨텍스트까지 지원하며, RTX 30 시리즈 이상과 16GB 이상 GPU 메모리가 필요하다.
- **Apple — 자체 GPU 백엔드 대비 우위**: M4 Pro에서 Gemma 4 E2B를 Apple Neural Engine으로 돌리면 Metal GPU보다 ***13.2배 적은 에너지***를 쓴다는 보고가 있다 — 이 비교는 NVIDIA와 달리 ***LiteRT 자체의 GPU 백엔드***가 기준선이다.
- **Intel — 역시 자체 GPU 백엔드 대비 우위**: Core Ultra Series 3의 NPU에서 OpenVINO로 Gemma 4 12B를 돌리면 내장 GPU 대비 디코드 속도가 약 1.3배, 토큰당 SoC 디코드 에너지는 절반 수준이다. Core Ultra 9 386H에서는 prefill 332.5 tokens/s, decode 11.8 tokens/s를 기록했다.
- **"1.6배" 헤드라인의 함정**: 보도 다수가 "1.6배 빠르다"는 한 줄 헤드라인을 쓰지만, ***NVIDIA는 llama.cpp 대비, Apple·Intel은 LiteRT 자체의 GPU 백엔드 대비***로 비교 기준이 다르다 — 플랫폼 간 단순 비교는 성립하지 않는다. 현재 NVIDIA 백엔드는 nightly 패키지로만 제공돼 안정 버전은 아직이다.

## 인상 깊은 문장

> "RTX 5080에서 Gemma 4 26B-A4B를 실행한 결과, 64K 컨텍스트에서 LiteRT가 llama.cpp보다 입력 처리와 토큰 생성 모두 빨랐지만 256K에서는 llama.cpp가 토큰을 더 빠르게 생성함" (Slack 봇 발췌)
>
> 이 "256K에서 llama.cpp가 더 빠르다"는 구체적 역전 현상은 Google 공식 블로그에서 직접 확인하지 못했다 — NVIDIA 백엔드가 256K까지 컨텍스트를 지원한다는 사실만 확인되고, 그 지점에서의 역전 여부는 교차검증하지 못한 채로 남긴다.

## 댓글

GeekNews 댓글 수는 확인하지 못했다. 전반적으로 공식 블로그와 2차 보도가 서로 일치해 신뢰도는 높은 편이지만, "256K에서 llama.cpp 역전"이라는 세부 수치만은 독립 확인에 실패했다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-12-11-kakao-kanana-2-o-ondevice-omnimodal]]와 같은 축: 온디바이스가 벤더 경쟁의 새 전장이 됐다

[[2026-12-11-kakao-kanana-2-o-ondevice-omnimodal]]가 "따로 만든 눈·귀를 하나의 몸에 붙이는" 온디바이스 멀티모달 통합을 다뤘다면, 이 글은 ***그 온디바이스 실행 자체를 실리콘 벤더들과 손잡고 가속화***하는 다음 단계를 보여준다. 클라우드 API 경쟁에서 디바이스 하드웨어 최적화 경쟁으로 전선이 넓어지고 있다.

### 핵심 전이 2 — [[2026-12-19-muse-glimmer-30b-meta-multimodal]]의 "로컬 실행 전략"과 같은 흐름, 플랫폼 레이어의 응답

[[2026-12-19-muse-glimmer-30b-meta-multimodal]]는 "벤치마크 1위가 아니라 로컬 실행 자체가 공개의 핵심 전략"이라고 봤다. Google의 LiteRT 백엔드 확장은 ***모델 레이어의 로컬 실행 경쟁이 런타임·하드웨어 레이어의 투자를 끌어낸다***는 인과를 보여주는 사례다 — 모델이 로컬에서 돌아가야 한다는 요구가 늘자, 그 실행을 받쳐주는 인프라 경쟁이 뒤따른다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**: 프런트데스크 PC나 키오스크처럼 ***망분리·오프라인 환경***에서 로컬 LLM을 돌려야 하는 경우, 이런 온디바이스 추론 가속 백엔드가 현실적인 선택지가 될 수 있다. 다만 벤치마크 수치가 기준선에 따라 달라진다는 점을 감안해, 실제 도입 전에는 ***우리 하드웨어·우리 워크로드 기준의 자체 벤치마크***가 필요하다.

## 연관 자료

- [[2026-12-11-kakao-kanana-2-o-ondevice-omnimodal]] — 온디바이스 멀티모달 통합이라는 같은 축의 선행 사례
- [[2026-12-19-muse-glimmer-30b-meta-multimodal]] — 로컬 실행이 핵심 전략이 되는 같은 흐름

## 한 달 뒤 회고

*(2027-01-20 즈음 — NVIDIA 백엔드가 nightly에서 stable로 전환됐는지, 256K 컨텍스트에서의 llama.cpp 역전 여부가 독립적으로 재현됐는지 점검.)*

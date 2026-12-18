---
title: "Google, 말하면서도 보고 듣는 Gemini Live Duplex 1 공개 (Google 공식 블로그 확인) — 맞장구엔 말을 잇고 새 질문엔 멈추는 턴테이킹을 벤치마크(LiveAV-Bench)로 처음 정식화했다"
source_title: "Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
source_name: "Google 공식 블로그"
referrer_url: "https://news.hada.io/topic?id=39142"
published_at: "확인 불가 (2026-12 초 추정)"
summarized_at: "2026-12-18"
category: "ai"
tags: ["gemini", "realtime-voice", "turn-taking", "duplex", "live-video", "model-release"]
---

# Google, 말하면서도 보고 듣는 Gemini Live Duplex 1 공개 (Google 공식 블로그 확인)

> 출처: [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) (Google 공식 블로그) · 정리일 2026-12-18

## 한 줄 요약

**Google이 영어에 최적화된 실시간 음성·영상 대화 모델 Gemini Live Duplex 1과, 70개 이상 언어를 지원하는 음성 에이전트용 Gemini Live 1을 공개했다. 핵심은 사용자가 맞장구를 치면 설명을 이어가고 새 질문을 던지면 멈추는 턴테이킹 판단이고, Google은 이를 측정하기 위한 자체 벤치마크 LiveAV-Bench도 함께 내놨다 — WebSearch로 Google 공식 블로그 원문을 찾아 핵심 주장을 교차확인했다.**

## 핵심 포인트

- **두 모델의 역할 분담**: ***Duplex 1***은 영어에 최적화된 실시간 음성·영상 대화 모델, ***Live 1***은 70개 이상 언어를 지원하는 음성 에이전트용 모델 — Google 블로그는 둘 다 Gemini 4 Live 기반을 공유한다고 밝힘.
- **턴테이킹 설계**: 사용자가 "응" 하고 맞장구를 치면 설명을 이어가고, 새 질문을 꺼내면 말을 멈춘다. 사용자가 말하는 도중 AI가 끼어들어 실수를 짚을 수도 있다.
- **실시간 시각 입력**: 말하는 중에도 카메라·공유 화면을 계속 보고 반영 — 그림 맞히기 시연에서 해적선 윤곽이 드러나자 말하던 답을 스스로 고쳐 나가는 장면을 시연.
- **전용 벤치마크**: Google이 ***LiveAV-Bench***라는 자체 벤치마크를 새로 공개 — 실시간 영상이 흐르는 상태에서 턴테이킹·끼어들기 처리가 유지되는지를 측정.
- **음성 품질**: Live 1은 Google의 TTS 모델과 비슷한 수준의 실시간 대화 음성 품질을 제공한다고 주장.

## 인상 깊은 문장

> "Both models share an upgraded foundation from our Gemini 4 Live model, with more expressive voices and real-time video and screen understanding." (Google 공식 블로그)

## 댓글

GeekNews 댓글 수는 news.hada.io 접속 차단으로 확인하지 못했다. **출처 한계**: WebSearch로 Google 공식 블로그 원문을 찾아 모델명·LiveAV-Bench·핵심 주장을 1차 출처로 교차확인했지만, 정확한 공개 일자는 검색 결과에 나타나지 않아 "확인 불가"로 남긴다. "Duplex"라는 명칭에 대한 독립 매체 보도는 찾지 못해 Google 자체 발표에만 의존한 상태다.

## 내 생각 · 적용점

### 핵심 전이 1 — 벤치마크를 "경쟁사 추월"이 아니라 "새 축 정의"로 쓴 드문 사례

이번 배치에서 같이 정리한 [[2026-12-18-muse-ember-1-1-lightweight-multimodal]]·[[2026-12-17-gemini-decision-2-multimodal-judge-model]]은 모두 기존 벤치마크에서 "더 많이 이겼다"는 주장이었다. Gemini Live Duplex 1은 반대로 ***측정할 축 자체(LiveAV-Bench)를 새로 만들어 공개***했다 — 이 가든에 쌓인 "자체 벤치마크는 할인해서 읽어야 한다"는 원칙은 여기서도 유효하지만, 적어도 "무엇을 재겠다는 건지"를 명시했다는 점에서 한 단계 투명하다.

### 핵심 전이 2 — GPT-6.3 Astra의 persistent audio/video 모드와의 거울상

같은 주에 공개된 [[2026-12-12-gpt-6-3-astra-release-audio-video-persistent-mode]]와 겨냥하는 지점이 거의 동일하다 — ***"실시간 화면을 보면서 끊김 없이 대화한다"***는 과제를 Google과 OpenAI 양쪽이 같은 달에 각자의 방식으로 밀어붙이고 있다. [[2026-09-16-gemini-3-8-live-extended-thinking]]부터 이어지는 Gemini Live 계열의 연속적 진화이기도 하다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**: 프런트데스크 체크인 키오스크나 전화 상담에서 고객이 말하는 도중 "네, 네" 맞장구와 "그런데요" 식 새 질문을 구분해 응대를 멈추거나 이어가는 턴테이킹 설계는 참고할 만하다. 다만 실시간 화면 이해(카메라·공유화면)까지 CRS 업무에 바로 쓸 시나리오는 아직 멀다.

## 연관 자료
- [[2026-09-16-gemini-3-8-live-extended-thinking]] — *Gemini Live 계열의 이전 세대*
- [[2026-12-12-gpt-6-3-astra-release-audio-video-persistent-mode]] — *같은 달 공개된 OpenAI 쪽 실시간 음성·영상 대화 모델, 거울상 경쟁*
- [[2026-10-24-block-dessa-realtime-voice-ai-no-text]] — *텍스트 경유 없는 실시간 음성 모델이라는 같은 축의 다른 접근*
- [[2026-12-18-fish-audio-realtime1-mini-voice-model]] — *같은 날 함께 정리한, 저비용 오픈 가중치 실시간 음성 모델*

## 한 달 뒤 회고
*(2027-01-18 즈음 — LiveAV-Bench 독립 재현 결과가 나왔는지, Gemini Live Duplex 1이 실제 제품(Gemini 앱)에 반영됐는지, GPT-6.3 Astra와의 사용자 체감 비교 후기가 쌓였는지 점검.)*

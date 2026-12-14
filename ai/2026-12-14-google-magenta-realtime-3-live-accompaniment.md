---
title: "Google Magenta RealTime 3, 320ms 앞을 내다보며 실시간으로 반주하는 오픈 가중치 음악 모델(Google DeepMind, WebSearch 교차확인) — 듣고 연주하는 두 동작을 동시에 하는 풀-듀플렉스 구조가 핵심"
source_title: "Magenta RealTime 3"
source_url: "https://magenta.tensorflow.org/magenta-realtime-3"
source_name: "magenta.tensorflow.org (Google DeepMind Magenta팀) — WebFetch ENOTFOUND로 직접 열람 실패, WebSearch 2차 보도로 교차확인"
referrer_url: "https://news.hada.io/topic?id=38946"
published_at: "2026-12-08(추정, WebSearch 2차 보도 기준)"
summarized_at: "2026-12-14"
category: "ai"
tags: ["magenta", "google-deepmind", "music-generation", "real-time", "full-duplex", "open-weights", "출처한계"]
---

# Google Magenta RealTime 3, 320ms 앞을 내다보며 실시간으로 반주하는 오픈 가중치 음악 모델(Google DeepMind, WebSearch 교차확인)

> 출처: [Magenta RealTime 3](https://magenta.tensorflow.org/magenta-realtime-3) (Google DeepMind Magenta팀, 추정 URL) · [GeekNews](https://news.hada.io/topic?id=38946) 경유 · 정리일 2026-12-14
>
> **출처 한계**: `magenta.tensorflow.org`는 WebFetch ENOTFOUND로 직접 열람하지 못했다. 공식 Magenta RealTime 3 전용 페이지를 WebSearch로 찾지 못했고, RITS(NYU Shanghai)·Digg 등 2차 보도로만 교차확인했다 — 파라미터 수(Slack 발췌의 "23억")·정확한 라이선스·벤치마크는 1차 소스에서 재확인하지 못했다.

## 한 줄 요약

**Google DeepMind의 Magenta팀이 공개한 "Magenta RealTime 3(MRT3)"는 사람의 연주를 실시간으로 들으며 320ms 앞의 음악을 미리 예측해 반주를 생성하는 풀-듀플렉스(full-duplex) 오디오-투-오디오 모델이다. 전작 Magenta RealTime 2(2.4B 파라미터, 오픈 가중치)의 계보를 잇는 후속작으로, Apple Silicon Mac 전용 컴패니언 앱 HelloA2A와 함께 공개됐다.**

## 핵심 포인트

- **풀-듀플렉스 구조**: MRT3는 듣기와 생성을 동시에 수행하는 오디오-투-오디오 모델이라고 Magenta팀이 설명한다(RITS 요약) — 연주자의 화성·리듬 변화를 실시간으로 따라간다.
- **320ms 선행 예측**: 320ms 뒤의 음악을 미리 예측해 오디오 처리·모델 추론 지연을 보완하고 박자를 맞춘다는 설명(Slack 발췌와 RITS 요약 일치). 다만 Digg의 공개 발표 요약에는 이 수치가 언급되지 않아, 매체 간 디테일 노출 수준이 다르다.
- **컴패니언 앱과 하드웨어 요건**: Apple Silicon Mac용 앱 HelloA2A가 함께 공개됐고, 요구 사양이 "M2 Max / M3 Pro 이상"으로 명시됐다는 보도 — 실시간 음악 생성이 상당한 로컬 연산력을 요구함을 보여준다.
- **DAW·라이브 전자악기 연동**: 외부 DAW나 라이브 전자악기 신호를 MRT3에 라우팅해 레이어링할 수 있다는 설명(2차 보도 기준).
- **전작과의 계보**: Magenta RealTime 2는 2.4B 파라미터 오픈 가중치 모델로 MIDI·텍스트·오디오를 통한 저지연 실시간 제어를 지원했다 — MRT3는 여기서 "실시간 반주"라는 특정 유스케이스로 더 좁혀 들어간 후속작으로 보인다.
- **파라미터 수 미확인**: Slack 발췌의 "23억 파라미터"는 이번 WebSearch로 MRT3 자체 수치로는 확인되지 않았다(전작 MRT2가 2.4B라는 점과 혼동됐을 가능성). 공식 페이지 확인 전까지는 미확정으로 둔다.

## 인상 깊은 문장

> "Magenta RealTime 3 listens and plays along, 320 ms ahead." — RITS(NYU Shanghai) 요약 제목 (WebSearch 교차확인, 영문 그대로 인용, 1차 소스 문구는 아님에 유의)

## 댓글

GeekNews 원문 댓글 수·HN/Lobsters 큐레이션 여부는 WebFetch 차단으로 확인하지 못했다. Magenta 공식 페이지를 직접 열지 못해 파라미터 수·라이선스·벤치마크를 1차 소스로 검증하지 못한 채, RITS·Digg 등 2차 요약만으로 구성했다는 한계를 명시한다. 특히 "23억 파라미터"는 전작(2.4B)과의 혼동 가능성이 있어 정직하게 미확정으로 남긴다.

## 내 생각 · 적용점

### 핵심 전이 1 — "조용히 숨기지 않는 지연 보완"이라는 설계 원칙의 음악 버전

[[2026-12-13-crush-1-0-terminal-coding-agent]]가 보여준 "압축하되 숨기지 않는다"는 투명성 원칙과는 다른 축이지만, MRT3의 320ms 선행 예측은 "지연 자체를 없애는 대신, 지연을 미리 계산해서 보완한다"는 또 다른 실시간 시스템 설계 패턴을 보여준다 — 실시간 상호작용 시스템에서 "지연을 어떻게 다루는가"가 반복적으로 핵심 설계축이 된다는 걸 확인해준다.

### 핵심 전이 2 — 실시간 오디오 생성이라는 같은 영역에서 "텍스트 없이 음성"과 "오디오로 음악"

[[2026-10-24-block-dessa-realtime-voice-ai-no-text]](Dessa, 전사 없이 음성을 직접 듣고 말하는 실시간 음성 AI)와 MRT3는 모두 "텍스트 중간 표현을 거치지 않고 오디오를 오디오로 직접 처리"하는 같은 아키텍처 철학을 공유한다 — 음성 대화와 음악 반주라는 다른 응용이지만, 저지연 실시간 오디오 생성이라는 같은 기술적 과제를 각자 풀고 있다.

### 핵심 전이 3 — "자율 생성 AI"와 "사람과 실시간으로 주고받는 AI"는 다른 평가 기준이 필요하다

[[2026-07-18-ai-music-video-arena-fable-vs-sol]]가 지적한 "예산은 창의성을 사지 못했고, 어떤 모델도 자기 결과물이 좋은지 검증하지 않았다"는 자율 생성형 AI의 한계는, MRT3처럼 사람이 매 순간 실시간으로 피드백을 주는 상호작용형 AI에는 적용되지 않는 평가축이다 — "혼자 만드는 AI"와 "같이 연주하는 AI"는 품질을 판단하는 기준 자체가 달라야 한다.

## 호스피탈리티 / CRS 적용 포인트

**멀다** — 실시간 반주 AI는 CRS·예약 운영과 직접 접점이 없다. 다만 "지연을 미리 예측해서 보완한다"는 설계 원칙만, 실시간성이 중요한 콜센터 음성 응대(예: [[2026-12-09-aws-daeryun-law-firm-connect-callcenter]]류)의 지연 체감 개선에 참고할 여지가 아주 제한적으로 있다는 정도로만 남긴다.

## 연관 자료

- [[2026-10-24-block-dessa-realtime-voice-ai-no-text]] — 같은 "텍스트 없이 오디오를 오디오로" 철학을 공유하는 실시간 음성 AI
- [[2026-07-18-ai-music-video-arena-fable-vs-sol]] — 대조, 자율 생성형 AI 평가축(검증 부재)과 실시간 상호작용형 AI는 다른 기준이 필요함
- [[2026-12-13-crush-1-0-terminal-coding-agent]] — 대조, 같은 "실시간 시스템의 지연 다루기" 과제를 투명성 축으로 푸는 다른 사례

## 한 달 뒤 회고

*(2027-01-14 즈음 — Magenta 공식 페이지에서 MRT3 파라미터 수·라이선스를 1차 확인했는지, HelloA2A 앱의 실사용 반응이 어땠는지 점검.)*

---
title: "Fish Audio, 맞장구와 끼어들기를 구분하는 실시간 음성 모델 Realtime1-Mini 공개 (Fish Audio 공식 페이지·OpenRouter 교차확인) — 320ms마다 발화 종료를 추정해 답변을 미리 준비하고 틀리면 버린다"
source_title: "Fish Audio, 맞장구와 끼어들기를 구분하는 실시간 음성 모델 Realtime1-Mini 공개"
source_url: "https://fish.audio/realtime-1-mini"
source_name: "Fish Audio 공식 페이지 (OpenRouter 교차확인)"
referrer_url: "https://news.hada.io/topic?id=39195"
published_at: "2026-12-14"
summarized_at: "2026-12-18"
category: "ai"
tags: ["fish-audio", "realtime-voice", "speech-to-speech", "open-weights", "turn-taking", "pricing"]
---

# Fish Audio, 맞장구와 끼어들기를 구분하는 실시간 음성 모델 Realtime1-Mini 공개 (Fish Audio 공식 페이지·OpenRouter 교차확인)

> 출처: [Realtime1-Mini](https://fish.audio/realtime-1-mini) (Fish Audio) · 정리일 2026-12-18

## 한 줄 요약

**Fish Audio가 2026-12-14 통화 음성을 직접 듣고 답하거나 도구를 호출하는 전이중(full-duplex) 음성 모델 Realtime1-Mini의 핵심 모델 2종과 가중치를 공개했다. 320ms마다 상대의 발화 종료 여부를 추정해 답변을 미리 준비해두고, 상대가 말을 더 이으면 폐기하는 방식으로 맞장구와 끼어들기를 구분하며, OpenAI Realtime API 호환 호스팅 요금은 세션 1시간당 1.20달러로 Fish Audio 자체 비교표 기준 경쟁 서비스(4~11달러대)보다 훨씬 싸다.**

## 핵심 포인트

- **핵심 기능**: 통화 음성을 직접 듣고 답변하거나 외부 도구를 호출하는 ***전이중 음성 대화***. 상대가 "네, 네" 맞장구를 치면 설명을 이어가고, 말을 끊고 질문하면 멈춘다.
- **턴테이킹 메커니즘**: ***320ms마다*** 상대의 말이 끝났는지 판단해 답변을 미리 준비해두고, 상대가 말을 이어가면 준비한 답변을 폐기한다.
- **가격**: OpenAI Realtime API 호환 호스팅 기준 ***세션 1시간당 1.20달러***, 초 단위 과금. Fish Audio 자체 비교표에서는 Gemini 4 Live(High) 4.15달러, Grok Voice 3.0 4.80달러, GPT-Live-1(Astra, medium) 5.83달러로 제시됐다 — ***벤더 자체 비교표라 수치는 할인해서 읽어야 한다***.
- **오픈 가중치의 조건**: 다운로드 가능한 버전은 Fish Audio Live 3 기능이 빠져 있고, Fish Audio Community License 적용 — 연 매출 50만 달러 이상 기업의 자체 서버 운영이나 호스팅 서비스 제공에는 별도 라이선스가 필요하다.
- **성능 지표**: τ-Voice 2.0에서 80.7%(공동 1위), Artificial Analysis Speech-to-Speech Index 84.9 — Gemini 4 Live(87)·Grok Voice 3.0(86)에 근소하게 뒤처진다는 독립 집계가 있으며, 과제 완료율이 더 낮아 비용 절감 효과가 상쇄될 수 있다는 지적도 함께 있다.
- **다국어 검증**: 한국어 포함 10개 언어에서 발화 종료·맞장구 감지 성능을 측정했다고 밝혔으나 세부 수치는 Slack 발췌 범위 밖(미확인).

## 인상 깊은 문장

> "Use Realtime1-Mini with your OpenAI Realtime client for $1.20 per conversation hour. Point it at Fish Audio, set a prompt and tools, and stream in the caller's audio." (Fish Audio 공식 페이지, WebSearch 교차확인)

## 댓글

GeekNews 댓글 수는 news.hada.io 접속 차단으로 확인하지 못했다. **출처 한계**: WebSearch로 Fish Audio 공식 페이지·OpenRouter 리스팅을 찾아 가격·라이선스·벤치마크를 교차확인했지만, 경쟁 서비스 가격 비교표는 Fish Audio 자체 마케팅 자료이고 한국어 포함 10개 언어 세부 성능 수치는 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — 턴테이킹을 "확률적으로 미리 준비하고 버린다"는 설계는 에이전트 UX 전반의 패턴

320ms마다 발화 종료를 추정해 답변을 준비했다가 폐기하는 방식은, 느린 지연을 숨기려는 모든 실시간 에이전트가 수렴하는 설계다. [[2026-12-18-gemini-live-duplex-1-realtime-voice]]의 맞장구·끼어들기 구분과 거의 같은 문제를 다른 구현으로 푼 ***동형 사례***다 — 플랫폼(Google)과 오픈 가중치 신생사(Fish Audio)가 같은 주에 같은 UX 문제를 각자 풀었다는 점이 흥미롭다.

### 핵심 전이 2 — 오픈 가중치라는 말의 조건부 성격

"가중치를 공개했다"고 해도 Community License가 매출 기준으로 상용 이용을 제한한다는 점은, [[2026-12-16-ace-music-v1-flash-local-song-generation]]에서 정리한 "코드만 Apache 2.0이고 가중치는 별도 커뮤니티 라이선스"와 같은 계열의 반복 패턴이다. "오픈소스"라는 수식을 볼 때마다 라이선스 조건을 따로 확인해야 한다는 원칙이 다시 확인된다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**: 전화 예약·컨시어지 응대를 음성 에이전트로 대체하려는 경우, 저비용 OpenAI Realtime 호환 옵션이 하나 늘었다는 점은 비교 대상으로 참고할 만하다. 다만 과제 완료율이 더 낮다는 독립 지적이 있어, 가격만 보고 전환하기보다는 실제 예약 변경·취소 같은 복잡한 작업에서 완료율을 직접 검증한 뒤 판단해야 한다.

## 연관 자료
- [[2026-12-18-gemini-live-duplex-1-realtime-voice]] — *같은 날 함께 정리한, 맞장구·끼어들기 구분을 다루는 플랫폼 쪽 모델*
- [[2026-10-24-block-dessa-realtime-voice-ai-no-text]] — *텍스트 경유 없는 실시간 음성 모델이라는 같은 축*
- [[2026-10-21-mistral-voxtral-3-realtime-voice-agent]] — *저비용 실시간 음성 에이전트라는 같은 경쟁 구도*
- [[2026-12-16-ace-music-v1-flash-local-song-generation]] — *"오픈소스"가 코드에만 적용되고 가중치는 별도 라이선스인 같은 패턴*

## 한 달 뒤 회고
*(2027-01-18 즈음 — Realtime1-Mini의 독립 과제 완료율 검증 결과가 나왔는지, CRS 전화 응대 자동화에 저비용 음성 모델 옵션을 실제로 검토했는지 점검.)*

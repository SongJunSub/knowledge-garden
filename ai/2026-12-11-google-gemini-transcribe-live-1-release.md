---
title: "Google, 8시간 녹음용 Gemini Transcribe 1·실시간 통화용 Live 1 출시(GeekNews 경유) — WebSearch로는 8월 공개된 'Gemini 3.5 Transcribe'까지만 교차확인된다"
source_title: "Gemini Transcribe 1 / Gemini Transcribe Live 1 (GeekNews 발췌)"
source_url: "확인 불가 (Google 공식 발표 원문 미확정)"
source_name: "GeekNews 발췌, WebSearch 교차확인(Gemini 3.5 Transcribe까지만 확인)"
referrer_url: "https://news.hada.io/topic?id=38759"
published_at: "확인 불가 (2026-12 초로 추정)"
summarized_at: "2026-12-11"
category: "ai"
tags: ["google", "gemini", "transcribe", "voice-ai", "speech-to-text", "unverified-claim"]
---
# Google, 8시간 녹음용 Gemini Transcribe 1·실시간 통화용 Live 1 출시(GeekNews 경유)

> 출처: 원문 미확정 (GeekNews [id=38759](https://news.hada.io/topic?id=38759) 경유, WebSearch 교차확인) · 정리일 2026-12-11

## 한 줄 요약

**Slack/GeekNews 발췌에 따르면 Google이 실시간 통화용 Gemini Transcribe Live 1과 최대 8시간 녹음을 일괄 처리하는 Gemini Transcribe 1을 출시해 88개 언어와 8kHz 전화 음성까지 지원한다고 전하지만, 이 세션의 WebSearch로는 그 정확한 버전명을 교차확인하지 못했고 대신 2026년 8월 공개된 85개 언어 지원의 'Gemini 3.5 Transcribe'까지만 확인됐다.**

## 핵심 포인트

- **Slack 발췌의 핵심 수치** — 실시간 스트리밍용 Transcribe Live 1은 Voice Arena에서 스트리밍 단어 오류율·개체 인식 정확도 1위, 88개 언어 지원, 8kHz 잡음 전화 음성에서도 짧은 응답·영숫자 코드 인식이 가능하다고 전한다. Transcribe 1은 최대 8시간 녹음을 한 번에 텍스트로 변환하고 단어별 타임스탬프를 제공한다고 전한다.
- **WebSearch로 확인되는 건 "Gemini 3.5 Transcribe"뿐** — 2026년 8월 26일 공개된 Gemini 3.5 Transcribe는 85개 이상 언어를 지원하고, 실시간용 `gemini-3.5-transcribe-live`와 녹음파일용 `gemini-3.5-transcribe` 두 엔드포인트로 나뉜다. FLEURS 벤치마크에서 스트리밍 WER 5.50%, 비스트리밍 5.04%를 기록했다는 보도가 있다.
- **"Transcribe 1"/"Live 1"이라는 버전명, Voice Arena 1위, 88개 언어, 8시간 녹음 — 전부 WebSearch에서 독립 확인 못함** — Google이 정말 번호 체계를 "3.5"에서 "1"로 바꿔 재출시했는지, 아니면 GeekNews 글이 다른 번역·요약 과정에서 버전명을 바꿔 적었는지 이 세션에서는 판별하지 못했다. 녹음 길이도 Gemini 3.5 Transcribe 공식 문서는 "최대 1시간"이라고 명시해 Slack 발췌의 "8시간"과 **8배 차이가 난다** — 둘 중 하나가 틀렸거나, 서로 다른 제품을 가리키고 있을 가능성이 높다.

## 인상 깊은 문장

> "Google today introduced Gemini 3.5 Transcribe as its 'most precise speech-to-text model yet.'" — WebSearch로 확인한 9to5Google 보도(2026-08-26) 요약

## 댓글

**이 노트는 평소보다 출처 한계가 크다.** `news.hada.io`는 ENOTFOUND로 접속 불가했고, Google 공식 발표(`blog.google`)도 WebFetch로 열리지 않았다. WebSearch로 "Gemini Transcribe 1", "Transcribe Live 1", "88개 언어", "8시간 녹음", "Voice Arena" 조합을 여러 차례 검색했지만 **전부 매칭되지 않았고**, 대신 다른 버전명(Gemini 3.5 Transcribe, 2026년 8월)만 반복해서 나왔다. 이 노트의 "핵심 포인트" 1번은 GeekNews/Slack 발췌를 그대로 전달하는 것이고, 검증된 사실이 아니다. hada 댓글 수·HN/Lobsters 큐레이션 여부도 확인 불가.

## 내 생각 · 적용점

### 핵심 전이 — 콜센터 음성 전사 경쟁이 뜨겁고, 숫자 차이는 실사용 전 반드시 재확인해야 한다

[[2026-12-07-mai-transcribe-2-5]], [[2026-12-08-cohere-transcribe-2-nano]], [[2026-10-29-nvidia-nemotron-3-5-transcribe]]는 모두 2026년 하반기에 쏟아진 음성 전사 모델 경쟁 사례들이다. Gemini Transcribe(이름이 무엇이든)도 같은 경쟁에 참여하고 있다는 점은 분명하다. 다만 이 노트처럼 **버전명·수치가 출처마다 어긋나는 경우, 실제 도입 전 반드시 공식 문서에서 재확인**해야 한다는 교훈이 거듭 반복된다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음** — [[2026-12-09-aws-daeryun-law-firm-connect-callcenter]]와 [[2026-11-06-line-premium-call-recording]]이 보여주듯, 전화 채널의 음성 전사·기록은 CRS 콜센터 운영에 직접 연결되는 영역이다. 8kHz 전화망 음성에서도 짧은 응답·숫자 코드(예약번호 등)를 인식한다는 Slack 발췌의 주장이 사실이라면 예약 전화 콜센터 자동 기록·QA에 바로 쓸 수 있다. 다만 이 노트의 핵심 수치가 검증되지 않았으므로, **도입 전 Google 공식 문서에서 정확한 모델명·언어 지원·녹음 길이 한도를 재확인**해야 한다.

## 연관 자료

- [[2026-12-09-aws-daeryun-law-firm-connect-callcenter]] — 계열, 전화 콜센터 기록률을 핵심 KPI로 삼은 선행 사례
- [[2026-11-06-line-premium-call-recording]] — 계열, 통화 녹음·전사 인프라
- [[2026-12-07-mai-transcribe-2-5]] — 계열, 같은 시기 경쟁하는 음성 전사 모델
- [[2026-12-08-cohere-transcribe-2-nano]] — 계열, 같은 시기 경쟁하는 음성 전사 모델

## 한 달 뒤 회고

*(2027-01-11 즈음 — Google 공식 발표 원문을 직접 열어 "Transcribe 1"이라는 버전명이 실재하는지, 8시간 녹음·88개 언어·Voice Arena 1위 수치가 정확한지 재확인.)*

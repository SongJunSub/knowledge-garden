---
title: "Cohere, 한국어 지원 음성 인식 모델 Transcribe 2·Transcribe 2 Nano 가중치 공개(GeekNews 경유) — 모델명 자체를 교차확인하지 못한 채, 또 하나의 받아쓰기 모델이 '세계 1위'를 자처한다"
source_title: "Cohere, 한국어 지원 음성 인식 모델 Transcribe 2와 Nano 가중치 공개"
source_url: "https://news.hada.io/topic?id=38563"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38563&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "확인 불가"
summarized_at: "2026-12-08"
category: "ai"
tags: ["speech-recognition", "cohere", "open-weights", "apache-2-0", "korean-nlp", "출처한계"]
---

# Cohere, 한국어 지원 음성 인식 모델 Transcribe 2·Transcribe 2 Nano 가중치 공개(GeekNews 경유)
> 출처: [Cohere, 한국어 지원 음성 인식 모델 Transcribe 2와 Nano 가중치 공개](https://news.hada.io/topic?id=38563) (GeekNews 경유) · 정리일 2026-12-08

> **출처 한계**: `news.hada.io`와 `cohere.com` 모두 이 환경에서 WebFetch ENOTFOUND로 막혀 원문과 1차 발표를 직접 열지 못했다. WebSearch로 교차확인한 결과 2026년 3월 공개된 `cohere-transcribe-03-2026`(2B 파라미터, Apache 2.0, 14개 언어, Hugging Face Open ASR Leaderboard 1위, WER 5.42%)만 확인됐고, 이번 Slack 발췌가 말하는 "Transcribe 2"·"Transcribe 2 Nano"라는 이름이나 구체 수치(WER 4.39%, Nano 4.5억 파라미터)는 어떤 검색 결과에서도 찾지 못했다. 같은 모델 계열의 후속 버전일 가능성이 높지만 이 세션에서는 확정할 수 없다.

## 한 줄 요약

**Cohere가 14개 언어(한국어 포함)를 지원하는 음성 인식 모델 Transcribe 2와 경량화 버전 Transcribe 2 Nano를 Apache 2.0으로 공개했다고 Slack 발췌는 전하지만, 이 세션에서는 모델명과 핵심 수치를 1차 소스로도 WebSearch로도 교차확인하지 못했다.**

## 핵심 포인트

- Slack 발췌에 따르면 Cohere가 **Transcribe 2와 Transcribe 2 Nano**를 Apache 2.0으로 공개했으며, 한국어 포함 **14개 언어**를 지원하고 ***기기 내 실행과 자체 클라우드 배포***가 가능하다고 함
- Transcribe 2는 공개 당시 **Hugging Face Open ASR Leaderboard**의 영어·다국어 평가에서 가중치 공개 모델 중 1위, 영어 7개 데이터셋 평균 단어 오류율 ***4.39%***로 기존 Transcribe보다 1.87%포인트 낮다고 주장
- Transcribe 2 Nano는 ***4억 5,000만 매개변수***로 기존 Transcribe의 약 4분의 1 크기에서 비슷한 정확도를 달성했고, 영어 평가에서 ElevenLabs Scribe v3·Mistral Voxtral Mini Transcribe 3보다 낮은 오류율을 기록했다고 함
- WebSearch 교차확인 결과: 찾을 수 있는 건 2026년 3월 공개된 `cohere-transcribe-03-2026`(2B 파라미터, Apache 2.0, 14개 언어, Open ASR Leaderboard 1위, WER 5.42%)뿐이었다. 이름("Transcribe 2")과 수치(WER 4.39%)가 모두 다르다 — ***같은 모델 계열의 자연스러운 다음 버전일 가능성이 높지만, 교차확인 범위 안에서는 확정할 수 없다***

## 인상 깊은 문장

> (원문 미열람. Slack 발췌: "Transcribe 2는 공개 당시 Hugging Face Open ASR Leaderboard의 영어와 다국어 평가에서 가중치 공개 모델 중 1위를 기록함")

## 댓글

GeekNews 댓글 수·HN/Lobsters 큐레이션 여부 확인 불가(원문 접속 차단). **정직성 노트**: 이 노트의 핵심 수치는 전부 Cohere 자체 발표(추정)에 기반한 벤더 주장이며, 모델명조차 독립적으로 확인하지 못했다는 점에서 이번 배치에서 가장 출처가 약한 노트다.

## 내 생각 · 적용점

### 핵심 전이 — 받아쓰기 모델 계열의 "벤더 주장 대 독립 확인" 패턴이 이번엔 모델명 자체까지 흔들렸다

[[2026-12-07-mai-transcribe-2-5]]에서 이미 "자사 발표 수치와 제3자 리더보드 결과 사이 격차"를 짚었는데, 이번엔 한 단계 더 나아가 ***모델이 발표된 이름 그대로 실재하는지조차*** 확인하지 못했다. [[2026-08-28-gemini-35-transcribe]], [[2026-10-29-nvidia-nemotron-3-5-transcribe]]까지 더하면 받아쓰기 모델 발표가 몇 달 간격으로 쏟아지는데, 매번 "세계 최고"를 자처하고 그중 상당수를 이 세션이 1차로 검증하지 못한다는 사실 자체가 패턴이다 — **받아쓰기 모델 뉴스는 교차확인 성공률이 유독 낮은 카테고리로 다뤄야 한다.**

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(모델 실체 불확실로 제한적). Transcribe 2/Nano가 발표대로 작동한다면, [[2026-12-07-mai-transcribe-2-5]]에서 이미 정리한 콜센터 VOC 분석·화자분리 적용 시나리오가 그대로 적용된다 — 다국어 투숙객 응대 받아쓰기, Nano 경량 모델은 온프레미스·엣지 배포 비용 절감에 유리할 수 있다. 다만 모델 실체를 확인하지 못했으므로, 실제 도입 검토 전에 Cohere 공식 채널에서 1차 확인이 필요하다.

## 연관 자료

- [[2026-12-07-mai-transcribe-2-5]] — 같은 받아쓰기 모델 계열, "벤더 주장 대 제3자 평가" 격차를 먼저 짚은 노트
- [[2026-08-28-gemini-35-transcribe]] — 같은 계열, 벤더별 "세계 최고" 주장 비교 축
- [[2026-10-29-nvidia-nemotron-3-5-transcribe]] — 같은 계열

## 한 달 뒤 회고

2027-01-08 즈음 — Cohere Transcribe 2/Nano의 실존과 정확한 이름·수치를 공식 채널이나 Hugging Face에서 확인했는지, 독립 리더보드 순위가 어떻게 나왔는지 점검한다.

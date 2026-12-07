---
title: "MAI Transcribe 2.5 (Microsoft) — 1시간 통화를 6초에 받아쓰고, 제품명 1만 개를 미리 알려주면 틀리지 않는다"
source_title: "MAI Transcribe 2.5"
source_url: "https://ai.azure.com/catalog/models/MAI-Transcribe-2.5"
source_name: "Microsoft (MAI 팀, Azure AI Foundry 카탈로그)"
referrer_url: "https://news.hada.io/topic?id=38455"
published_at: "2026-12-07 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-07"
category: "ai"
tags: ["microsoft", "speech-to-text", "speaker-diarization", "voice-ai", "출처한계"]
---
# MAI Transcribe 2.5 (Microsoft)
> 출처: [MAI Transcribe 2.5](https://ai.azure.com/catalog/models/MAI-Transcribe-2.5) (Microsoft, Azure AI Foundry) · 정리일 2026-12-07

## 한 줄 요약

**Microsoft가 65개 언어를 자동 감지하고 화자를 구분하며, 요청당 최대 1만 개 용어를 미리 알려주면 인식에 반영하는 받아쓰기 모델 MAI Transcribe 2.5를 공개했다 — 회의·통화처럼 전문 용어와 잡음이 섞인 음성이 주 타깃이다.**

## 핵심 포인트

- 회의나 통화 녹음에서 ***누가 무슨 말을 했는지 구분해 텍스트로 옮기는*** Microsoft의 음성 모델로, 화자 분리 성능과 처리 속도를 개선함
- 전문 용어, 잡음이 있는 통화, 여러 사람이 참여하는 회의처럼 ***단어 하나하나가 중요한 작업***을 대상으로 설계됨
- ***한국어를 포함한 65개 언어***와 자동 언어 감지를 지원하며, 이전 모델 대비 ***단어 오류율이 상대적으로 23% 줄어듦***
- ***키워드 바이어싱***으로 제품명이나 의약품명처럼 잘못 알아듣기 쉬운 용어를 요청당 ***최대 1만 개까지*** 인식에 반영할 수 있음(재학습 불필요)
- WebSearch 교차확인 결과: Microsoft는 복잡한 회의에서 ***화자 분리 오류율을 전작 대비 66% 줄였다***고 주장하나, 제3자 리더보드(DavidAI)에서는 ***3위권***으로 평가돼 자사 발표와 독립 평가 사이에 차이가 있음. 가격은 음성 1시간당 $0.10이며 현재 Azure Speech를 통해 퍼블릭 프리뷰로 제공됨

## 인상 깊은 문장

> "MAI-Transcribe-2는 세계에서 가장 빠르고 정확하며 저렴한 음성 인식 모델이다." (Microsoft 공식 발표 문구, WebSearch 교차확인 — 자사 주장이므로 액면 그대로 받아들이지 않는다)

## 댓글

GeekNews 원문(id=38455)은 news.hada.io WebFetch 접근 차단으로 읽지 못했다. microsoft.ai 도메인도 이 환경에서 WebFetch ENOTFOUND로 막혀, Azure 카탈로그·Microsoft 발표 원문을 직접 읽지 못하고 WebSearch 교차확인(Azure 카탈로그 설명, Windows Report, AlphaSignal, Product Hunt 등 2차 보도)으로만 수치를 확인했다. **출처 한계**: 23% 단어 오류율 감소, 66% 화자분리 오류율 감소는 모두 Microsoft 자체 발표 수치이고, 독립 평가(DavidAI 리더보드)에서는 "3위권"이라는 결과가 나와 자사 발표만큼 압도적이지 않을 가능성이 있다. hada.io 댓글 수·HN/Lobsters 큐레이션 여부는 미확인.

## 내 생각 · 적용점

- **전이 1 — 음성 모델 계열 노트와 나란히 놓고 "주장 대 독립평가" 격차를 비교 습관화**: [[2026-08-28-gemini-35-transcribe]], [[2026-10-29-nvidia-nemotron-3-5-transcribe]]와 같은 받아쓰기 모델 계열 노트들이 이미 이 가든에 있다 — 벤더마다 "세계 최고"를 주장하는 패턴이 반복되므로, 이번처럼 제3자 리더보드 결과를 같이 확인하는 습관이 이 계열 전체에 적용할 원칙이 된다.
- **전이 2 — 키워드 바이어싱은 "재학습 없는 도메인 적응"의 실용적 예시다**: 요청당 1만 개 용어를 미리 주입해 고유명사 오인식을 줄이는 방식은, LLM 프롬프트에 few-shot/용어집을 넣어 성능을 보정하는 방식과 같은 원리다. Claude를 쓸 때도 특정 도메인 고유명사(제품명, 지명)를 시스템 프롬프트에 미리 나열해두는 게 비슷한 효과를 낼 수 있다는 점을 상기시킨다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음. 호텔 콜센터·프런트 통화(예약 변경, 민원, 다국어 투숙객 문의)를 받아쓰기해 VOC(Voice of Customer) 분석이나 통화품질 모니터링에 쓰는 시나리오에 이 모델의 세 가지 특성이 직접 들어맞는다 — ***(1)*** 65개 언어 자동 감지는 다국적 투숙객 응대에, ***(2)*** 화자 분리는 상담원-고객 발화를 구분해 응대 스크립트 준수 여부를 자동 분석하는 데, ***(3)*** 키워드 바이어싱은 호텔명·객실 타입·멤버십 등급 같은 도메인 고유명사를 최대 1만 개까지 미리 등록해 오인식을 줄이는 데 쓸 수 있다. [[2026-11-06-line-premium-call-recording]]이 다룬 "통화 녹음 아키텍처"와 결합하면, 콜센터 통화 → 녹음 → 받아쓰기 → VOC 분석까지의 파이프라인을 그릴 수 있다.

## 연관 자료

- [[2026-08-28-gemini-35-transcribe]] — 같은 받아쓰기 모델 계열, 벤더별 "세계 최고" 주장 비교 축
- [[2026-10-29-nvidia-nemotron-3-5-transcribe]] — 같은 받아쓰기 모델 계열
- [[2026-11-06-line-premium-call-recording]] — 통화 녹음 아키텍처(온디바이스 STT, 단일 파일 구조), 이 모델을 실제 콜센터 파이프라인에 넣을 때의 참고점

## 한 달 뒤 회고

2027-01-07 즈음 — MAI Transcribe 2.5가 퍼블릭 프리뷰에서 정식 출시로 전환됐는지, 독립 리더보드(DavidAI 등) 순위가 변동했는지, 한국어 화자분리 성능에 대한 실사용 리뷰가 나왔는지 점검한다.

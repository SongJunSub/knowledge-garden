---
title: "Mirage, 51M 파라미터를 2비트로 욱여넣은 22MB 온디바이스 비전 모델 (Cactus Compute) — 벤치마크 수치보다 '라틴 문자 밖은 아직 약하다'는 조기 사용자 피드백이 더 정직한 평가다"
source_title: "Mirage"
source_url: "https://github.com/cactus-compute/cactus"
source_name: "GitHub(cactus-compute/cactus) 직접 확인 + 2차 보도(alphasignal.ai 등, WebSearch 경유) 교차확인"
referrer_url: "https://news.hada.io/topic?id=39650"
published_at: "확인 불가 (2차 보도마다 2026-11-06 / 2026-12-06으로 엇갈림)"
summarized_at: "2026-12-25"
category: "ai"
tags: ["vision-model", "on-device", "ocr", "quantization", "edge-ai", "cactus-compute", "mirage"]
---

# Mirage, 51M 파라미터를 2비트로 욱여넣은 22MB 온디바이스 비전 모델 (Cactus Compute)

> 출처: [Mirage](https://github.com/cactus-compute/cactus) (GitHub, cactus-compute/cactus) 외 alphasignal.ai 등 2차 보도 · GeekNews 경유(news.hada.io/topic?id=39650) · 정리일 2026-12-25
>
> **출처 한계.** `news.hada.io`·`huggingface.co`(모델 카드가 있을 법한 곳)·`mixpeek.com`·`zeli.app` 모두 이 세션에서 WebFetch가 egress 차단으로 막혔다. 저장소 `github.com/cactus-compute/cactus`는 직접 열람해 라이선스·API·작업 범위는 1차 확인했지만, ***파라미터 수(51.3M)·양자화 방식(2비트, 임베딩/라우팅은 4비트)·파일 크기(21.6MB)·기기별 속도(74ms/107ms)는 모두 GitHub 저장소 루트 페이지에 나오지 않아 2차 보도(WebSearch 경유)에만 의존***한다. 발행일도 보도마다 2026-11-06·2026-12-06으로 엇갈려 확정하지 못했다.

## 한 줄 요약

**Mirage는 사진 한 장에서 장면 설명·객체 탐지·세그멘테이션·OCR·공간 관계·구조화된 판단까지 한 번의 forward pass로 반환하는 약 22MB짜리 온디바이스 비전 모델이지만, 속도·압축률 수치는 전부 벤더 자체 발표이고 조기 사용자들은 "OCR이 라틴 문자 밖에서는 약하다"는 반대 증거를 이미 내놓고 있다.**

## 핵심 포인트

- **극단적 압축(2차 보도)** — 약 51.3M 파라미터 모델을 대부분 ***2비트 양자화***(임베딩·라우팅 행렬은 4비트, 일부 민감 레이어는 16비트 유지)해 전체 파일을 약 21.6MB로 압축했다고 전해진다.
- **6개 작업을 한 번에(1차 확인 가능 부분)** — GitHub README는 "Mirage describes images and extracts structured data"라고 소개하며, `cactus.Mirage().describe("photo.png")` 한 줄로 장면 설명·구조화 데이터 추출을 수행한다. 2차 보도는 여기에 객체 탐지(사각형/픽셀 단위 윤곽)·OCR·공간 관계·구조화된 결정까지 포함된다고 덧붙인다.
- **속도 주장(벤더 자체, 미확인)** — Samsung Galaxy S26 NPU에서 74ms, CPU에서 107ms, 완전 온디바이스 처리라고 Cactus는 주장한다.
- **OCR은 라틴 문자 7개 언어로 한정** — 영어·독일어·프랑스어·스페인어·이탈리아어·네덜란드어·폴란드어만 지원(Slack 봇 발췌로 확인). ***비라틴 문자(한글 포함)는 지원 대상이 아니다.***
- **"OCR awful" — 조기 사용자 반례** — 2차 보도에 따르면 악센트 있는 라틴 단어에서 조기 테스터가 8개 중 0개를 맞혔다는 보고가 있고, 한 Hacker News 댓글은 OCR을 "awful"이라고 평했다(출처 1인 일화, 과장 가능성 있음 — 그대로 남긴다).
- **벤치마크 설계 자체의 결함(2차 보도)** — 공개된 VQAv2 점수는 Mirage 자신이 아니라 ***Mirage가 뱉은 JSON 출력을 별도 텍스트 모델이 읽어서 답하는 과정***을 측정한 것이라, Mirage의 비전 능력을 직접 재는 표준 탐지·OCR·세그멘테이션 벤치마크는 아직 없다고 전해진다.
- **1차 확인: 라이선스·파인튜닝** — Apache 2.0(사전 빌드 런타임 바이너리 포함), `cactus mirage finetune` 명령으로 자체 이미지 학습이 가능하다(단, `cactus-compute[train]` 설치 필요).

## 인상 깊은 문장

> "Mirage describes images and extracts structured data." (GitHub `cactus-compute/cactus` README, 직접 확인)

## 댓글

**hada 댓글 수 확인 불가**(news.hada.io 차단). 2차 보도 경유로 확인된 Hacker News 반응 중 하나는 OCR 품질에 부정적("awful")이었다 — 벤더의 압축률·속도 자랑과 조기 사용자 체감 사이에 간극이 있을 수 있다는 점을 정직하게 남긴다.

## 내 생각 · 적용점

### 핵심 전이 1 — "긴 문서용 OCR" vs "초경량 단일 이미지용 OCR", 같은 장르의 반대 극단

[[2026-10-28-unlimited-ocr-2-multipage-document-parsing]]은 수백 페이지짜리 긴 문서를 페이지 간 문맥을 이어 파싱하는 데 집중한 Baidu의 OCR 모델이었다. Mirage는 정반대 극단 — ***단일 이미지, 22MB, 모바일 NPU 74ms***에 맞춘 극단적 경량화다. 같은 "OCR/문서 파싱" 장르가 "얼마나 길게"와 "얼마나 가볍게"라는 서로 다른 축으로 분화하고 있다.

### 핵심 전이 2 — 벤치마크 자체의 설계 결함을 숨기지 않는 보도

VQAv2 점수가 Mirage 자체가 아니라 "JSON 출력을 읽는 별도 텍스트 모델"을 측정했다는 지적은, 이 가든이 반복해서 짚어온 "벤더가 내놓는 벤치마크 수치는 채점 설계 자체를 먼저 따져야 한다"는 원칙과 같은 결이다. [[2026-12-18-muse-ember-1-1-lightweight-multimodal]]도 "토큰 30% 인하·벤치마크 12/13 승리" 뒤에 1개 패배가 숨어 있었던 사례였다 — 경량 모델 발표에서 전수 비교보다 유리한 지표만 강조하는 패턴이 이번에도 반복된다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 22MB라는 크기는 키오스크·태블릿 같은 엣지 디바이스에 탑재하기에 매력적이고, 호텔 객실·시설 사진에서 가구·어메니티를 자동 인식하는 PoC에는 시도해볼 만하다. 다만 ***OCR이 라틴 문자 7개 언어로 한정***되어 한글 영수증·안내문·신분증 OCR 같은 국내 CRS의 핵심 시나리오에는 직접 적용이 어렵고, 벤치마크 수치 전부가 벤더 자체 발표라는 점도 감안해야 한다. "경량 온디바이스 비전 모델이 실용적 OCR 단계까지 왔는지"는 비라틴 문자 지원이 붙기 전까지는 보수적으로 봐야 한다.

## 연관 자료

- [[2026-10-28-unlimited-ocr-2-multipage-document-parsing]] — 같은 OCR/문서 파싱 장르의 반대 극단(긴 문서 vs 초경량 단일 이미지).
- [[2026-12-18-muse-ember-1-1-lightweight-multimodal]] — "유리한 지표만 강조하는" 경량 모델 발표 패턴의 또 다른 사례.

## 한 달 뒤 회고

- 2027-01-25 즈음: `huggingface.co` 모델 카드 접근이 가능해졌다면 파라미터·양자화·속도 수치를 1차 확인하고, 비라틴 문자(특히 한글) OCR 지원 로드맵이 생겼는지, VQAv2 외에 Mirage 자체를 직접 재는 벤치마크가 나왔는지 확인.

---
title: "IBM Granite Docling V2 공개, 22억 파라미터로 문서 구조까지 통째로 추출하는 경량 비전 모델 (IBM 공식/MarkTechPost 교차확인) — Markdown이 버리는 레이아웃을 DocLang이 지킨다"
source_title: "IBM Granite-Docling: End-to-end document understanding with one tiny model"
source_url: "https://ibm.com/new/announcements/granite-docling-end-to-end-document-conversion"
source_name: "IBM 공식 발표, MarkTechPost·Unite.ai 교차확인 (이 세션 WebFetch ENOTFOUND로 원문 직접 열람 못함)"
referrer_url: "https://news.hada.io/topic?id=39386"
published_at: "2026-11-30~12-02(추정, 보도마다 날짜 불일치)"
summarized_at: "2026-12-21"
category: "ai"
tags: ["ibm", "granite-docling", "document-parsing", "ocr", "vision-language-model", "doclang", "apache-2.0", "출처한계"]
---

# IBM Granite Docling V2 공개, 22억 파라미터로 문서 구조까지 통째로 추출하는 경량 비전 모델 — Markdown이 버리는 레이아웃을 DocLang이 지킨다

> 출처: [IBM Granite-Docling: End-to-end document understanding with one tiny model](https://ibm.com/new/announcements/granite-docling-end-to-end-document-conversion) (IBM) · 정리일 2026-12-21
>
> **출처 한계**: `ibm.com` 원문은 이 세션에서 egress 차단(ENOTFOUND)으로 직접 열람하지 못했다. MarkTechPost·Unite.ai 등 독립 매체 보도와 기술 보고서로 교차확인했고, 정확한 공개일과 세부 아키텍처 수치(디코더 레이어 축소 방식 등)는 출처마다 엇갈린다.

## 한 줄 요약

**IBM이 22억·5억 파라미터 두 종의 경량 비전-언어 모델 Granite Docling V2를 공개했다. 페이지 이미지를 입력하면 Markdown처럼 레이아웃을 버리지 않고, 요소 종류·위치·읽는 순서·표 구조까지 보존하는 XML 기반 마크업 DocLang으로 변환한다.**

## 핵심 포인트

- **DocLang vs Markdown/HTML** — Markdown·HTML은 레이아웃·요소 종류 정보를 버리지만, DocLang은 각 요소의 종류·위치·읽는 순서를 그대로 남긴다. IBM·NVIDIA·Red Hat·ABBYY·HumanSignal이 참여한 LF AI & Data 산하 워킹그룹이 만든 개방 포맷.
- **아키텍처(2B)** — SigLIP2 비전 인코더 + Granite 4.0 디코더. 출처에 따라 "디코더를 40층에서 24층으로 가지치기"했다는 설명과 "Granite 4.0 1B를 가지치기·증류했다"는 설명이 갈린다 — 공식 모델카드로 재확인 필요.
- **성능(자체 보고)** — 페이지 콘텐츠 1-NED 95.8%(차순위 93.5%). 단, IBM이 ground truth를 DocLang으로 변환하고 자체 스코어러를 적용한 측정이라 **원 벤치마크 리더보드와 직접 비교 불가**.
- **알려진 한계** — 매우 작고 밀집된 텍스트에서 글자·줄 누락, 나란히 놓인 표를 하나로 합쳐버리는 경우, 손글씨와 토크나이저에 없는 문자에 취약.
- **라이선스·계보** — 둘 다 Apache 2.0. DocTags를 쓰던 전작 Granite-Docling-258M의 후속작.

## 인상 깊은 문장

> "Markdown과 HTML은 레이아웃과 요소 종류를 버리지만, DocLang은 각 요소의 종류·위치·읽는 순서를 보존한다." (IBM 공식 설명 취지, 2차 보도 재인용)

## 댓글

GeekNews 원문의 hada 댓글 수·HN 큐레이션 여부는 Slack 발췌가 중간에 끊겨 확인하지 못했다. IBM 공식 발표와 MarkTechPost·Unite.ai 보도로 아키텍처·라이선스는 교차확인했지만, 공개일과 디코더 축소 방식 세부는 출처마다 다르다는 점을 그대로 밝힌다. 벤치마크 95.8% 수치도 IBM 자체 측정 방식이라는 전제를 빼고 인용하면 과장이 된다.

## 내 생각 · 적용점

### 핵심 전이 1 — 경량 문서 파싱 모델 소형화 흐름의 연속

[[2026-12-17-llamaindex-ocria-nano-cpu-document-parsing]]이 CPU 전용 3,200만 파라미터로 "더 작게"를 추구했다면, Granite Docling은 GPU 22억 파라미터로 "구조 보존을 더 정교하게"를 추구한다. 방향은 다르지만 둘 다 "문서 파싱 모델을 범용 LLM에서 분리해 전용 소형 모델로 처리"한다는 같은 전략이다.

### 핵심 전이 2 — 변환과 검증은 다른 문제라는 원칙과 직결

[[2026-11-17-bespin-ai-ready-data-document-conversion-validation]]의 "실행 성공과 품질 통과는 다른 질문"이라는 핵심 주장이, Granite Docling의 알려진 한계(밀집 텍스트 누락, 표 병합 오류)와 정확히 맞물린다. **구조를 보존하는 모델이 나왔다고 검증 레이어가 불필요해지는 건 아니다** — 오히려 DocLang처럼 구조가 복잡해질수록 검증 대상도 늘어난다.

### 핵심 전이 3 — 경쟁사들의 포맷 표준 협력

IBM·NVIDIA·Red Hat·ABBYY·HumanSignal이 경쟁 관계이면서도 DocLang이라는 공통 포맷에는 함께 참여했다. 모델 경쟁(성능·라이선스)과 인프라 표준화(포맷·스키마)를 분리해서 보면, 표준 협력이 오히려 각자의 모델 경쟁을 더 쉽게 만든다는 패턴으로 읽을 수 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음.** 예약 바우처, 여행사 발행 영수증, 팩스로 들어오는 단체 예약 확인서, 계약서처럼 "표와 레이아웃이 곧 의미"인 문서를 구조 그대로 텍스트화하는 과제에 정확히 들어맞는다. 다만 DocLang의 알려진 한계(밀집 텍스트 누락, 표 병합 오류, 손글씨 취약)를 감안하면, 자동 변환 결과를 전량 신뢰하지 말고 [[2026-11-17-bespin-ai-ready-data-document-conversion-validation]]식 검증 레이어를 반드시 같이 둬야 한다.

## 연관 자료

- [[2026-12-17-llamaindex-ocria-nano-cpu-document-parsing]] — 같은 경량화 방향, 타깃 하드웨어(CPU vs GPU)가 다름
- [[2026-11-17-bespin-ai-ready-data-document-conversion-validation]] — 변환 다음 단계인 검증, CRS 적용의 핵심 보완점

## 한 달 뒤 회고

*(2027-01-21 즈음 — Hugging Face 공식 모델카드로 아키텍처·공개일 수치를 재확인했는지, 예약 바우처/계약서 변환 PoC를 실제로 시도해봤는지, 검증 레이어 없이 결과를 신뢰한 적은 없었는지 기록.)*

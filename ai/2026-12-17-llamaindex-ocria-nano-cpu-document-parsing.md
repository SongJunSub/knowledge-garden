---
title: "LlamaIndex OCRia-nano-1.5 - GPU 없이 CPU에서 실행하는 3,200만 파라미터 문서 인식 모델 (LlamaIndex 공식 블로그 교차확인) — 더 커지고 더 정확해졌지만 속도는 오히려 전작보다 살짝 느려졌다"
source_title: "Introducing OCRia-nano-1.5"
source_url: "https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5"
source_name: "LlamaIndex 공식 블로그, AlphaSignal/Unite.ai 교차확인"
referrer_url: "https://news.hada.io/topic?id=39147"
published_at: "확인 불가"
summarized_at: "2026-12-17"
category: "ai"
tags: ["ocr", "document-parsing", "cpu-inference", "llamaindex", "liteparse", "lightweight-model"]
---

# LlamaIndex OCRia-nano-1.5 - GPU 없이 CPU에서 실행하는 3,200만 파라미터 문서 인식 모델

> 출처: [Introducing OCRia-nano-1.5](https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5) (LlamaIndex 공식 블로그), AlphaSignal·Unite.ai 교차확인 · 정리일 2026-12-17
>
> **출처 한계**: `llamaindex.ai`는 이 세션에서 WebFetch ENOTFOUND로 직접 열람하지 못했지만, WebSearch로 여러 2차 매체(AlphaSignal, Unite.ai, letsdatascience, 한글 리뷰 tilnote.io)의 수치가 서로 일치하는 것을 확인했다. 모든 벤치마크 수치는 **LlamaIndex 자체 공개 평가**이며, 한글 리뷰도 "독립 검증은 아직 없다"고 명시한다.

## 한 줄 요약

**LlamaIndex가 GPU 없이 일반 CPU에서 PDF·스캔 문서를 파싱하도록 설계한 3,200만 파라미터 경량 OCR 파이프라인 OCRia-nano-1.5를 공개했다 — 전작(OCRia-nano-1, 810만 파라미터) 대비 파라미터를 4배 가까이 늘려 정확도를 높였지만, 처리 속도는 16 vCPU 기준 초당 26.4페이지로 전작(27.8페이지)보다 오히려 살짝 느려졌다 — "더 크고 정확하게" 축으로 전작의 "더 작고 빠르게" 축을 일부 희생한 트레이드오프다.**

## 핵심 포인트

- **CPU 전용 설계, LiteParse 엔진** — GPU 없이 일반 CPU에서 동작하도록 `LiteParse` 엔진 위에 만들어졌다. 설치는 `pip install -U liteparse`, 모델 다운로드는 `lit models pull ocria-nano`, 실행은 `lit parse my_doc.pdf` 세 단계로 끝난다.
- **구조 — OCR + LayoutNet + 전용 CJK 모델** — 문자 영역 감지·인식을 담당하는 OCR 모델에 표·레이아웃을 분석하는 LayoutNet을 결합했고, 한국어·중국어·일본어 인식을 위한 별도의 518만 파라미터 CJK 전용 모델을 포함한다.
- **출력 — 텍스트 병합 + 위치 정보 포함 Markdown/JSON** — PDF에 이미 포함된 텍스트와 OCR 결과를 병합하고, 각 요소의 위치 정보를 포함한 Markdown이나 JSON으로 변환한다.
- **전작 대비 트레이드오프가 분명하다** — 1.0(810만 파라미터)에서 1.5(3,200만 파라미터)로 거의 4배 커지며 정확도는 올랐다고 LlamaIndex는 주장하지만, 처리량은 16 vCPU·32GiB 기준 **초당 26.4페이지로 전작의 27.8페이지보다 소폭 하락**했다 — "속도 향상"이 아니라 "정확도를 위해 속도를 일부 내준" 세대교체다.
- **라이선스 제약 — 상업적 경쟁 서비스 금지** — Unite.ai에 따르면 이 모델로 경쟁 문서 파싱/OCR/추출 서비스를 제공하는 것은 매출·투자 규모와 무관하게 연구 목적 외에는 금지되며, 별도 상업 라이선스를 LlamaIndex와 체결해야 한다. **CRS에 내재화해 자사 서비스로만 쓰는 것과, 이를 상품화해 재판매하는 것은 라이선스상 완전히 다른 문제**라는 뜻이다.

## 인상 깊은 문장

> (LlamaIndex 블로그 요지, AlphaSignal·Unite.ai 교차확인) "OCRia-nano-1.5 parses 26.4 pages per second on a 16-core CPU" — GPU 없이도 초당 26페이지대 처리량을 낸다는 것이 이 모델의 핵심 주장이다.

## 댓글

**댓글 수 미확인**(news.hada.io 접속 차단). 벤치마크 수치는 전부 LlamaIndex 자체 발표이고, 한글 리뷰(tilnote.io)도 "독립 검증은 아직 없다"고 명시한다 — "26.4페이지/초"라는 숫자를 그대로 신뢰하기보다, 자사 문서 특성(스캔 품질·언어 혼합 비율)으로 직접 벤치마크해봐야 한다.

## 내 생각 · 적용점

### 핵심 전이 1 — OCR 모델 경쟁은 "빠르게"·"길게"에 이어 "가볍게"라는 세 번째 축으로 분기한다

이 가든은 이미 [[2026-09-20-jina-ocr-v1-low-budget-gpu-document-parsing]](저가형 GPU에서의 속도 경쟁)과 [[2026-10-28-unlimited-ocr-2-multipage-document-parsing]](긴 문서 처리 경쟁)에서 "OCR 모델 경쟁이 서로 다른 제약을 각자 풀고 있다"고 짚은 바 있다. OCRia-nano-1.5는 **세 번째 축 — "GPU 자체가 없는 환경에서 돌리기"** — 를 보여준다. 세 글을 나란히 보면 2026년 하반기 OCR 모델 생태계는 (1)저가 GPU에서 빠르게, (2)긴 문서를 끊김 없이, (3)GPU 없이 CPU로 — 서로 겹치지 않는 세 방향으로 전문화되고 있다. 아직 세 축을 동시에 만족하는 모델은 가든에 등장하지 않았다.

### 핵심 전이 2 — "검증"도 OCR의 일부라는 관점

[[2026-11-17-bespin-ai-ready-data-document-conversion-validation]]이 강조한 "문서 변환 결과의 검증"이라는 관점과 겹쳐 보면, OCRia-nano-1.5처럼 가벼운 모델을 CRS 운영에 쓸 때는 "파싱이 됐다"와 "파싱이 정확하다"를 구분해야 한다 — 특히 라이트 모델일수록 복잡한 표·다단 레이아웃에서 오류가 날 가능성이 상대적으로 높으므로, 저비용 1차 파싱 뒤에 핵심 필드(금액, 날짜, 예약번호 등)만 별도 검증 단계를 거치는 2단계 파이프라인이 현실적이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(구체적)**: 호스피탈리티 업무에서 반복적으로 처리하는 계약서·인보이스·영수증·바우처·여권 스캔본 등은 전부 "GPU 없이도 저렴하게 1차 파싱"하기 좋은 대상이다. CRS 서버 인프라에 별도 GPU 없이도 기존 CPU 자원으로 OCRia-nano-1.5류 모델을 내재화해 다음 용도에 쓸 수 있다: ① 고객 제출 바우처/영수증의 금액·날짜 자동 추출, ② 계약서 검토 시 핵심 조항(요율, 기간)의 1차 추출, ③ 여러 언어(한국어·중국어·일본어 CJK 모델 포함)가 섞인 아시아 지역 호텔 체인 문서의 다국어 처리. 다만 라이선스상 "자사 서비스 내재화"와 "이를 상품화해 재판매"는 다르므로, 고객사에 OCR 기능을 별도 유상 서비스로 제공할 계획이라면 LlamaIndex와 상업 라이선스를 먼저 확인해야 한다.

## 연관 자료

- [[2026-09-20-jina-ocr-v1-low-budget-gpu-document-parsing]] — *OCR 모델 경쟁의 "속도" 축 — 저가 GPU에서 빠르게*
- [[2026-10-28-unlimited-ocr-2-multipage-document-parsing]] — *OCR 모델 경쟁의 "길이" 축 — 긴 문서를 끊김 없이*
- [[2026-11-17-bespin-ai-ready-data-document-conversion-validation]] — *"파싱됐다"와 "파싱이 정확하다"를 구분하는 검증 관점*

## 한 달 뒤 회고

*(2027-01-17 즈음 — 온다 CRS에 OCRia-nano류 경량 OCR 모델을 계약서/바우처 1차 파싱 파일럿으로 실제 검토했는지, 상업 라이선스 조건을 확인했는지 기록.)*

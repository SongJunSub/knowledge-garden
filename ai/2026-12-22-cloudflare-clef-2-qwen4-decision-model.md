---
title: "Cloudflare Clef-2 — Qwen4 기반 2세대 오픈웨이트 의사결정 모델, '오픈'의 경계는 여전히 모호하다"
source_title: "Introducing Clef 2"
source_url: "https://blog.cloudflare.com/clef-2/"
source_name: "Cloudflare Blog"
referrer_url: "https://news.hada.io/topic?id=39468"
published_at: "2026-12-12"
summarized_at: "2026-12-22"
category: "ai"
tags: ["cloudflare", "decision-model", "open-weight", "qwen4", "workers-ai"]
---

# Cloudflare Clef-2

> 출처: [Introducing Clef 2](https://blog.cloudflare.com/clef-2/) (Cloudflare Blog, 2026-12-12 추정) · GeekNews 경유 · 정리일 2026-12-22
>
> **출처 한계.** `news.hada.io`, `blog.cloudflare.com` 모두 egress 차단으로 직접 읽지 못했다. MarkTechPost(2026-12-12), fosspost, explainx.ai 등 2차 보도로 교차확인했지만 **핵심 수치가 출처마다 불일치**한다: Slack 발췌는 기반 모델을 "Qwen4-35B-A3B"로 적었으나, 복수의 2차 보도는 "57B 파라미터 MoE"라고 적는다. 어느 쪽이 맞는지, 혹은 둘 다 다른 변형(A3B가 활성 파라미터 3B를 뜻하는 MoE 표기라면 57B는 전체 파라미터일 가능성)인지 공식 모델 카드 없이는 확정 못한다.

## 한 줄 요약

**Clef-2는 텍스트를 생성하지 않고 "선택지별 확률"만 반환하는 경량 판단 전용 모델로, 저지연 자동화에 특화됐다는 포지셔닝이다.**

## 핵심 포인트

- 텍스트·JSON·이미지·동영상(최대 32장/요청)을 입력받아 모든 질문·선택지를 한 번에 평가하는 구조 — 자유 형식 텍스트 생성이나 응답 파싱 과정이 없다.
- 선택지별 확률, 신뢰도, 등급별 예상 점수를 직접 반환하므로, 도구 호출 판단·모델 라우팅·고객 문의 분류·보안 사고 대응 자동화 같은 용도에 맞춰졌다.
- Apache 2.0 라이선스로 Hugging Face에 가중치 공개, Workers AI에서 ***토큰당 $0.24/백만***로 호스팅 가능하다고 2차 보도가 전함.
- "Decision Index" 4개 벤치마크 중 3개에서 최고 점수, Clef 1 대비 7~9점 개선했다는 수치는 ***Cloudflare 자체 내부 벤치마크***("from our internal benchmarking of the public Decision Index")라는 점이 한 2차 보도에 명시됨 — 독립 검증 아님.
- 전작 Clef 1 출시 당시 Cloudflare 담당자가 The Register에 ***학습 데이터셋은 공개하지 않는다***고 밝힌 전례가 있어, "오픈웨이트"가 "오픈소스"와 다르다는 점을 이번에도 의심해볼 만하다(Clef-2에 동일하게 적용되는지는 미확인).

## 인상 깊은 문장

> "from our internal benchmarking of the public Decision Index" (2차 보도가 인용한 Cloudflare 자체 벤치마크 설명 문구)

## 댓글

hada.io 댓글 수 확인 불가. Cloudflare의 자체 발표 수치(벤치마크, 가격)를 그대로 받아쓴 2차 보도가 대부분이라, "실제 현업 적용 사례"나 "독립 벤치마크"는 이번 조사에서 확인하지 못했다.

## 내 생각 · 적용점

가장 직접적인 전이는 ***[[2026-10-02-cloudflare-clef-decision-model]]과의 연속선***이다 — Clef 1에서 Clef 2로의 변화(기반 모델 교체, 벤치마크 개선폭)를 보면 "판단 전용 소형 모델" 카테고리가 2달 만에 2세대로 진화할 만큼 빠르게 경쟁이 붙고 있다는 신호다. 같은 카테고리의 경쟁 모델들([[2026-12-17-gemini-decision-2-multimodal-judge-model]], [[2026-09-22-kev-open-source-jev-decision-model]], [[2026-11-06-kakao-kanana-2-v-decide-decision-model]])이 올해 하반기에 쏟아진 것과 묶어서 보면, "생성 대신 판단만 하는 저지연 모델" 시장 자체가 하나의 트렌드로 굳어지는 중이다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 높음. CRS/예약 시스템에서 "이 문의는 환불 요청인가 변경 요청인가", "이 리뷰는 긴급 대응이 필요한가" 같은 ***선택지가 고정된 분류·라우팅 작업***은 생성형 LLM보다 이런 판단 전용 모델이 비용·지연 모두에서 유리할 가능성이 크다. 다만 벤치마크가 자체 발표치라는 점은 도입 전 자체 데이터로 검증이 필요하다.

## 연관 자료

- [[2026-10-02-cloudflare-clef-decision-model]] — Clef 1, 이 글의 직접적인 전작.
- [[2026-12-17-gemini-decision-2-multimodal-judge-model]] — 경쟁 벤더의 동일 카테고리 모델.
- [[2026-09-22-kev-open-source-jev-decision-model]] — 오픈소스 판단 모델의 또 다른 계열.
- [[2026-11-19-posthog-decision-models-not-every-task-needs-llm]] — "모든 작업에 LLM이 필요한 건 아니다"라는 판단 전용 모델의 존재 이유.

## 한 달 뒤 회고

- 2027-01-22 즈음: Clef-2의 기반 모델 파라미터 수 공식 확정 여부, Workers AI 실사용 사례 보도 여부 확인.

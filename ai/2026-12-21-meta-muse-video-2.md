---
title: "Meta Muse Video 2 공개, 생성이 아니라 편집이 핵심 (Meta) — 영상을 통째로 새로 만들지 않고 기존 장면의 카메라·외형·동작을 붙든 채 바꾼다"
source_title: "Meta launches Muse Video 2 and Muse Image 2"
source_url: "https://www.digit.in/news/general/meta-launches-muse-image-2-and-video-2-ai-models-30-second-videos-to-improved-realism-check-all-enhancements.html"
source_name: "Digit / 다수 매체 교차확인 (Meta 공식 블로그 미확인)"
referrer_url: "https://news.hada.io/topic?id=39380"
published_at: "2026-12-16"
summarized_at: "2026-12-21"
category: "ai"
tags: ["meta", "muse", "video-generation", "multimodal", "text-to-video", "ai-video-editing"]
---

# Meta Muse Video 2 공개, 생성이 아니라 편집이 핵심 (Meta)

> 출처: [Meta launches Muse Video 2 and Muse Image 2 AI models](https://www.digit.in/news/general/meta-launches-muse-image-2-and-video-2-ai-models-30-second-videos-to-improved-realism-check-all-enhancements.html) (Digit 외 다수 매체, Meta 공식 블로그 원문은 이번 세션에서 확인 못함) · GeekNews 경유([news.hada.io/topic?id=39380](https://news.hada.io/topic?id=39380)) · 정리일 2026-12-21
>
> **출처 한계**: `news.hada.io`는 이번 세션에서도 egress 차단(ENOTFOUND)으로 원문에 접근하지 못했다. Slack 발췌(GN⁺ 요약 앞부분, 요금 부분에서 끊김)를 1차 근거로 삼고, Digit·YourStory·Alphasignal·Xenospectrum 등 보도자료성 매체 다수를 WebSearch로 교차확인했다. Meta 공식 블로그 원문 자체는 이번 세션에서 열지 못해, 가격·벤치마크 수치는 2차 보도 기준이다.

## 한 줄 요약

**Meta가 4~30초 720p 영상을 텍스트·이미지·영상·오디오 참조로 생성하는 Muse Video 2를 공개했다. 핵심은 "새로 만들기"가 아니라 "기존 영상 편집"이다 — 카메라 움직임·캐릭터 외형·동작을 유지한 채 배경만 바꾸거나, 거친 3D를 실사풍으로 바꾸거나, 기존 장면에 이어지는 샷을 만드는 식이다.**

## 핵심 포인트

- **입력 다양성** — 텍스트, 참조 이미지, 참조 영상, 참조 오디오를 섞어 넣을 수 있고, ***카메라 움직임은 유지한 채 배경만 교체***하거나 거친 3D 애니메이션을 실사풍으로 바꾸는 식의 편집이 가능하다.
- **일관성 유지** — 캐릭터와 제품의 외형을 참조 자료에 맞춰 그대로 유지한 채 새 장면을 이어 붙이거나, ***동작과 소리만 선택적으로 편집***할 수 있다. 이건 "매번 새로 생성"이 아니라 "에셋을 재사용하며 점진적으로 다듬는" 워크플로우다.
- **포맷** — 한 번에 4~30초, 720p, 21:9부터 9:16까지 6가지 화면비 지원. 오디오가 영상 생성과 ***네이티브로 동기화***된다(대사·음악·효과음 포함이라는 보도도 있음).
- **가격** — 보도에 따르면 Muse Image 2는 장당 $0.01, Muse Video 2는 초당 $0.08 수준(일부 매체는 입력 영상에도 초당 과금이 적용된다고 전함 — 매체 간 세부 표현 불일치, 공식 요금표 미확인).
- **벤치마크 claim(제3자)** — Xenospectrum 보도에 따르면 Artificial Analysis의 블라인드 선호도 평가에서 오디오 포함·무음 카테고리 모두 1위를 기록했다고 전해지나, 이는 ***Meta 자체 주장이 아니라 제3자 벤치마크 보도***다.
- **유통 경로** — Meta Model API, Muse Code를 통해 개발자에게 제공되며, 광고주 대상으로는 Advantage+ 크리에이티브(이미지)와 Ads Creative Studio(영상)에 통합된다고 보도됨.

## 인상 깊은 문장

> (Slack 발췌, GN⁺ 요약) "기존 영상에서 카메라 움직임은 유지한 채 배경을 바꾸거나, 거친 3D 애니메이션을 실사풍 영상으로 바꿀 수 있음"

## 댓글

GeekNews 댓글 수·HN/Lobsters 큐레이션 여부는 `news.hada.io` 차단으로 확인하지 못했다. Slack 발췌는 GN⁺ 요약 bullet 5개 중 마지막(요금 설명)이 끊긴 상태였고, 노트는 거기에 WebSearch 교차확인을 더해 작성했다. Meta Muse 시리즈는 이 가든에서 이미 빈번히 다뤄온 주제라 과장 보도 가능성을 염두에 두고 "제3자 벤치마크"와 "Meta 자체 주장"을 구분해 적었다.

## 내 생각 · 적용점

### 핵심 전이 1 — "생성형 AI 영상"의 다음 단계는 생성이 아니라 편집 가능성

Sora·Veo류가 "텍스트 한 줄 → 완성 영상"에 집중했다면, Muse Video 2는 ***기존 자산을 유지한 채 부분만 바꾸는 편집 인터페이스***로 포지셔닝한다. 이건 바로 어제 정리한 [[2026-12-20-bytedance-alibaba-ai-video-model-cross-licensing]]의 "만들어 둔 작업 자산이 모델 교체보다 강한 잠금 효과를 낸다"는 통찰과 정확히 같은 축이다 — 영상 생성 경쟁은 이제 "한 장면을 얼마나 잘 만드냐"가 아니라 "이미 만든 자산을 얼마나 재사용 가능하게 하느냐"로 이동하고 있다.

### 핵심 전이 2 — Meta Muse 시리즈의 분화 패턴

이 가든에는 [[2026-12-19-muse-glimmer-30b-meta-multimodal]](로컬 실행 중심), [[2026-12-18-muse-ember-1-1-lightweight-multimodal]](병렬 서브태스크 경량 모델) 등 Muse 패밀리 노트가 쌓여 있다. Video 2는 그 중 ***영상 편집 특화 축***으로, Meta가 하나의 "Muse" 브랜드 아래 로컬·경량·영상편집 등 서로 다른 니즈에 맞춘 모델을 계속 분화시키고 있음을 보여준다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적) — 직접적인 CRS 기능 연동은 아니지만, 마케팅/프로모션 영상 제작 파이프라인에 참고할 만하다. 객실·시설 촬영 영상 한 세트를 확보해두면, 계절·프로모션별로 ***배경만 교체하거나 동작·음악만 바꿔 재활용***할 수 있어 매번 새로 촬영하는 비용을 줄일 수 있다. 다만 실사 호텔 영상의 "외형 일관성 유지"가 실제로 얼마나 정확한지는 검증되지 않았고, 과장 벤치마크 보도를 그대로 믿기는 이르다.

## 연관 자료

- [[2026-12-19-muse-glimmer-30b-meta-multimodal]] — 같은 Muse 패밀리, 로컬 실행 특화 축
- [[2026-12-18-muse-ember-1-1-lightweight-multimodal]] — 같은 Muse 패밀리, 경량 병렬처리 특화 축
- [[2026-12-20-bytedance-alibaba-ai-video-model-cross-licensing]] — "작업 자산의 잠금 효과"라는 동일한 통찰

## 한 달 뒤 회고

*(2026-01-21 즈음 — Meta 공식 블로그 원문으로 가격표·벤치마크 수치를 재확인했는지, Muse Video 2의 "편집" 기능이 실제 데모/리뷰에서 입증됐는지, 호텔 프로모션 영상 제작에 참고할 만한 구체 사례가 나왔는지 기록.)*

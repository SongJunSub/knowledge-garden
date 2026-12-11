---
title: "Qwen-SVG, 그림·움직임·자막·음성을 SVG 파일 하나에 코드로 담다(QwenLM, GitHub·GeekNews 경유) — 벤치마크·가중치 없는 '초기 탐색'이라는 저자들의 솔직한 선언"
source_title: "QwenLM/Qwen-SVG"
source_url: "https://github.com/QwenLM/Qwen-SVG"
source_name: "GitHub"
referrer_url: "https://news.hada.io/topic?id=38749"
published_at: "2026-12 (arXiv ID 2612.15631 기준 추정)"
summarized_at: "2026-12-11"
category: "ai"
tags: ["qwen", "svg", "multimodal", "code-representation", "interpretability", "early-research"]
---
# Qwen-SVG, 그림·움직임·자막·음성을 SVG 파일 하나에 코드로 담다(QwenLM, GitHub·GeekNews 경유)

> 출처: [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) (GitHub) · [GeekNews](https://news.hada.io/topic?id=38749) 경유 · 정리일 2026-12-11

## 한 줄 요약

**Qwen-SVG는 이미지(CodeImage)·모션(CodeVideo)·텍스트(CodeLanguage)·음성(CodeAudio)을 전부 SVG 코드로 표현해 하나의 파일로 묶는 연구 프로젝트로, 브라우저가 열면 장면을 그리고 JavaScript 디코더가 소리를 복원하지만, 저자들 스스로 "벤치마크도 가중치도 없는 초기 탐색"이라고 선을 긋는다.**

## 핵심 포인트

- **네 가지 모달리티를 한 코드 공간에** — 이미지는 `<path>`·그라데이션, 모션은 `<animateTransform>`/CSS 키프레임, 텍스트는 `<text>`와 글자 윤곽 경로, 음성은 `<cosine>`·`<band>` 요소를 JavaScript로 디코딩해 표현한다. ***모달리티 간 의미를 암묵적 임베딩이 아니라 눈으로 읽을 수 있는 코드로 정렬***하려는 시도다.
- **음성까지 SVG에 넣는 게 핵심 차별점** — 레포가 README에서 직접 언급하는 "tea scene" 예시는 CodeImage(찻잔 모양)·CodeVideo(증기 움직임)·CodeLanguage(자막)·CodeAudio(물 끓는 소리)를 한 파일에 담는다. 음성을 양자화된 코사인 계수로 저장해 압축하는 접근이 독특하다.
- **저자들 스스로 "초기 탐색"이라 밝힌다** — README 결론부는 SVG의 표현력 한계상 현실 세계의 복잡성을 아직 담지 못한다고 명시한다. 정량적 벤치마크도, 모델 가중치 공개도 없고 렌더링 예시와 기술 보고서만 있다 — ***정직한 범위 설정***이다.
- **스타 2.2k, 아직 커뮤니티 검증 전** — WebFetch로 확인한 현재 스타 약 2,200개·포크 71·이슈 3건. 저자는 Zekai Zhang 등 8인(Alibaba Qwen팀 소속으로 추정), 라이선스는 레포 페이지에 명시돼 있지 않다.

## 인상 깊은 문장

> "Qwen-SVG generates vision, language, and audio using a shared representation written entirely in code." — GitHub README(WebFetch로 직접 확인)

## 댓글

**원문(GeekNews 토픽)은 이 세션에서 ENOTFOUND로 접속 불가.** 반면 GitHub 레포 자체(`github.com/QwenLM/Qwen-SVG`)는 WebFetch로 직접 열람해 README·지표를 확인했다 — 1차 소스 확인 성공. hada 댓글 수·HN/Lobsters 큐레이션 여부는 원문 접속 실패로 확인 불가. arXiv 논문 링크는 레포에 있다고 WebSearch 결과가 전했으나 이 세션에서 직접 열어 ID를 재확인하지는 못했다(인용 정보 추정치 2612.15631).

## 내 생각 · 적용점

### 핵심 전이 1 — "코드로 그리면 후편집이 쉽다"는 명제를 음성·모션까지 확장한 사례

[[2026-12-03-code-based-ai-illustration-vs-image-models]]는 SVG·HTML/CSS로 그린 그림이 비트맵 이미지 모델 결과보다 문구·글꼴·배치를 후편집하기 쉽다고 주장했다. Qwen-SVG는 같은 논리를 모션과 음성까지 넓힌 사례다 — **코드 표현의 장점(해석 가능성·편집 가능성)이 정적 이미지에만 머물지 않는다**는 걸 보여준다.

### 핵심 전이 2 — OpenAI Images의 SVG 출력과 같은 방향, 다른 야심

[[2026-11-06-openai-images-2-6-gif-svg]]는 상용 제품(ChatGPT Images)이 SVG 출력을 추가한 사례였다. Qwen-SVG는 그보다 훨씬 야심 찬 연구 단계 시도(음성까지 코드화)지만, 저자 스스로 가중치·벤치마크가 없다고 밝힌 만큼 **상용 제품의 "검증된 작은 확장"과 연구 레포의 "검증 전 큰 아이디어"를 구분해서 읽어야** 한다.

## 호스피탈리티 / CRS 적용 포인트

**멀다** — 음성을 SVG에 양자화해 담는 기법은 흥미롭지만 벤치마크·가중치가 없는 연구 초기 단계라 당장 PMS/CRS 제품에 적용할 거리는 없다. 다만 "코드 기반 생성물은 후편집이 쉽다"는 원칙 자체는 [[2026-12-03-code-based-ai-illustration-vs-image-models]] 쪽 노트에서 이미 다뤘으므로, 그쪽 노트의 CRS 적용점(다국어 안내 포스터 등)을 참고하는 게 더 현실적이다.

## 연관 자료

- [[2026-12-03-code-based-ai-illustration-vs-image-models]] — 계열, "코드로 그리면 후편집이 쉽다"는 동일 명제의 정적 이미지 버전
- [[2026-11-06-openai-images-2-6-gif-svg]] — 계열, 상용 제품의 SVG 출력 확장(검증된 작은 걸음)과의 대조

## 한 달 뒤 회고

*(2027-01-11 즈음 — Qwen-SVG가 정식 논문·벤치마크·가중치를 공개했는지, 그리고 "초기 탐색"에서 실제 쓸 만한 도구로 발전했는지 확인.)*

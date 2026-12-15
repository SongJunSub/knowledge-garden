---
title: "Baidu Unlimited-SVG, 이미지를 편집 가능한 SVG 코드로 변환하는 AI 모델 (Baidu ERNIE Multimodal, GeekNews 경유) — DeepSeek-OCR의 압축 기법을 벡터화에 재활용했다"
source_title: "Baidu Unlimited SVG: Open Model That Turns Any Image into Editable SVG"
source_url: "https://dev.to/noor4tech/baidu-unlimited-svg-open-model-that-turns-any-image-into-editable-svg-92b"
source_name: "DEV Community (Baidu ERNIE Multimodal Team 발표 재보도)"
referrer_url: "https://news.hada.io/topic?id=39015"
published_at: "2026-12-01"
summarized_at: "2026-12-15"
category: "ai"
tags: ["baidu", "svg", "image-to-code", "deepseek-ocr", "moe", "vision-encoder", "open-weight"]
---
# Baidu Unlimited-SVG, 이미지를 편집 가능한 SVG 코드로 변환하는 AI 모델 (Baidu ERNIE Multimodal, GeekNews 경유)

> 출처: [Baidu Unlimited SVG: Open Model That Turns Any Image into Editable SVG](https://dev.to/noor4tech/baidu-unlimited-svg-open-model-that-turns-any-image-into-editable-svg-92b) (DEV Community · GeekNews 경유) · 정리일 2026-12-15

> **출처 한계**: `news.hada.io` egress 차단으로 원문 토픽·댓글은 확인하지 못했다. Baidu 공식 모델 카드·기술 보고서는 아직 공개되지 않은 것으로 보여(WebSearch 결과 중 하나가 "벤치마크 수치 없음, 기술 보고서는 추후 공개 예정"이라고 명시), dev.to·comfyui-wiki·alphasignal·mlq.ai 등 **복수 2차 보도를 교차확인**해 작성했다. 독립적인 3자 벤치마크 결과는 찾지 못했다.

## 한 줄 요약
**Baidu가 DeepSeek-OCR의 비전 인코더를 재활용해, 이미지를 색상·좌표·텍스트 요소가 살아있는 편집 가능한 SVG 코드로 바꾸는 3.34B 파라미터 MoE 모델을 MIT 라이선스로 공개했다.**

## 핵심 포인트
- 2026년 12월 1일 Baidu ERNIE Multimodal 팀이 공개, 가중치는 Hugging Face·ModelScope에 배포, **MIT 라이선스**
- 구조: 총 3.34B 파라미터 중 토큰당 활성 파라미터는 ***약 0.5B***, 64개 전문가 중 6개를 토큰마다 라우팅하는 MoE 디코더(DeepSeek-V2 계열) 사용
- 비전 인코더는 ***DeepSeek-OCR의 DeepEncoder를 그대로 가져와*** 2048×2048 이미지를 1,024개의 시각 토큰으로 압축 — 이 가든에 이미 올라온 [[2026-10-28-unlimited-ocr-2-multipage-document-parsing]]과 같은 Baidu "Unlimited" 시리즈이자 같은 압축 기법 계보
- 로고·아이콘·일러스트·다이어그램 등을 변환해 확대해도 깨지지 않고 ***개별 요소를 수정할 수 있는 구조화된 SVG***(path, group, text, color, 좌표)로 출력
- 기존 대형 모델은 복잡한 이미지 한 장을 SVG로 표현하는 데 1만 토큰 이상이 필요했는데, 비전 토큰 압축으로 이 속도·비용 문제를 개선했다고 주장
- 로컬 실행 지원: 12GB BF16 VRAM GPU에서 구동 가능, Transformers·vLLM 추론 경로 제공(1개 소스 기준, 다른 소스에서는 재확인하지 못함)
- **벤치마크 수치는 아직 없음** — Baidu가 기술 보고서를 추후 공개하겠다고 밝힌 것으로 보도됨

## 인상 깊은 문장
> WebSearch 종합: "Baidu says the design preserves fine details such as small text and thin strokes." — 압축률을 높이면서도 세밀한 디테일을 지키는 것이 이 모델 계열의 핵심 주장이다.

## 댓글
hada 원문 차단으로 ***GeekNews 댓글 수를 확인하지 못했다***. HN·Lobsters 등 타 커뮤니티의 별도 큐레이션 여부도 이번 세션에서는 확인 불가.

## 내 생각 · 적용점
- 가장 직접적인 연결은 같은 시기 공개된 [[2026-12-11-qwen-svg-unified-code-representation-vision-audio]] — Qwen-SVG도 "SVG를 통합 코드 표현으로 쓴다"는 같은 방향이지만 Qwen 쪽은 벤치마크·가중치 없는 초기 탐색이라고 스스로 밝힌 반면, Baidu 쪽은 실제 가중치·추론 경로를 먼저 공개했다는 차이가 있다 — ***같은 아이디어(이미지→편집 가능한 코드)를 두 거대 중국 AI 랩이 비슷한 시기에 서로 다른 성숙도로 내놓은 것***.
- [[2026-10-28-unlimited-ocr-2-multipage-document-parsing]]과는 같은 "Unlimited" 브랜드·같은 DeepSeek-OCR 계보라는 점에서 Baidu가 압축형 비전 인코더 하나를 OCR과 벡터화 양쪽에 재사용하는 ***플랫폼화 전략***이 보인다.
- 벤치마크 없이 공개 먼저 하고 보고서는 나중이라는 패턴은 이 가든의 다른 "자체 발표·검증 선행" 사례들과 겹치는 흔한 패턴이다 — 품질 판단은 유보하는 게 맞다.

## 호스피탈리티 / CRS 적용 포인트
적용 가능성 있음(제한적) — 호텔 브랜드 로고·시설 아이콘·객실 배치도 같은 ***래스터 이미지 자산을 편집 가능한 벡터로 재구성***하는 데 참고할 만하다. 다국어 안내판·사이니지 제작 시 원본 디자인 파일이 없어도 사진에서 편집 가능한 SVG를 뽑아낼 수 있다면 실무적으로 유용할 수 있으나, 벤치마크가 없는 신규 모델이라 ***실측 전까지는 참고 단계***로 본다.

## 연관 자료
- [[2026-12-11-qwen-svg-unified-code-representation-vision-audio]] — 같은 시기 공개된 경쟁 랩(Qwen)의 "이미지→SVG 코드" 접근, 성숙도 비교 대상
- [[2026-10-28-unlimited-ocr-2-multipage-document-parsing]] — 같은 Baidu "Unlimited" 시리즈, 같은 DeepSeek-OCR 비전 인코더 계보

## 한 달 뒤 회고
2027-01-15 즈음: Baidu가 예고한 기술 보고서·벤치마크가 공개됐는지, Qwen-SVG와 직접 비교한 3자 평가가 나왔는지 확인.

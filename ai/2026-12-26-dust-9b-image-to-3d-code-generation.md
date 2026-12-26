---
title: "Dust 9B (Sandflow) — 사진 한 장을 '편집 가능한 3D 코드'로 바꾸는 오픈 가중치 모델"
source_title: "comfyui-dust (Sandflow-ai)"
source_url: "https://github.com/Sandflow-ai/comfyui-dust"
source_name: "GitHub (Sandflow-ai/comfyui-dust)"
referrer_url: "https://news.hada.io/topic?id=39709"
published_at: "확인 불가 (2차 보도 다수는 2026-12-16 전후)"
summarized_at: "2026-12-26"
category: "ai"
tags: ["3d-generation", "code-generation", "qwen3.5", "open-weights", "sand3d", "comfyui", "cad"]
---

# Dust 9B (Sandflow)

> 출처: [comfyui-dust README](https://github.com/Sandflow-ai/comfyui-dust) (GitHub, 코드 Apache-2.0 · 모델 가중치 CC BY-NC 4.0) · GeekNews 토픽 id=39709 경유 · 정리일 2026-12-26
>
> **출처 한계**: `news.hada.io`는 이 세션에서 전면 차단, `huggingface.co`도 동일하게 차단되어 모델 카드(`Sandflow/dust-research-v1-9b`)는 직접 열지 못했다. 대신 공식 ComfyUI 통합 저장소(`github.com/Sandflow-ai/comfyui-dust`) README를 직접 확인했다(모드·라이선스·요구사양). 벤치마크 수치(3DCodeBench 빌드율 99.5%, CADBench 0.712, 2.8T 모델 대비 우위)는 2차 보도에만 의존했으며, arXiv 원문 번호조차 보도마다 특정되지 않아 교차검증하지 못했다. hada 댓글 수·논조는 확인 불가.

## 한 줄 요약

**Dust 9B는 사진 1장(또는 최대 4장)이나 텍스트 설명을 입력받아, 물체를 조립하는 Sand3D(Python 기반 DSL) 코드를 직접 "쓰는" Qwen3.5-9B 파인튜닝 모델이다. 결과물이 메시가 아니라 수정 가능한 소스코드라는 점이 핵심이고, 2차 보도에 따르면 이 방식이 3DCodeBench에서 자신보다 훨씬 큰 모델들과 맞먹는 성능을 낸다.**

## 핵심 포인트

- 출력은 메시가 아니라 "재실행 가능한 프로그램"이다. 서랍 폭을 바꾸고 싶으면 메시를 다시 조각하는 게 아니라, 해당 부품을 만드는 함수의 치수 인자만 고쳐 다시 실행하면 된다. 결과는 GLB로 내보내며, USD/OBJ/STL로도 익스포트 가능하다.
- 두 가지 생성 모드가 있다. `parts`는 부품마다 별도 함수를 만들어 ***개별 수정이 쉬운 구조***를, `flat`은 CAD 피처 트리처럼 한 덩어리로 가공 단계를 쌓는 구조를 만든다.
- 명시적 한계 표기가 있다. 동물·사람·복잡한 장면은 잘 안 나오고, 색상·재질 텍스처는 아예 지원하지 않는다고 공식 README에 적혀 있다. ***생성 범위를 스스로 좁혀 말한 점***이 과장 없는 포지셔닝으로 읽힌다.
- (2차 보도, 미확인) 9B 모델이 2.8T 규모 모델을 3DCodeBench 빌드율(99.5%)에서 앞섰다는 보도가 있으나, 1차 소스(모델 카드·arXiv)를 열지 못해 수치 자체는 검증하지 못했다.
- 라이선스가 비대칭적이다. 코드(ComfyUI 노드팩)는 Apache-2.0으로 상업 이용이 자유롭지만, 모델 가중치는 CC BY-NC 4.0으로 비상업적 용도로 한정된다.

## 인상 깊은 문장

> (공식 README 요지) "runs the generated Sand3D program in an isolated subprocess to produce a GLB" — 생성된 코드를 곧바로 신뢰하지 않고 격리된 프로세스에서 실행한다는 설계가, 이 모델이 "실행 가능한 코드"를 출력한다는 성격을 다시 한번 보여준다.

## 댓글

댓글 수 미확인(news.hada.io 접속 차단). HN/Lobsters 큐레이션 여부도 확인하지 못했다. 벤치마크 우위 주장은 저자 발표 논문의 2차 요약에만 의존하고 있어, 독립 재현 검증 전까지는 "주장"으로 남겨둔다.

## 내 생각 · 적용점

핵심 전이 1 — "메시가 아니라 코드를 생성한다"는 축은 [[2026-12-17-sculta-3d-modeling-engine-for-ai-agents]]와 거울상이다. Sculta는 에이전트가 선언형 DSL로 3D를 직접 조작하게 만든 도구(수단은 사람/에이전트가 짜는 코드)였고, Dust는 이미지/텍스트에서 그 코드 자체를 생성하는 모델이다(수단은 모델이 쓰는 코드). 둘 다 "최종 산출물을 불변의 메시가 아니라 재실행 가능한 프로그램으로 남긴다"는 같은 설계 철학을 공유한다. 메시는 한 번 생성되면 그걸로 끝이지만, 코드는 다음 수정·재사용의 출발점이 된다는 점에서, "AI 산출물의 가치는 완성도보다 재편집 가능성에서 온다"는 더 일반적인 패턴으로 묶인다.

핵심 전이 2 — 벤치마크 우위 주장과 1차 소스 접근 불가는 분리해서 판단해야 한다. 9B가 2.8T를 이긴다는 주장 자체는 "작은 모델이 좁은 과제에 특화하면 큰 범용 모델을 이긴다"는, 이 가든에서 반복적으로 확인한 패턴([[2026-12-25-mirage-22mb-vision-model-ocr-grounding]] 등)과 결이 같다. 다만 이번 건은 1차 소스 접근 자체가 막혀 "패턴에 들어맞아 보인다"는 확증 편향에 빠지지 않도록 특히 조심해야 하는 사례다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. CRS/B2B 호스피탈리티 운영에 가구·CAD 3D 코드 생성이 끼어들 지점은 거의 없다(객실 FF&E 카탈로그 시각화 정도가 가장 주변적인 접점이나, 이것도 당장 쓸 일은 없다). 다만 "완성된 산출물 대신 재실행 가능한 산출물을 내놓는다"는 설계 원칙 하나는, 향후 CRS 내부에서 AI에게 요율 테이블이나 재고 구조 변경을 맡길 때 "최종 데이터"가 아니라 "그 데이터를 만드는 수정 가능한 로직/스크립트"를 산출물로 요구하는 쪽이 더 안전하다는 참고점으로 남길 만하다.

## 연관 자료

- [[2026-12-17-sculta-3d-modeling-engine-for-ai-agents]] — 3D를 코드로 다룬다는 설계 철학의 거울상(에이전트가 쓰는 DSL vs 모델이 생성하는 DSL).
- [[2026-12-25-mirage-22mb-vision-model-ocr-grounding]] — "작은 모델이 특화 과제에서 큰 모델을 이긴다"는 체급 비대칭 주장의 같은 계열 사례.

## 한 달 뒤 회고

2027-01-26 즈음, huggingface.co 접근이 가능해졌다면 모델 카드에서 3DCodeBench·CADBench 수치를 1차 확인하고, "2.8T 모델을 이긴다"는 주장이 독립 재현으로 검증됐는지 확인.

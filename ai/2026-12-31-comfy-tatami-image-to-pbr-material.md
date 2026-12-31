---
title: "Comfy Tatami - 표면 사진 한 장을 조명에 따라 달라지는 3D 재질로 바꾸는 ComfyUI 모델 (Comfy Org 공식 블로그, WebSearch 교차확인)"
source_title: "Comfy Tatami: Open-weight PBR material"
source_url: "https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material"
source_name: "Comfy Org 공식 블로그"
referrer_url: "https://news.hada.io/topic?id=40043"
published_at: "확인 불가"
summarized_at: "2026-12-31"
category: "ai"
tags: ["comfyui", "pbr-material", "image-to-3d", "lora", "원문접속차단"]
---

# Comfy Tatami - 표면 사진 한 장을 조명에 따라 달라지는 3D 재질로 바꾸는 ComfyUI 모델

> 출처: [Comfy Tatami: Open-weight PBR material](https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material) (Comfy Org) · 정리일 2026-12-31
>
> **출처 한계**: `blog.comfy.org`·`news.hada.io` 전부 egress 차단으로 직접 접속 불가. WebSearch로 Comfy Org 공식 문서(`docs.comfy.org`)·블로그 내용을 2차 재구성했다 — 라이선스·구성 요소는 복수 출처(comfyui-wiki.com 등)에서 일치해 신뢰도가 비교적 높다.

## 한 줄 요약

**Marigold V2를 Quixel Megascans 재질로 파인튜닝한 5개 LoRA로, 표면 사진이나 텍스트 프롬프트에서 basecolor·normal·height·roughness·AO 5장의 PBR 맵을 뽑아내는 Apache-2.0 오픈웨이트 ComfyUI 워크플로다.**

## 핵심 포인트

- 두 템플릿 — ***Image to Material***(사진 한 장 입력)과 ***Text to Material***(프롬프트로 텍스처를 먼저 생성한 뒤 재질화) — 을 제공.
- 원본 사진의 조명·그림자를 덜어낸 ***기본색, 표면 방향, 높이, 거칠기, 빛이 덜 닿는 틈새*** 다섯 장을 각각 생성해 3D 렌더러에 연결하면 조명이 움직일 때마다 음영과 반사광이 달라진다.
- 기반 모델은 Qwen-Image-Edit-2509(INT8, 20.5GB), 맵당 LoRA는 약 1.7GB — 이미지→재질 템플릿 전체 다운로드 ***약 30GB***, 텍스트→재질은 ***약 79GB***(WebSearch 교차확인).
- 벽돌·바닥처럼 반복되는 재질은 ComfyUI의 타일링 기능으로 경계를 자연스럽게 이을 수 있다.
- ***Apache-2.0*** 라이선스로 상업적 사용 가능(Comfy Org 공식 발표 기준).

## 인상 깊은 문장

> "조명이 움직일 때마다 돌출된 부분의 음영이나 표면의 반사광이 달라진다." (Slack GN⁺ 발췌 재구성)

## 댓글

원문·hada 전면 차단으로 댓글 확인 불가. 다만 비슷한 시기 Ubisoft가 공개한 CHORD 모델(Research-Only 라이선스)이 같은 문제(사진→PBR 재질)를 다루고 있어, Comfy Tatami의 Apache-2.0은 상업 활용 관점에서 차별점이 된다 — 이 비교는 WebSearch로 교차확인했다.

## 내 생각 · 적용점

이 가든은 "사진 한 장 → 3D"라는 문제를 여러 각도에서 반복 관찰해왔다. [[2026-12-26-dust-9b-image-to-3d-code-generation]], [[2026-12-26-google-gnm-3d-human-model-open-source]], [[2026-12-29-apple-flito-1-step-image-to-3d]]는 모두 "형태(geometry)"를 복원하는 쪽이었다면, Comfy Tatami는 형태가 아니라 ***재질(material)***을 복원한다는 점에서 보완적이다 — 형태 복원 모델과 재질 복원 모델을 파이프라인으로 연결하면 "사진 한 장 → 조명 반응하는 3D 에셋"까지 갈 수 있다는 그림이 보인다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 호텔 객실·시설 사진을 3D 투어/VR 프리뷰 콘텐츠로 전환할 때 텍스처의 현실감(조명 반응)이 중요한데, Apache-2.0이라 라이선스 부담 없이 시도해볼 수 있다. 다만 79GB에 달하는 모델 크기는 자체 서빙 인프라 비용을 먼저 검토해야 할 조건이다.

## 연관 자료

- [[2026-12-26-dust-9b-image-to-3d-code-generation]] — 같은 "사진→3D" 장르, 형태 복원 축.
- [[2026-12-26-google-gnm-3d-human-model-open-source]] — 사진→3D 인체 모델, 같은 계열.
- [[2026-12-29-apple-flito-1-step-image-to-3d]] — 속도에 초점을 맞춘 같은 문제의 다른 해법.

## 한 달 뒤 회고

2027-01-31 즈음: 실제 사용 후기나 타 엔진(Unreal/Unity) 연동 사례가 나왔는지 확인.

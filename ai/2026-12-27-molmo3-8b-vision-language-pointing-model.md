---
title: "Molmo3-8B (Ai2) — 점 하나로 거리·표면 방향까지 짚어주는 비전 언어 모델 (벤치마크 수치는 벤더 자체 평가, 원문 접속 차단)"
source_title: "Molmo 3"
source_url: "https://allenai.org/molmo"
source_name: "Allen Institute for AI(Ai2) 공식 페이지(접속 차단으로 직접 확인 실패) + WebSearch 2차 보도 교차확인"
referrer_url: "https://news.hada.io/topic?id=39760"
published_at: "2026-12-03 (2차 보도 다수 일치)"
summarized_at: "2026-12-27"
category: "ai"
tags: ["molmo", "ai2", "vision-language-model", "pointing", "3d-grounding", "open-weights", "robotics"]
---

# Molmo3-8B (Ai2)

> 출처: [Molmo 3](https://allenai.org/molmo) (Allen Institute for AI 공식 페이지, 이 세션에서는 접속 차단으로 직접 확인 실패, WebSearch 2차 보도로 교차확인) · GeekNews 경유([id=39760](https://news.hada.io/topic?id=39760)) · 정리일 2026-12-27

## 한 줄 요약
**사진 속 점 하나로 "거기까지 거리가 얼마고 표면이 어느 방향인지, 물건을 잡으려면 어디를 어떻게 움직여야 하는지"까지 답하는 80억 파라미터 오픈 가중치 비전 언어 모델이다.**

## 핵심 포인트
- Ai2가 2026-12-03 전후 Molmo3-4B/8B 두 모델을 ***Apache 2.0***으로 공개했다. 8B는 Qwen3-8B LLM에 SigLIP2(so400m) 비전 인코더를 얹은 구조로, 여러 2차 보도가 일치한다.
- 기존 MolmoPoint 아키텍처(점 찍어 그라운딩)를 확장해 ***별도 세그멘테이션 모델 없이 객체 윤곽을 그려내고***, 점 단위로 카메라로부터의 거리·표면 방향(surface orientation)까지 추정한다.
- DoPoints(사람이 직접 찍은 점과 3D 이동 방향이 짝지어진 단계별 조작 지시 데이터셋)는 Ai2 공식 페이지에 "coming soon"으로 올라와 있다는 보도가 있다. 즉 모델 공개 시점에 데이터셋 자체는 아직 완전히 풀리지 않았을 가능성이 있다(확인 불가).
- 서로 다른 각도에서 찍은 사진들 사이에서 같은 지점을 매칭해 ***카메라 화각(FOV)까지 역산***하는 기능, 자연어로 설명한 물체를 점/픽셀 영역/3D 경계상자로 표시하는 기능이 보도된다.
- Slack 발췌가 인용한 Omni3D AP3D 수치(Molmo 계열 32.1, Qwen3.5-4B 26.1, GPT-6 Astra 13.4)는 방향성은 WebSearch로 교차확인됐지만 ***정확히 어느 모델(4B/8B)에 어느 숫자가 붙는지는 2차 보도마다 엇갈린다*** — 한 블로그는 같은 32.0/32.1을 4B와 8B 사이에서 혼용해 썼다.
- 또 다른 Ai2 자체 평가로 Depth-Eval 83.0(8B) vs Gemini 4 Argon 62.0이 언급되지만, 이 역시 벤더 자체 발표치이고 독립 재현 확인은 안 됐다.
- Ai2 페이지는 "파인튜닝 코드는 GitHub에 있다"고 적었다는 보도가 있는 반면, 한 2차 블로그는 "allenai/molmo3 저장소를 열어보니 README·라이선스·로고만 있고 학습 코드는 없었다"고 상반되게 보도한다 — 출시 직후 공개 범위 자체가 유동적이었을 가능성이 있다.

## 인상 깊은 문장

이 세션에서는 news.hada.io, allenai.org, unite.ai, hackernoon.com 등 1차·일부 2차 출처가 전부 네트워크 차단(ENOTFOUND)으로 막혀 원문을 직접 인용할 수 없었다. WebSearch가 종합한 설명 중 가장 핵심적인 한 줄만 간접 인용한다.

> "Ai2 extended its MolmoPoint architecture so the model can outline objects without a separate segmentation model." (WebSearch 경유 2차 요약, Ai2 발표 내용 재구성)

## 댓글

hada 댓글 수와 HN/Lobsters 등 외부 큐레이션 여부는 news.hada.io 원문 접속이 이 세션에서 차단되어 확인하지 못했다. Slack 발췌 역시 본문 요약의 일부만 전달하고("이하 생략") 있어, 이 노트는 WebSearch로 긁어모은 2차 보도 교차확인에 전적으로 의존한다. 벤치마크 수치가 전부 Ai2 자체 평가라는 점, 그리고 2차 보도 간에도 수치가 서로 어긋난다는 점은 "PASS"로 넘기지 않고 위에 그대로 남겨둔다.

## 내 생각 · 적용점

- 점 단위 그라운딩의 확장판이라는 점에서 [[2026-12-24-dexter-1-vla-mouse-agent-computer-use]]와 거울상이다. Dexter-1은 화면 좌표를 점으로 찍어 마우스를 조작하는 VLA였고, Molmo3-8B는 물리 공간의 점을 찍어 로봇이 "어디를 잡고 어느 방향으로 움직일지"를 알려준다 — 같은 "자연어 → 점 좌표" 패턴이 화면이라는 2D 평면에서 물리적 3D 공간으로 그대로 옮겨간 형태다.
- 단일 이미지에서 3D 정보를 복원한다는 축에서 [[2026-12-26-google-gnm-3d-human-model-open-source]]와도 계열이다. 다만 GNM은 인체 형상 복원이 목적이고 Molmo3-8B는 임의 객체의 거리·방향·경계상자가 목적이라, 둘 다 "사진 한 장과 오픈 가중치로 3D를 끌어낸다"는 흐름이 2026년 12월에 동시다발로 보이고 있다는 정황 증거 정도로 받아들인다(억지로 더 엮지 않는다).
- 벤치마크 출처 문제는 같은 달에 쓴 다른 노트들([[2026-12-24-dexter-1-vla-mouse-agent-computer-use]] 등)과 패턴이 같다 — README·모델카드에 없는 수치가 2차 집계 사이트에서만 돌아다니는 일이 반복된다. "벤더 발표 vs 2차 보도"를 구분해 적는 습관이 이번에도 그대로 적용됐다.

## 호스피탈리티 / CRS 적용 포인트

거리·파지 방향 추정은 로봇의 물리적 조작(그립·네비게이션) 영역이라 온다(B2B 호스피탈리티/CRS, SaaS 예약·운영 소프트웨어) 업무와 직접 접점은 멀다고 판단한다. 다만 "자연어 설명으로 이미지 속 정확한 점·영역을 지정한다"는 원칙 자체는 전이 가능성이 있다 — 예를 들어 객실 점검 사진에서 "파손된 부분"을 점으로 짚어주는 품질관리 보조, 또는 시설관리 티켓에 첨부된 사진에서 특정 설비 위치를 자동으로 가리키는 기능 같은 아이디어로는 참고할 만하다. 다만 이는 아직 가설 수준이고, 실제 CRS 파이프라인에 붙일 만큼 검증된 적용 사례는 없다.

## 연관 자료

- [[2026-12-24-dexter-1-vla-mouse-agent-computer-use]] — 같은 "자연어 → 점 좌표 그라운딩" 패턴을 화면(2D)에서 쓰는 거울상.
- [[2026-12-26-google-gnm-3d-human-model-open-source]] — 같은 달 공개된 "단일 이미지 → 3D 정보 복원" 오픈 가중치 모델 계열.
- [[2026-12-26-dust-9b-image-to-3d-code-generation]] — 역시 이미지에서 3D를 끌어내지만 목적(편집 가능한 CAD 코드)이 달라 대조점으로 참고.

## 한 달 뒤 회고

2027-01-27 즈음 확인할 것: (1) news.hada.io·allenai.org 접속이 풀렸다면 Omni3D AP3D 정확한 수치(4B/8B 구분)와 DoPoints 데이터셋 공개 여부를 1차 출처로 재확인한다. (2) allenai GitHub 조직에 실제 Molmo3 학습 코드가 올라왔는지(2차 보도가 상반되게 보도했던 부분) 재점검한다. (3) 로봇 조작·3D 그라운딩 계열 노트가 더 쌓이면 이번 노트의 "접점 멀다" 판단을 다시 검토한다.

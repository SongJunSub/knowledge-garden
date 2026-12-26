---
title: "구글 GNM — 사진 한 장으로 3D 얼굴을 복원하는 오픈소스 인체 모델, 몸은 아직 프리뷰"
source_title: "GNM: Generative aNthropometric Model and Ecosystem"
source_url: "https://github.com/google/GNM"
source_name: "GitHub(google/GNM) README 직접 확인"
referrer_url: "https://news.hada.io/topic?id=39716"
published_at: "2026-12-21 (GNM Body 프리뷰 공개일 기준)"
summarized_at: "2026-12-26"
category: "ai"
tags: ["gnm", "google", "3d-model", "computer-vision", "3dmm", "open-source", "apache-2.0"]
---

# 구글 GNM — 사진 한 장으로 3D 얼굴을 복원하는 오픈소스 인체 모델

> 출처: [GNM: Generative aNthropometric Model and Ecosystem](https://github.com/google/GNM) (GitHub 직접 확인) · GeekNews 경유([id=39716](https://news.hada.io/topic?id=39716)) · 정리일 2026-12-26

## 한 줄 요약

**구글이 3DMM(3D Morphable Model) 계열의 파라메트릭 인체 모델 GNM을 Apache 2.0으로 공개했는데, 실제로 공개 완료된 건 머리·얼굴 모델(GNM Head)과 단안 이미지→3D 변환 도구(Prediction)뿐이고, Slack 발췌가 말한 "전신 제어"는 2026-12-21에 막 나온 프리뷰 단계다.**

## 핵심 포인트

- GNM은 **3DMM(3D Morphable Model) 계열**의 통계적 파라메트릭 3D 인체 모델 생태계로, 이름은 인간 게놈(genome)에서 따왔다고 공식 README가 밝힘.
- 구성요소별 공개 상태가 다름 — ***GNM Head***(얼굴·두개골·안구·치아·혀까지 제어하는 고충실도 모델, 기술보고서 2026-07-28 발표)만 완전 공개, ***GNM Body***(머리·몸·손 통합 전신 모델)는 2026-12-21 공개된 ***프리뷰*** 단계, ***GNM Head Prediction***(임의 사진·단안 영상을 3D 메시로 변환)이 2026-12-17 공개.
- **일반 사진 한 장이나 단일 카메라 영상만으로 편집 가능한 3D 얼굴 모델을 생성** — 별도 모션 캡처 장비 불필요. 2D 랜드마크 추출 → 3D 피팅의 단안(monocular) 추론 파이프라인.
- 라이선스는 ***Apache 2.0***, 상업적 활용도 명시적으로 허용. NumPy·JAX·PyTorch·TensorFlow 백엔드 모두 지원.
- 기술보고서(arXiv 2607.23687)는 널리 쓰이는 3DMM인 **FLAME과 벤치마크 비교**를 수행, 단일/다중 시점 이미지 복원 결과를 보고.
- 가중치는 Hugging Face Hub와 Kaggle Models 양쪽에 호스팅.

## 인상 깊은 문장

> "GNM aims to be the most accurate and complete 3D parametric model of the human body." — GitHub README(WebFetch 직접 확인, 원문 축약)

## 댓글

- hada 댓글 수는 news.hada.io 접속 차단(ENOTFOUND)으로 **확인 불가**.
- HN/Lobsters 등 외부 큐레이션 존재 여부는 이번 조사 범위에서 확인하지 못함(시간상 생략).
- **출처 한계**: Slack 발췌는 "전신을 제어하는 오픈소스 모델 GNM 공개"라고 제목을 달았지만, 실제로는 Body 쪽이 ***막 나온 프리뷰***라는 사실이 README에만 명시돼 있다 — 제목만 보면 완성형 전신 모델처럼 읽히기 쉬운 전형적 사례.

## 내 생각 · 적용점

- **"프리뷰"와 "공개"를 구분 못 하면 과대평가하게 된다**: Slack 다이제스트 봇의 제목 요약이 Body 모델의 공개 상태(프리뷰, 5일 전)를 "전신 제어 모델 공개"로 뭉뚱그렸다. [[2026-12-26-freenet-1-0-decentralized-web]]에서도 "1.0 출시"가 "알파 끝"을 의미했듯, ***버전·상태 라벨을 원문에서 직접 확인***하는 습관이 반복해서 필요하다.
- **단안(monocular) 3D 복원의 실용 가치**: 별도 모션캡처 장비 없이 사진·영상만으로 3D 모델을 뽑아내는 방향은 [[2026-09-10-aws-ec2-spot-digital-human-rendering]]에서 다룬 디지털 휴먼 렌더링 파이프라인의 ***입력 단계 비용***을 크게 낮출 잠재력이 있다 — 렌더링은 저렴한 Spot 인스턴스로, 모델링은 사진 한 장으로.
- [[2026-12-17-sculta-3d-modeling-engine-for-ai-agents]]와의 **대조**: Sculta는 AI 에이전트가 코드로 3D를 "만드는" 쪽(생성)이고 GNM은 실제 사람을 사진에서 "복원하는" 쪽(역추론)이라, 같은 3D 모델링이어도 문제의 방향이 정반대다.

## 호스피탈리티 / CRS 적용 포인트

B2B CRS·PMS에는 직접 접점이 없다 — 3D 인체 모델은 고객 데이터·예약 흐름과 무관하다. 다만 호텔 그룹이 디지털 아바타·가상 컨시어지(실제 직원 얼굴 기반)를 실험한다면, ***사진 한 장으로 3D 얼굴을 복원***하는 이 기술이 저비용 입력 수단이 될 수 있다는 정도의 먼 가능성만 남긴다. 당장 적용할 축은 아니다.

## 연관 자료

- [[2026-12-26-freenet-1-0-decentralized-web]] — 같은 날 정리한 "버전/상태 라벨을 원문에서 직접 확인해야 한다"는 교훈의 짝.
- [[2026-09-10-aws-ec2-spot-digital-human-rendering]] — 디지털 휴먼 렌더링 파이프라인의 비용 최적화 사례, GNM은 그 입력 단계를 저비용화할 수 있는 후보.
- [[2026-12-17-sculta-3d-modeling-engine-for-ai-agents]] — 3D 생성(코드로 모델링) vs 3D 복원(사진에서 역추론), 반대 방향 접근 대조.

## 한 달 뒤 회고

- 2026-01-26 즈음: GNM Body가 프리뷰에서 정식 공개로 넘어갔는지, 전신 제어 품질이 실제로 쓸 만한 수준인지 확인.

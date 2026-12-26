---
title: "Basalt - GPU 메모리보다 큰 LLM을 빠르게 돌리는 Blackwell 전용 추론 엔진"
source_title: "Basalt"
source_url: "https://github.com/jesdga95/basalt"
source_name: "GitHub (jesdga95/basalt) 공식 README"
referrer_url: "https://news.hada.io/topic?id=39712"
published_at: "미상 (GitHub 릴리스 v0.7.x, 2026-12 추정)"
summarized_at: "2026-12-26"
category: "ai"
tags: ["LLM 추론", "MoE", "RAM 오프로드", "로컬추론", "Blackwell"]
---

# Basalt, GPU 메모리보다 큰 LLM을 빠르게 돌리는 Blackwell 전용 추론 엔진

> 출처: [Basalt](https://github.com/jesdga95/basalt) (jesdga95 · GitHub README 직접 확인) · GeekNews 경유(id=39712) · 정리일 2026-12-26

## 한 줄 요약

**VRAM에 못 들어가는 MoE expert를 시스템 RAM에 두고 필요할 때 불러와, Blackwell 세대 GPU 전용이라는 하드웨어 제약과 맞바꿔 소비자용 GPU 한 장으로 더 큰 모델을 돌린다.**

## 핵심 포인트

- MoE 모델은 토큰마다 일부 expert만 활성화한다는 특성을 이용해, GPU에 못 들어가는 expert만 RAM에 둬도 ***손해가 제한적***이라는 설계.
- 지원 GPU는 NVIDIA Blackwell(sm_120/121)뿐이다. Linux/Windows x64 AVX2, DGX Spark·RTX Spark 등 ***특정 세대로 하드웨어가 못박혀*** 있어 범용성은 낮다.
- README 자체에는 벤치마크 수치가 없다(정밀도 문서에 BF16 대비 KLD만 언급). Slack에 인용된 "180 tok/s, 7개 엔진 중 1위"는 2차 보도 경유이고, 다른 2차 보도는 35B 모델 473 tok/s라는 ***다른 숫자***를 제시해 출처 간 수치가 일치하지 않는다.
- MIT 라이선스지만 Strata(MIT)·Infernix(Apache-2.0)·llama.cpp/ggml(MIT)·NInfer(Apache-2.0) 커널을 가져다 쓴다. ***경쟁 엔진을 베이스로 또 다른 전용 엔진을 쌓는*** 생태계다.
- 사전빌드 Linux 바이너리는 Ubuntu 22.04에서 glibc 버전 미스매치로 실행 불가, Windows는 VC++ 재배포 패키지 누락 시 크래시가 나는 등 설치 난이도가 상당히 높다.

## 인상 깊은 문장

> "what does not fit in VRAM (the experts of a mixture-of-experts model) in system RAM."

## 댓글

news.hada.io 전면 차단으로 hada 댓글 수·여론은 확인 불가. HN/Lobsters 큐레이션 여부도 미확인. 2차 보도가 인용한 "473 tok/s", "22GB VRAM" 수치는 전부 저자 자체 벤치마크이거나 제3자의 1회성 테스트이고 재현 조건이 공개되지 않아, 정직하게 미검증으로 남긴다.

## 내 생각 · 적용점

핵심 전이 1 — Basalt는 README에서 Strata의 커널을 직접 가져다 쓴다고 밝힌다. [[2026-10-05-strata-qwen38-flash-next-local-inference]]에서 다룬 "작은 모델이 먼저 찍고 큰 모델이 검증"하는 전략과는 다른 길(최신 GPU 전용 최적화)로 같은 문제(소비자 GPU로 대형 MoE 실행)를 풀고 있다. 추론 엔진 생태계가 서로의 커널을 재사용하며 빠르게 파편화·재조합되는 중임을 보여준다.

핵심 전이 2 — [[2026-12-05-deepseek-v4-1-flash-748b-single-gpu-ram-offload]]와 "GPU 1장 + RAM 오프로드" 구조는 같지만, 그 사례는 RTX 4090(범용 소비자 GPU) + RAM 약 470GiB로 748B 모델을 돌리는 극단적 사례였다. Basalt는 반대로 "최신 세대 GPU(Blackwell)에 종속되는 대신 엔진 자체 속도를 최적화"하는 쪽을 택했다. 로컬 추론 비용 구조를 "저사양 GPU + 거대 RAM" vs "최신 GPU + 전용 엔진"의 두 축으로 나눠볼 수 있다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. 온다 CRS는 망분리·온프레미스 추론이 필요할 수 있는 B2B 환경이지만, Basalt는 Blackwell 세대 GPU로 하드웨어가 못박혀 있어 범용 추론 인프라로 쓰기엔 제약이 크다. 전이 가능한 원칙만 남기면, "모델이 아니라 메모리/하드웨어 구성이 로컬 실행의 관문"이라는 점이다. 온프레미스 추론을 검토할 때 모델 선택보다 먼저 GPU 세대·VRAM·RAM 조합부터 확정해야 한다는 교훈.

## 연관 자료

- [[2026-10-05-strata-qwen38-flash-next-local-inference]] — Basalt가 커널을 가져다 쓴 원조 엔진, 같은 Qwen3.8-Flash-Next를 다른 하드웨어 전략으로 돌림.
- [[2026-12-05-deepseek-v4-1-flash-748b-single-gpu-ram-offload]] — 같은 "GPU+RAM 오프로드" 구조의 반대쪽 극단 사례(최신 GPU 대신 거대 RAM).

## 한 달 뒤 회고

2027-01-26 즈음, Basalt GitHub 저장소에 공식 벤치마크 수치가 게시됐는지, Ubuntu 22.04 호환성 이슈가 해결됐는지 확인.

---
title: "nvdriver (GeekNews) — Rust로 NVIDIA 독점 커널 드라이버를 대체해 메모리 대역폭을 26.8% 끌어올린 프로젝트"
source_title: "nvdriver - Rust로 만든 NVIDIA GPU용 리눅스 커널 드라이버"
source_url: "https://news.hada.io/topic?id=38134"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38134"
published_at: "2026-12-01"
summarized_at: "2026-12-01"
category: "engineering"
tags: ["rust", "nvidia", "커널드라이버", "cuda", "출처한계"]
---

# nvdriver — Rust로 만든 NVIDIA GPU용 리눅스 커널 드라이버

> 출처: [nvdriver](https://news.hada.io/topic?id=38134) (GeekNews) · 정리일 2026-12-01

## 한 줄 요약

**NVIDIA 독점 커널 드라이버를 그대로 대체하면서도 기존 CUDA 라이브러리·PyTorch를 수정 없이 쓸 수 있도록 설계된 Rust 드라이버로, 자체 벤치마크에서 Tesla V100 메모리 대역폭을 26.8% 끌어올렸고 CUDA 호환성 검사 77개를 통과했다.**

## 출처 한계 — 먼저 밝힘

`news.hada.io` WebFetch가 ENOTFOUND로 막혀 원문·저장소·제작자 신원을 확인하지 못했다. Slack 발췌는 "Maxwell/Pascal과 Turing 이후 GPU…"에서 끊겨, 어떤 세대의 GPU까지 지원하는지는 불완전하다. 26.8%·77개라는 수치는 "프로젝트 자체 테스트" 결과로, 제3자 재현이나 독립 검증 여부는 확인하지 못했다.

## 핵심 포인트

- NVIDIA 독점 커널 드라이버를 ***그대로 대체***하는 것을 목표로 하며, 기존 CUDA 라이브러리와 PyTorch를 ***수정 없이*** 사용하도록 설계됐다.
- 소비자용 GPU끼리 데이터를 직접 주고받는 ***P2P 전송***과, ***NVENC 동시 인코딩 세션 제한 해제*** 등을 목표로 한다 — 둘 다 NVIDIA가 소비자용 카드에서 소프트웨어적으로 제한해온 기능이다.
- 프로젝트 자체 테스트에서 Tesla V100의 메모리 대역폭이 ***26.8% 증가***했다. 같은 VFIO 가상 머신에서 HBM2 클럭을 높인 nvdriver와 NVIDIA 독점 드라이버를 STREAM Triad로 비교한 결과다.
- Tesla V100 8장에서 ***CUDA 호환성 검사 77개를 통과***했다. Maxwell/Pascal과 Turing 이후 GPU는(여기서 Slack 발췌 끊김) 지원 범위가 다를 가능성이 있다.

## 인상 깊은 문장

원문 미확보로 생략한다.

## 댓글

hada 댓글 수·HN 등 타 사이트 큐레이션 여부 확인 불가.

## 내 생각 · 적용점

[[2026-09-17-nvidia-cuda-rust-gpu-kernels]]가 "커널 작성 자체를 Rust로"에 초점을 맞춘 반면, 이 글은 한 단계 더 내려가 "커널 드라이버 자체를 Rust로" 대체하는 더 과감한 시도다. 소비자 GPU의 P2P·인코딩 제한을 소프트웨어 드라이버 교체로 풀겠다는 접근은, 벤더가 의도적으로 걸어둔 제약을 재작성으로 우회한다는 점에서 라이선스·보증 범위 질문을 피해가기 어려울 것으로 보이나, 원문이 없어 프로젝트가 이 부분을 어떻게 다루는지는 확인하지 못했다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 온다의 업무 범위에 GPU 커널 드라이버 교체가 들어올 일은 없다. 다만 "벤더의 소프트웨어 제한이 실제 하드웨어 한계가 아닌 경우가 있다"는 관찰 자체는, PMS/CRS 연동에서 벤더 API가 라이선스 등급별로 걸어둔 소프트웨어 제한을 마주할 때 "이게 진짜 기술적 한계인가"를 되묻는 습관으로만 전이 가능하다.

## 연관 자료

- [[2026-09-17-nvidia-cuda-rust-gpu-kernels]] — 같은 NVIDIA+Rust 축, 커널 코드 작성 쪽 선행 사례.
- [[2026-11-29-claude-code-gpu-kernel-nanogpt-experiment]] — GPU 커널 작업을 AI 에이전트에 맡긴 별도 실험, 검토 없는 자동화의 위험성을 다룬다.

## 한 달 뒤 회고

2027-01 즈음, nvdriver 저장소의 실제 스타 수·NVIDIA 쪽 반응(묵인/견제)이 있었는지, 26.8% 수치의 독립 재현 보고가 나왔는지 확인한다.

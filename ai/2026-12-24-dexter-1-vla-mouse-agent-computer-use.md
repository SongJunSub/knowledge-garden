---
title: "Dexter-1 — AI 에이전트의 마우스 조작을 전담하는 8억 파라미터 모델, 벤치마크 수치는 README가 아니라 2차 집계 사이트에만 있다"
source_title: "Dexter-1 0.8B"
source_url: "https://github.com/Steelman-Labs/dexter"
source_name: "GitHub (Steelman Labs)"
referrer_url: "https://news.hada.io/topic?id=39592"
published_at: "2026-12-10"
summarized_at: "2026-12-24"
category: "ai"
tags: ["vla", "computer-use", "ai-agent", "open-weight", "steelman-labs"]
---

# Dexter-1

> 출처: [Dexter-1 0.8B](https://github.com/Steelman-Labs/dexter) (GitHub, Steelman Labs) · GeekNews 경유 · 정리일 2026-12-24
>
> **출처 한계.** news.hada.io 차단. GitHub README는 직접 확인했지만, ***92.1%(HardBench)·98.9%(ComponentBench) 같은 핵심 벤치마크 수치는 README에 없다*** — ai-tldr.dev 같은 2차 집계 사이트에만 있고, Steelman Labs 자체 발표치라는 꼬리표가 붙어 있다. Hugging Face 모델 카드 원문도 직접 열지 못했다.

## 한 줄 요약

**상위 언어 모델(GPT-6.2 Sol 등)이 "무엇을 할지"를 정하면, Dexter-1은 화면을 보며 다음 커서 위치와 클릭·드래그·스크롤 동작을 텍스트 도구 호출 없이 직접 예측하는 0.8B 규모의 전용 "손" 모델이다 — Apache 2.0으로 공개됐지만, 지연시간·플랫폼 제약이 README에 꽤 솔직하게 적혀 있다.**

## 핵심 포인트

- 프레임과 마우스 상태를 보내는 클라이언트와 예측을 만드는 서버로 구성되며, Apple 실리콘(MLX)·RunPod RTX 4090급 GPU·Windows NVIDIA GPU에서 서버 실행 가능.
- Claude Code 플러그인으로도 설치 가능(`claude plugin install dexter@dexter`) — 코딩 에이전트의 "눈과 손"을 분리하는 설계 방향과 맞닿아 있다.
- ***README가 직접 명시하는 한계***가 많다: Mac(MLX) 경로는 왕복 지연 700ms 이상이라 "모델이 이 지연을 고려해 학습되지 않았다"고 경고하고, Windows ARM은 화면 캡처 패키지 부재로 미지원, Wayland에서는 출력 가능한 ASCII 문자만 입력 가능하다.
- 서버는 유휴 15분이면 자동 종료되고(옵션으로 변경 가능), 호스팅 API 세션은 무활동 300초면 끊기며, 화면 하나당 동시 세션은 1개뿐이다.
- Slack 발췌의 "33ms 간격 마우스 상태 4개, 133ms마다 다음 동작 예측"은 README에는 없는 세부라 원출처(릴리스 포스트)에서만 확인 가능한 수치로 남겨둔다.
- 벤치마크(HardBench 92.1%, ComponentBench 98.9%)는 전부 Dexter-1 단독이 아니라 ***GPT-6.2 Sol과 결합한 시스템 전체 성능***이며, Dexter-1 자체 GPU 비용은 수치에서 빠져 있다는 지적이 2차 출처에 있다.

## 인상 깊은 문장

> "the MLX path adds 700ms+ round-trip latency; the model was not trained with this latency in mind" (README 한계 섹션 요약)

## 댓글

hada 댓글 수 확인 불가(원문 차단).

## 내 생각 · 적용점

핵심 전이 1 — [[2026-10-27-gpt-6-1-terra-visual-reasoning-computer-use]]와 직접 비교된다. Terra는 시각 추론과 컴퓨터 사용을 "하나의 모델"이 겸하는 방향이고, Dexter-1은 "계획은 상위 모델, 손만 전담"하는 분업 방향이다 — 같은 "AI가 화면을 조작한다"는 목표를 ***통합 모델 vs 분업 구조*** 두 가지 설계로 풀고 있는 대비가 흥미롭다. 핵심 전이 2 — [[2026-12-22-pi-roam-earendil-agent-shared-workspace]]와는 권한 모델이 대조된다. Pi Roam은 샌드박스 없이 기기 전체 권한으로 동작하는 걸 기본값으로 삼는데, Dexter-1은 README에서 세션·지연·플랫폼 제약을 꽤 솔직하게 노출해 "아직 신뢰하고 전권을 맡길 단계는 아니다"라는 인상을 준다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). API가 없는 레거시 PMS/GDS 화면을 자동화해야 하는 경우, Dexter-1처럼 ***마우스 조작만 전담하는 저비용 특화 모델***은 Terra 같은 범용 모델보다 작업당 비용이 낮을 수 있다. 다만 README가 밝힌 700ms+ 지연은 실시간 예약 처리에는 부담이고, Wayland/ARM 미지원처럼 운영 환경을 가린다는 점도 PoC 전에 확인해야 한다.

## 연관 자료

- [[2026-10-27-gpt-6-1-terra-visual-reasoning-computer-use]] — 같은 "컴퓨터 사용" 목표를 통합 모델로 푸는 대조 사례.
- [[2026-12-22-pi-roam-earendil-agent-shared-workspace]] — 권한 모델이 정반대인 에이전트 작업공간.

## 한 달 뒤 회고 (2027-01-24)

HardBench/ComponentBench 수치가 독립 리더보드(Stagehand 등)에 등재됐는지, Hugging Face 모델 카드 원문을 직접 확인했는지 점검.

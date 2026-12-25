---
title: "AI 에이전트 샌드박스, Firecracker vs gVisor — '독립 커널이냐 유저스페이스 재구현이냐'는 호환성·KVM 가용성이 가른다"
source_title: "Firecracker vs gVisor: Sandbox Isolation for Untrusted and Agent-Generated Code"
source_url: "https://fly.io/learn/firecracker-vs-gvisor/"
source_name: "Fly.io 기술 블로그 (WebFetch 접속 실패, WebSearch 결과 요약으로 교차확인)"
referrer_url: "https://news.hada.io/topic?id=39643"
published_at: "확인 불가"
summarized_at: "2026-12-25"
category: "architecture"
tags: ["sandbox", "firecracker", "gvisor", "microvm", "ai-agent-security", "isolation", "kvm"]
---

# AI 에이전트 샌드박스, Firecracker vs gVisor

> 출처: [Firecracker vs gVisor: Sandbox Isolation for Untrusted and Agent-Generated Code](https://fly.io/learn/firecracker-vs-gvisor/) (Fly.io) · GeekNews 경유(news.hada.io/topic?id=39643) · 정리일 2026-12-25
>
> **출처 한계.** `news.hada.io`와 `fly.io` 둘 다 이 세션에서 egress 차단(ENOTFOUND)되어 원문을 직접 읽지 못했다. WebSearch가 반환한 요약과, 같은 주제를 다룬 blaxel.ai 블로그의 2차 교차확인으로 핵심 주장을 재구성했다. Fly.io 원문의 정확한 저자·발행일·구체 수치(벤치마크 값 등)는 검증하지 못했고, Slack 발췌에 있던 "E2B, AWS Lambda, Fly.io, Vercel Sandbox" 사용 사례 목록도 끝이 잘려 전체를 확인하지 못했다.

## 한 줄 요약

**AI 에이전트가 생성한 코드를 실행할 샌드박스로 Firecracker(각 샌드박스가 독립 Linux 커널을 가진 microVM)와 gVisor(유저스페이스에서 Linux 시스템 콜을 가로채 재구현) 중 무엇을 쓸지는, 작업마다 패키지 설치·DB·Docker Compose를 띄워야 하는 리눅스 호환성 요구와 KVM 가용성(베어메탈 vs 공유 클라우드 VM)이 가른다.**

## 핵심 포인트

- **아키텍처가 근본적으로 다르다** — Firecracker는 하드웨어 가상화(KVM)로 ***샌드박스마다 독립된 게스트 커널***을 실행하고, gVisor는 게스트 OS 없이 유저스페이스에서 Linux 시스템 콜 인터페이스를 ***직접 재구현***한다.
- **Firecracker가 맞는 경우** — 작업마다 패키지를 새로 설치하고 데이터베이스·Docker Compose 환경을 띄워야 하는, ***리눅스 호환성이 중요한 에이전트 워크로드***에 적합. 게스트가 진짜 커널이라 임의 바이너리·시스템콜이 거의 그대로 동작한다.
- **gVisor가 맞는 경우** — 쓰는 도구가 정해져 있어 호환성 검증을 이미 마쳤거나, ***KVM이 없는 클라우드 VM·Kubernetes·NVIDIA GPU*** 환경처럼 하드웨어 가상화를 중첩하기 어려운 조건에서 유리. gVisor 기본 플랫폼(systrap)은 KVM 없이도 동작한다.
- **호환성 vs 격리의 트레이드오프** — gVisor는 모든 시스템콜을 완벽히 에뮬레이션하지 못해 일부 리눅스 소프트웨어가 깨질 수 있는 반면, Firecracker는 공유 커널 컨테이너 대비 ***공격 표면 자체가 줄어든다***(커널 버그가 있어도 가상화 경계 하나를 더 넘어야 함).
- **실사용 사례(교차확인)** — AWS Lambda·Vercel Sandbox는 Firecracker, Google Cloud Run·GKE Sandbox·Modal은 gVisor를 쓴다고 Fly.io·blaxel.ai 양쪽에서 일치. Slack 발췌의 "E2B, AWS Lambda, Fly.io, Vercel Sandbox" 언급과도 방향이 맞는다(세부 매칭은 미확인).
- **정답은 "측정하라"** — 복수 출처가 공통적으로 "일반화된 벤치마크에 의존하지 말고 자신의 에이전트·툴체인 기준으로 직접 측정하라"고 권고한다.

## 인상 깊은 문장

> (WebSearch 요약 재인용, 원문 직접 인용 아님) "Firecracker runs near-native once the guest is up, while gVisor is near-native for CPU work but adds overhead on every system call" — 두 기술의 성능 특성 차이를 한 문장으로 요약.

## 댓글

**확인 불가.** hada 원문 접속이 차단돼 댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. 다만 Fly.io·blaxel.ai 외에도 dev.to·Vercel·Substack 등 복수의 독립 매체가 거의 동시에 같은 비교를 다루고 있어, 이 주제 자체에 대한 업계 관심이 높다는 정황은 있다.

## 내 생각 · 적용점

**핵심 전이 1 — "공유 커널 vs 독립 커널" 선택은 가든에 이미 여러 번 등장한 질문이다.** [[2026-11-09-replit-microvm-sandbox-rewrite]]는 Replit이 정확히 같은 이유로 "호스트 커널을 공유하던 샌드박스"를 Cloud Hypervisor+KVM 기반 microVM으로 전면 재작성한 사례였다 — 이번 글의 "Firecracker가 적합한 경우"와 Replit의 선택이 ***같은 결론(에이전트가 생성한 임의 코드를 돌리려면 독립 커널이 안전하다)***으로 수렴한다. 다만 Replit은 성능·이전 비용까지 감수하며 전면 재작성한 반면, 이 글은 "이미 KVM이 없거나 호환성이 보장됐다면 gVisor도 충분하다"는 더 상황 의존적인 결론이라는 차이가 있다.
**핵심 전이 2 — 신뢰 경계를 어디에 둘지는 [[2026-12-19-microsoft-ai-agent-platform-sandbox-internals]]의 "통제는 항상 에이전트 바깥에"라는 원칙과 맞닿는다.** Firecracker/gVisor 선택 자체가 "에이전트가 무엇을 하든 호스트에 닿지 못하게 하는 바깥쪽 경계를 어떻게 설계할 것인가"의 구체적인 구현 수준 문제다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 온다가 AI 에이전트에게 고객 데이터 정제 스크립트 실행, 일괄 요금 수정 코드 생성·실행 같은 작업을 맡기려 한다면, 그 코드를 돌릴 샌드박스 선택 기준으로 이 글의 질문이 그대로 적용된다 — "에이전트가 임의 패키지를 설치해야 하는가(Firecracker 쪽)" vs "정해진 도구만 쓰고 K8s/공유 클라우드 환경이라 KVM이 없을 수 있는가(gVisor 쪽)". 다만 현재 온다 인프라에 이런 임의 코드 실행 에이전트가 실제로 필요한 상황인지는 먼저 확인해야 하고, 작은 PoC라면 관리형 샌드박스 서비스(E2B 등)로 시작해 자체 구축 여부를 나중에 결정하는 편이 합리적이다.

## 연관 자료

- [[2026-11-09-replit-microvm-sandbox-rewrite]] — 같은 이유(에이전트 생성 코드의 격리)로 공유 커널에서 독립 커널 microVM으로 전환한 실제 사례.
- [[2026-12-19-microsoft-ai-agent-platform-sandbox-internals]] — "통제는 에이전트 바깥에 둔다"는 더 상위의 설계 원칙.

## 한 달 뒤 회고

- 2027-01-25 즈음: Fly.io 원문에 직접 접근 가능해졌는지 확인하고(접근 차단이 풀렸다면 저자·구체 벤치마크 수치 보강), 온다 내부에서 실제로 에이전트 코드 실행 샌드박스가 필요한 use case가 생겼는지 점검.

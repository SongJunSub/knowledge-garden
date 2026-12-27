---
title: "NVIDIA NOCA, Planner·Executor·Assessor로 쪼갠 컴퓨터 사용 에이전트를 터미널 하나에서 VM 8대로 병렬 실행하는 연구용 toolkit(상용 제품 아님)"
source_title: "NOCA (NVIDIA-Labs Open Computer Agent)"
source_url: "https://github.com/NVIDIA/NOCA"
source_name: "GitHub (NVIDIA)"
referrer_url: "https://news.hada.io/topic?id=39761"
published_at: "확인 불가(2차 소스는 v0.0.1 릴리스를 2026-12-16로 보도)"
summarized_at: "2026-12-27"
category: "ai"
tags: ["nvidia", "noca", "computer-use-agent", "openshell", "multi-vm", "planner-executor-assessor", "osworld"]
---

# NVIDIA NOCA, Planner·Executor·Assessor로 쪼갠 컴퓨터 사용 에이전트를 터미널 하나에서 VM 8대로 병렬 실행하는 연구용 toolkit

> 출처: [NOCA](https://github.com/NVIDIA/NOCA) (GitHub, NVIDIA) · GeekNews 경유(news.hada.io/topic?id=39761) · 정리일 2026-12-27
>
> **출처 한계**: news.hada.io는 이 세션에서 egress 차단(ENOTFOUND)으로 원문 댓글을 읽지 못했다(최근 10일 이상 같은 증상 반복). 대신 GitHub 공식 저장소 README(raw.githubusercontent.com/NVIDIA/NOCA/main/README.md)는 WebFetch로 직접 확인했고, 아래 아키텍처와 벤치마크 수치는 전부 이 README 기준이다. 다만 릴리스 날짜, 스타 수, "GitHub 트렌딩 1위" 같은 인기 지표는 README에 없고 2차 보도에서만 나와 신뢰도를 낮게 잡았다. 같은 이름의 또 다른 NVIDIA 프로젝트 NOOA(객체지향 코딩 에이전트 프레임워크)와 이름이 비슷해 혼동하기 쉬운데, 둘은 전혀 다른 프로젝트다.

## 한 줄 요약
**NOCA는 Planner가 계획을 세우고 Executor가 데스크톱·브라우저·터미널 도구로 실행하고 Assessor가 결과를 과제 요건과 대조해 평가하는 3단계 구조로 컴퓨터 사용 에이전트의 행동을 기록·분석하는 오픈소스 연구용 toolkit이며, 하나의 CLI에서 OpenShell 샌드박스 기반 VM 여러 대와 에이전트를 동시에 띄워 VM 8대에서 서로 다른 작업 8개를 병렬 수행하는 데모를 공개했다.**

## 핵심 포인트
- ***Planner, Executor, Assessor 역할 분리*** — Planner가 다음 단계를 제안하고 Executor가 컴퓨터·브라우저·터미널 도구로 실제 조작을 수행하며 Assessor가 결과를 과제 요건과 비교해 평가한다. README는 계획과 실행에 서로 다른 OpenAI 호환 엔드포인트(모델)를 지정할 수 있다고 명시하며, Assessor는 Planner 설정을 그대로 쓴다.
- ***OpenShell 샌드박스 위에서 에이전트 구동*** — 에이전트는 NVIDIA OpenShell 런타임의 샌드박스 안에서 돌고, 실제 조작 대상 기기(target machine)는 에이전트 샌드박스와 분리된다. CLI의 라우터가 공급자 자격증명을 샌드박스 밖에 유지하는 구조라고 README는 설명한다.
- ***터미널 하나에서 VM 여러 대와 에이전트를 동시에 생성·관리*** — 공개된 데모는 VM 8대, 샌드박스 8개, 서로 다른 작업 8개를 한 터미널에서 스크립트로 병렬 실행한다.
- **구성 요소** — Go로 짠 CLI, Python 에이전트 패키지, 대상 기기에서 도는 VM 서비스, 문서 사이트로 구성된다.
- **README가 밝히는 벤치마크(Claude Opus 5.5 등 사용)** — OSWorld 1.0(360개 과제) 완전성공 88.1%(부분점수 포함 90.8%), 더 어려운 OSWorld 2.1(108개 과제) 완전성공 44.4%(부분점수 83.0%), WebArena Verified 76.4%, MyPCBench(184개 과제) Opus 4.8 기준 63.6%, GPT-5.6-sol 기준 60.3%, WeaveBench(114개 과제) Opus 4.7 기준 42.1%.
- **라이선스와 스스로 거는 꼬리표** — NVIDIA 저작 코드는 Apache 2.0, README는 스스로를 "experimental toolkit for researchers"라고 못박아 상용 제품이 아님을 명시한다. arXiv 2612.29645 논문을 근거로 인용한다.

## 인상 깊은 문장
WebFetch 요약이 README에서 인용부호로 표시한 안전 설계 문구를 옮기면 다음과 같다(직접 원문 대조는 아니고 WebFetch 중간 요약 경유라 전적으로 1차 인용으로 취급하지 않는다).

> "sandbox policies, credential separation and tool approvals constrain agent access and actions"

## 댓글
hada 댓글 수, HN·Lobsters 큐레이션 여부 전부 확인 불가(news.hada.io 접속 차단). 정직하게 짚을 점 두 가지. 첫째, 일부 2차 매체의 "Nvidia's Open NOCA Agent Ran Claude to Finish 44% of OSWorld"라는 제목은 자칫 "VM 8대 데모의 성공률이 44%"로 오독하기 쉬운데, 실제로는 README의 OSWorld 2.1(더 어려운 버전) 완전성공률 44.4%를 가리키는 것으로 보이며 8개 VM 병렬 데모 자체의 성공률은 README에 수치로 나와 있지 않다. 둘째, 스타 수는 출처마다 7,853개부터 "트렌딩 1위, 9,000개 이상"까지 엇갈려 2차 보도 특유의 과장 가능성을 감안해야 한다.

## 내 생각 · 적용점
[[2026-10-23-nvidia-openshell-ai-agent-sandbox-runtime]]에서 다뤘던 "정책 엔진이 에이전트 프로세스 바깥에 있다"는 OpenShell의 설계 주장이, NOCA라는 구체적 상위 애플리케이션에서 "CLI 라우터가 공급자 자격증명을 샌드박스 밖에 유지한다"는 형태로 실제 쓰이는 모습을 확인했다. 다만 OpenShell 노트가 짚었듯 그 바깥 경계도 결국 같은 호스트 커널이라, NOCA 역시 같은 신뢰 가정을 그대로 물려받는다.

[[2026-12-22-pi-roam-earendil-agent-shared-workspace]]와는 샌드박스 철학이 정반대다. Pi Roam은 기본값이 샌드박스 없는 기기 전체 권한인 반면, NOCA는 애초에 "에이전트 샌드박스와 조작 대상 기기를 분리한다"는 것을 아키텍처의 출발점으로 삼는다. 같은 시기 컴퓨터 사용 에이전트 뉴스들이 보안 기본값을 놓고 계속 반대 방향으로 갈리는 흐름의 또 다른 사례다.

[[2026-12-24-dexter-1-vla-mouse-agent-computer-use]]가 보여준 "계획은 상위 모델, 손은 전용 모델"이라는 분업과 NOCA의 "Planner와 Executor에 서로 다른 모델을 지정할 수 있다"는 설계는 같은 축 위에 있다. 다만 NOCA는 거기에 Assessor라는 세 번째 역할, 즉 결과 평가를 실행과 분리하는 단계를 하나 더 둔다는 점에서 한 단계 더 나아간 구조다.

## 호스피탈리티 / CRS 적용 포인트
적용 가능성 있음(제한적). 다수 파트너 호텔의 PMS·GDS 화면을 동시에 열어두고 회귀 테스트를 돌려야 하는 상황이라면, NOCA의 "계획(Planner)·실행(Executor)·평가(Assessor)를 역할별로 쪼개고 평가 단계는 실행에 쓴 모델과 다른 모델로 맡길 수 있다"는 설계가 참고할 만한 원칙을 준다. 평가 로직이 실행 로직과 같은 모델의 편향을 공유하지 않도록 분리해두는 것 자체가 QA 자동화에 옮길 만한 아이디어다. 다만 README가 스스로 "연구용 toolkit"이라 명시한 점, OSWorld 2.1 기준 완전성공률이 44.4%에 그친다는 점을 보면 지금 당장 상용 QA 파이프라인에 그대로 들여오기엔 거리가 있고, 작은 범위의 PoC로 먼저 검증하는 편이 맞다.

## 연관 자료
- [[2026-10-23-nvidia-openshell-ai-agent-sandbox-runtime]] — NOCA가 실제로 올라타는 샌드박스 런타임, 정책과 자격증명 분리 설계가 구체 적용된 사례.
- [[2026-12-22-pi-roam-earendil-agent-shared-workspace]] — 샌드박스 없는 기기 전체 권한을 기본값으로 삼는 정반대 설계 대조.
- [[2026-12-24-dexter-1-vla-mouse-agent-computer-use]] — 역할별로 다른 모델을 쓰는 분업 철학의 유사 사례(계획과 손의 분리).

## 한 달 뒤 회고
2027-01-27 즈음, v0.0.2 이후 버전에서 독립 보안 감사나 스타 수가 안정된 수치로 교차확인되는지, OSWorld 2.1 완전성공률이 개선됐는지, 실제 기업 도입 사례나 OpenShell 외 다른 샌드박스 런타임과의 연동 사례가 나왔는지 점검한다.

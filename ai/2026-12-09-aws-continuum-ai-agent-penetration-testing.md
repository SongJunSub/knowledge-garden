---
title: "AWS Continuum으로 AI 에이전트 침투 테스트 시작하기(AWS 기술블로그) — 방어도 공격자처럼 ***예산 안에서*** 돌린다"
source_title: "AWS Continuum을 활용한 AI 에이전트 기반 웹 애플리케이션 침투 테스트 시작하기"
source_url: "https://aws.amazon.com/ko/blogs/tech/getting-started-with-aws-continuum-penetration-testing/"
source_name: "AWS 기술 블로그"
referrer_url: "https://aws.amazon.com/ko/blogs/tech/getting-started-with-aws-continuum-penetration-testing/"
published_at: "2026-12-09"
summarized_at: "2026-12-09"
category: "ai"
tags: ["aws-continuum", "penetration-testing", "ai-agent-security", "agentcore", "aws"]
---
# AWS Continuum으로 AI 에이전트 침투 테스트 시작하기(AWS 기술블로그) — 방어도 공격자처럼 ***예산 안에서*** 돌린다

> 출처: [AWS Continuum을 활용한 AI 에이전트 기반 웹 애플리케이션 침투 테스트 시작하기](https://aws.amazon.com/ko/blogs/tech/getting-started-with-aws-continuum-penetration-testing/) (AWS 기술 블로그) · 정리일 2026-12-09

## 한 줄 요약

**AWS Continuum은 AI 에이전트가 소스 코드와 문서를 분석해 웹 애플리케이션 취약점을 자동으로 탐지하는 침투 테스트 서비스다. 에이전트 스페이스 생성, 도메인 소유권 검증, VPC 연결 같은 절차로 테스트를 체계화하고, 비용 추정 기능으로 테스트 예산 자체를 관리 대상으로 만든 것이 특징이다.**

## 핵심 포인트

- **AI 에이전트가 직접 코드·문서를 분석** — AWS Continuum의 에이전트가 소스 코드와 문서를 분석해 웹 애플리케이션의 취약점을 자동으로 탐지한다.
- **체계적인 설정 절차** — 관리 콘솔에서 에이전트 스페이스를 생성하고 도메인 소유권을 검증해야 테스트를 시작할 수 있다. 임의의 대상을 바로 테스트할 수 없게 만든 절차적 안전장치다.
- **VPC 연결과 자원 등록** — 보안 환경을 구성하려면 VPC 연결과 테스트 대상 자원 등록이 필요하다.
- **비용 추정 기능** — 테스트 전에 ***비용을 추정***해 예산을 관리할 수 있다는 점이, "에이전트를 무제한으로 풀어놓지 않는다"는 설계 철학을 보여준다.
- **일시 중지·재개가 가능한 결과 보고서** — 발견된 취약점은 보고서로 생성되며, 테스트를 실행 중 일시 중지하고 나중에 재개할 수 있다.

## 인상 깊은 문장

> "VPC 연결 및 자원 등록을 통해 보안 환경을 구성하며, 비용 추정 기능을 통해 테스트 예산을 관리합니다." — Slack TechArticles 봇 발췌 원문

## 댓글

**원문 직접 접속 실패, 간접 교차확인함.** aws.amazon.com은 WebFetch로 ENOTFOUND(네트워크 허용 목록 밖)였다. WebSearch로는 AWS Continuum 자체의 맥락을 확인할 수 있었다 — Continuum은 2026년 6월 "AWS Security Agent"를 재브랜딩해 출시된 플랫폼이고, 침투 테스트 기능은 그 핵심 구성요소로 이미 일반 공급(GA) 단계였다. 2026년 12월 re:Invent에서는 "Continuum for agents"(AWS/Azure/GCP 전역의 등록되지 않은 섀도 에이전트까지 탐지), "Continuum for threats", "Continuum for software supply chain"이 추가 발표됐다(둘 다 게이트 프리뷰). 다만 이 블로그 글이 정확히 어떤 시점·버전의 "시작하기" 가이드인지, Slack 발췌의 세부 절차(에이전트 스페이스 생성 플로우 등)는 원문 없이는 확인할 수 없었다.

## 내 생각 · 적용점

### 핵심 전이 1 — "모델이 아니라 정책 엔진·절차가 경계를 쥔다"는 반복 원칙과의 만남

같은 배치에서 정리한 [[2026-12-09-nongshim-ai-agent-multilayer-security-reinvent]]의 "인증만으로는 부족하며 정책 엔진이 인가한다"는 원칙이 여기서도 보인다 — 침투 테스트 에이전트조차 도메인 소유권 검증·VPC 등록 같은 ***절차적 게이트***를 거쳐야 움직인다. 공격을 모사하는 에이전트일수록 더 엄격한 범위 제한이 필요하다는 역설이다.

### 핵심 전이 2 — 비용 추정 = 에이전트 자율성에 대한 예산 제약

[[2026-12-06-coding-agent-security-guide-for-enterprises]], [[2026-12-04-aws-inspector-agentcore-cve-impact-assessment]]와 같은 "엔터프라이즈 AI 에이전트 보안" 축에 합류한다. 특히 "비용 추정 기능으로 테스트 예산을 관리"하는 설계는, 에이전트의 범위를 기술적 권한만이 아니라 ***경제적 한도***로도 제한한다는 점에서 눈에 띈다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적) — CRS/PMS가 자체 웹 애플리케이션의 보안 점검을 AI 에이전트에 맡긴다면, "도메인 소유권 검증 → VPC 등록 → 비용 한도 설정" 같은 절차적 게이트를 먼저 두는 패턴은 그대로 참고할 수 있다. 다만 이 정도 자동화 침투 테스트를 실제로 도입할 단계인지는 별개 판단이 필요하다.

## 연관 자료

- [[2026-12-09-nongshim-ai-agent-multilayer-security-reinvent]] — "인증 아닌 정책 엔진이 인가한다"는 같은 re:Invent 2026 보안 원칙
- [[2026-12-06-coding-agent-security-guide-for-enterprises]] — 엔터프라이즈 AI 에이전트 보안 가이드
- [[2026-12-04-aws-inspector-agentcore-cve-impact-assessment]] — AWS 에이전트 보안 도구 계열

## 한 달 뒤 회고

*(2027-01-09 즈음 — aws.amazon.com 접속이 가능해지면 실제 설정 절차와 "Continuum for agents" 신기능과의 관계를 재확인.)*

---
title: "MarkAny의 AI-DLC 도입 여정, Kiro와 AWS 관리형 서비스로 AnyMarkSAFER SaaS를 4주 만에 개발하기 (AWS 기술 블로그, MarkAny 고유 사례 교차확인 실패)"
source_title: "MarkAny의 AI-DLC 도입 여정: Kiro와 AWS 관리형 서비스로 AnyMarkSAFER SaaS를 4주 만에 개발하기"
source_url: "https://aws.amazon.com/ko/blogs/tech/markany-ai-dlc-anymarksafer-saas-with-kiro/"
source_name: "AWS 기술 블로그(한국)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-21"
category: "engineering"
tags: ["ai-dlc", "kiro", "aws", "vendor-content", "saas-migration", "harness-engineering"]
---

# MarkAny의 AI-DLC 도입 여정, Kiro와 AWS 관리형 서비스로 AnyMarkSAFER SaaS를 4주 만에 개발하기 (AWS 기술 블로그)

> 출처: [MarkAny의 AI-DLC 도입 여정: Kiro와 AWS 관리형 서비스로 AnyMarkSAFER SaaS를 4주 만에 개발하기](https://aws.amazon.com/ko/blogs/tech/markany-ai-dlc-anymarksafer-saas-with-kiro/) (AWS 기술 블로그) · Slack `#개발-뉴스-dev-news` 경유(GeekNews 아님) · 정리일 2026-12-21
>
> **출처 한계를 먼저 밝힌다.** `aws.amazon.com` 도메인이 이 세션에서도 egress 차단(`ENOTFOUND`)되어 원문을 한 줄도 읽지 못했다. WebSearch로도 "MarkAny AI-DLC AnyMarkSAFER" 조합의 고유 사례는 전혀 찾지 못했다 — 검색되는 건 AI-DLC 방법론 일반론과 AWS 서밋 서울 2026 "AI-DLC 챌린지" 우승팀(현대해상·LG유플러스·SK AX) 뿐이고 MarkAny는 이 목록 어디에도 없다. 이 노트는 **Slack TechArticles 봇 발췌 4문장(마지막 문장 끊김)**과, 이 가든에 이미 쌓인 동일 시리즈 사례(셀트리온제약·GS SHOP·넷마블넥서스·모두의주차장·W컨셉 등)의 **반복 구조**에 의존해 재구성했다. "5개월 예상 범위를 4주로" 라는 압축비는 MarkAny 고유 수치로서는 검증 전이다.

## 한 줄 요약

**MarkAny가 온프레미스 보안 제품을 중소기업용 AnyMarkSAFER SaaS로 전환하면서 AWS AI-DLC 방법론과 Kiro를 도입해 "예상 5개월짜리 개발 범위를 4주로 줄였다"고 주장하는 AWS 벤더 사례 글이다. 이 가든에는 이미 같은 틀 — 촉박한 일정·부족한 인력을 AI-DLC·Kiro로 푼다 — 의 사례가 여러 건 쌓여 있고, 압축비 숫자 자체보다 "AWS가 이 틀을 반복해서 파는 중"이라는 패턴이 더 신뢰할 만한 정보다.**

## 핵심 포인트

- Slack 발췌 기준: MarkAny는 기존 온프레미스 보안 제품을 중소기업용 AnyMarkSAFER SaaS로 전환하기 위해 AI-DLC를 도입했고, AWS 솔루션즈 아키텍트와 협력해 ***5개월 예상 개발 범위를 4주 만에 완료***했다고 주장한다.
- AI가 요구사항을 분석하고 개발 단위를 세분화해 수작업 중심의 비효율적인 인프라 구축 과정을 개선했다고 설명한다.
- 기존의 파편화된 문서와 개발 방식을 표준화하고 AWS 관리형 서비스를 활용해 개발 생산성을 극대화했다는 문장에서 발췌가 끊긴다.
- (일반론, MarkAny 고유 아님) AI-DLC는 Inception → Construction → Operation 3단계로 구성되고, Kiro의 `.kiro/steering` 폴더에 단계별 규칙 파일을 넣으면 Kiro가 단계를 인식해 맞춤 산출물을 생성하는 구조다 — 이는 셀트리온제약·GS SHOP 등 다른 AWS 사례 글에서 공통적으로 설명하는 엔진이다.

## 인상 깊은 문장

> (Slack 발췌 그대로) "AI가 요구사항을 분석하고 개발 단위를 세분화하여 수작업 중심의 비효율적인 인프라 구축 과정을 개선함"

## 댓글

AWS 공식 기술 블로그 포스트라 hada 댓글·HN/Lobsters 큐레이션 대상이 아니다. 벤더가 자사 도구(Kiro)와 AI-DLC 방법론을 홍보하는 세일즈 콘텐츠라는 이해관계를 전제로 읽어야 한다.

## 내 생각 · 적용점

### 핵심 전이 1 — 같은 틀이 회사만 바꿔가며 반복된다

"촉박한 일정+인력 부족 → AI-DLC/Kiro 도입 → 극적 단축" 서사는 이 가든에서만 이미 여러 번 등장한다([[2026-09-14-celltrion-pharm-ai-dlc-kiro-oms]], [[2026-09-16-gs-shop-ai-dlc-search-recommendation]], [[2026-10-23-wconcept-dotnet-modernization-aws-transform-kiro]], [[2026-10-16-modooparking-ai-voice-parking-ai-dlc]], [[2026-10-08-netmarble-nexus-kiro-adoption-journey]]). 개별 압축비(3일, 4주, 7주…)를 그 자체로 믿기보다, **"AWS가 AI-DLC를 영업 자료로 반복 사용 중"이라는 메타 패턴**을 신뢰하는 편이 더 안전하다.

### 핵심 전이 2 — 검증 가능한 재현 조건이 없는 숫자는 마케팅이다

"5개월을 4주로"라는 압축비는 비교 기준선(5개월 추정의 근거, 팀 규모, 범위 변경 여부)이 전혀 공개되지 않은 채 제시된다. 재현 조건이 없는 압축비 숫자는 그 자체로 벤치마크가 아니라 마케팅 문구로 읽어야 한다는 원칙과 정확히 같은 패턴이다.

## 호스피탈리티 / CRS 적용 포인트

CRS/PMS의 온프레미스→SaaS 전환 프로젝트 범위를 산정할 때, 압축비 숫자 자체를 벤치마크로 삼기보다 "AI가 요구사항을 단위로 쪼개 산출물을 역추적 가능하게 만드는 구조"라는 방법론만 참고할 가치가 있다. 적용 가능성 있음(제한적) — 수치는 신중히, 구조만 차용.

## 연관 자료

- [[2026-09-14-celltrion-pharm-ai-dlc-kiro-oms]] — 같은 AI-DLC·Kiro 벤더 사례 시리즈
- [[2026-09-16-gs-shop-ai-dlc-search-recommendation]] — 같은 시리즈, 검색·추천 도메인
- [[2026-10-08-netmarble-nexus-kiro-adoption-journey]] — 같은 시리즈, 조직 확산 관점

## 한 달 뒤 회고

*(2027-01-21 즈음 — AWS AI-DLC/Kiro 사례 시리즈가 이번 달에도 계속 쌓였는지, 압축비 숫자가 독립적으로 검증된 사례가 하나라도 나왔는지, 우리 조직의 CRS SaaS 전환 계획에 AI-DLC 구조(요구사항 단위화·역추적 가능한 산출물 체인)를 실제로 적용해봤는지 기록.)*

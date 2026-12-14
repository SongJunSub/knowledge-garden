---
title: "삼성전자 영상디스플레이 사업부의 AI-DLC로 만드는 Amazon Bedrock AgentCore 기반 멀티 계정 통합 대시보드 (AWS 기술블로그, 원문 네트워크 차단) — 콘솔 숙련도가 아니라 질문하는 능력이 접근 장벽이 되게 하다"
source_title: "삼성전자 영상디스플레이 사업부의 AI-DLC로 만드는 Amazon Bedrock AgentCore 기반 멀티 계정 통합 대시보드"
source_url: "https://aws.amazon.com/ko/blogs/tech/how-to-build-multi-account-dashboard-with-amazon-bedrock-agentcore/"
source_name: "AWS 기술블로그(한국)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-14"
category: "architecture"
tags: ["bedrock-agentcore", "samsung", "multi-account", "governance", "ai-dlc", "finops", "dashboard"]
---

# 삼성전자 영상디스플레이 사업부의 AI-DLC로 만드는 Amazon Bedrock AgentCore 기반 멀티 계정 통합 대시보드 (AWS 기술블로그)

> 출처: [삼성전자 영상디스플레이 사업부의 AI-DLC로 만드는 Amazon Bedrock AgentCore 기반 멀티 계정 통합 대시보드](https://aws.amazon.com/ko/blogs/tech/how-to-build-multi-account-dashboard-with-amazon-bedrock-agentcore/) (AWS 기술블로그) · Slack `#개발-뉴스-dev-news`(TechArticles 봇) 경유 · 정리일 2026-12-14
>
> **출처 한계**: `aws.amazon.com`은 WebFetch ENOTFOUND로 열람 불가했다. WebSearch로도 이 특정 사례(삼성전자 VD사업부)는 찾지 못했고, 대신 같은 AWS 블로그의 "삼성전자 로봇 설비 데이터" 사례(QuickSight 대시보드 + Bedrock AgentCore 자연어 챗봇, Part1/Part2 구성)가 검색됐다 — 이는 삼성전자가 여러 사업부에서 반복적으로 "AgentCore 기반 자연어 조회" 패턴을 쓰고 있다는 정황이지 이번 VD사업부 기사 자체의 확인은 아니다.

## 한 줄 요약

**삼성전자 영상디스플레이(VD) 사업부는 수백 개 AWS 계정에 흩어진 거버넌스·비용 데이터를 Amazon Bedrock AgentCore 기반 자연어 조회로 통합했고, AI-DLC(AI 주도 개발 생명주기) 방식으로 개발해 "AWS 콘솔에 익숙하지 않은 현업 담당자도 직접 데이터를 확인할 수 있게" 만든 것이 핵심 성과다 — 접근 장벽을 낮춘 대상이 '권한'이 아니라 '콘솔 숙련도'라는 점이 이 사례의 특이점이다.**

## 핵심 포인트

- **문제: 수백 개 계정에 흩어진 거버넌스·비용 데이터** — 삼성전자 VD사업부는 수백 개의 AWS 계정을 운영하면서 계정별 거버넌스 상태와 비용 데이터를 통합해서 볼 방법이 없었다.
- **해법: 자연어 질의 + 권한별 데이터 격리** — Amazon Bedrock AgentCore를 활용해 "이 계정의 이번 달 비용이 얼마야?" 같은 자연어 질문으로 계정 상태를 조회할 수 있게 했고, 조회자의 권한에 따라 접근 가능한 데이터를 격리했다.
- **AI-DLC 방법론으로 개발 자체를 가속** — AI-DLC(AI-Driven Development Life Cycle) 기반 개발 프로세스를 통해 구축했다는 점이 강조된다. 같은 AWS 블로그에는 AI-DLC로 MVP를 단 2일 만에 완성한 다른 사례(웅진씽크빅 북큐레이터 에이전트)도 있어, AI-DLC가 AWS 생태계 안에서 반복적으로 쓰이는 개발 방법론 브랜드로 자리잡는 중임을 시사한다.
- **진짜 장벽은 권한이 아니라 숙련도였다** — "콘솔 숙련도와 관계없이 현업 담당자가 직접 데이터를 확인"한다는 설명은, 이 사례의 진짜 문제가 "누가 볼 수 있는가"(권한)가 아니라 "AWS 콘솔을 다룰 줄 아는가"(숙련도)였음을 드러낸다. 자연어 인터페이스가 해결한 건 보안 문제가 아니라 UX 문제다.

## 인상 깊은 문장

> (원문 미열람으로 직접 인용 생략.)

## 댓글

Slack TechArticles 봇이 AWS 기술블로그를 직접 긁어온 글로 hada 댓글 수·HN/Lobsters 큐레이션은 해당 없음. Slack 스레드 답글 1개의 본문은 확인하지 못했다. "수백 개 계정"이라는 규모 표현이 정확히 몇 개인지, 어떤 비용 데이터 소스(Cost Explorer, CUR 등)를 썼는지는 원문 미열람으로 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든의 AgentCore 운영가시성 노트군과 같은 패턴, 다른 조직

[[2026-12-11-awsops-agentcore-operational-visibility-part2]]는 "1부가 조회 도구를 연결했다면 2부는 그 도구들로 토폴로지를 그린다"고 AgentCore 기반 운영 질의응답의 발전 과정을 다뤘다. 이번 삼성 사례는 같은 AgentCore 자연어 조회 패턴을 "비용·거버넌스 대시보드"라는 다른 용도에 적용한 것이다. [[2026-11-27-aws-multi-account-region-network-topology-viz]]의 "전용 서버 없이 CloudFormation·CodeBuild로 멀티 계정 리소스를 수집해 시각화"하는 접근과도 같은 문제의식(멀티 계정 가시성 확보)을 공유하되, 이쪽은 AgentCore라는 AI 인터페이스로 그 문제를 풀었다는 차이가 있다.

### 핵심 전이 2 — "권한 격리"와 "숙련도 장벽 제거"는 다른 문제인데 한 기능으로 묶였다

자연어 인터페이스는 "누구나 쉽게 질문할 수 있다"는 접근성 향상과 "권한에 따라 다른 데이터를 보여준다"는 보안 격리를 동시에 약속한다. 하지만 이 둘은 원래 독립적인 문제다 — 접근성이 좋아졌다고 격리가 저절로 보장되지는 않는다. 이 글이 둘을 한 문장으로 묶어 설명했다면, 실제로는 AgentCore의 권한 전달 메커니즘(세션별 IAM 역할 매핑 등)이 별도로 설계됐을 가능성이 높고, 이 부분이 이 사례의 진짜 기술적 핵심일 가능성이 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — 온다처럼 여러 호텔 체인·브랜드를 다중 계정/테넌트로 운영하는 B2B CRS라면, 운영팀·영업팀처럼 AWS 콘솔에 익숙하지 않은 현업 담당자가 "이번 달 A체인 예약 전환율이 얼마야?" 같은 자연어로 계정별 지표를 조회하게 하는 데 같은 패턴을 참고할 수 있다. 다만 핵심은 AgentCore 자체가 아니라 "질의 결과가 조회자의 권한 범위를 벗어나지 않도록 격리하는 설계"이므로, 도입 전에 그 권한 매핑 메커니즘부터 검증해야 한다.

## 연관 자료

- [[2026-12-11-awsops-agentcore-operational-visibility-part2]] — 같은 AgentCore 자연어 조회 패턴, 운영 가시성이라는 다른 용도
- [[2026-11-27-aws-multi-account-region-network-topology-viz]] — 같은 "멀티 계정 가시성" 문제의식, AI 없이 CloudFormation·CodeBuild로 수집·시각화하는 대조적 접근
- [[2026-11-23-hankookilbo-nci-neptune-agentcore]] — 같은 AgentCore, 다른 도메인(뉴스룸 이슈 그래프)에서의 활용 사례

## 한 달 뒤 회고

*(2027-01-14 즈음 — 원문을 열람할 수 있게 되면 실제 계정 수·비용 데이터 소스·권한 격리 메커니즘의 구체적 구현을 확인하고, AI-DLC가 AWS 생태계에서 얼마나 더 자주 언급되는지 추적한다.)*

---
title: "AI 에이전트로 AWS 운영 질문에 답하기 2부: Amazon Bedrock AgentCore로 운영 가시성 높이기 (AWS 기술블로그, 원문 세션 차단) — 1부가 조회 도구를 연결했다면, 2부는 그 도구들로 토폴로지를 그린다"
source_title: "AI 에이전트로 AWS 운영 질문에 답하기 – 2부: Amazon Bedrock AgentCore로 운영 가시성 높이기"
source_url: "https://aws.amazon.com/ko/blogs/tech/awsops-chapter2/"
source_name: "AWS 기술블로그(한국)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-11"
category: "architecture"
tags: ["bedrock-agentcore", "aiops", "observability", "topology-graph", "aurora"]
---
# AI 에이전트로 AWS 운영 질문에 답하기 2부: Amazon Bedrock AgentCore로 운영 가시성 높이기

> 출처: [AI 에이전트로 AWS 운영 질문에 답하기 – 2부: Amazon Bedrock AgentCore로 운영 가시성 높이기](https://aws.amazon.com/ko/blogs/tech/awsops-chapter2/) (AWS 기술블로그) · 정리일 2026-12-11
>
> **출처 한계**: `aws.amazon.com`은 WebFetch ENOTFOUND로 직접 열람 불가했다. 이 가든에 이미 [[2026-11-24-aws-ops-qa-bedrock-agentcore-part1]](1부)가 있어 그 노트의 "출처 한계" 추정("1부는 조회 도구 연결이라는 기반 작업, 분석·답변 생성은 후속 편")이 이번 2부에서 실제로 맞아떨어지는지 비교할 수 있었다.

## 한 줄 요약

**[[2026-11-24-aws-ops-qa-bedrock-agentcore-part1]]에서 AgentCore로 조회 도구를 연결한 데 이어, 이번 2부는 Aurora 인벤토리에 저장한 구성 정보로 리소스 간 연결 관계를 토폴로지 그래프로 시각화해 진입점부터 백엔드까지의 경로와 영향 범위를 분석하는 운영 가시성 단계를 다룬다.**

## 핵심 포인트

- **1부의 추정이 맞았다** — [[2026-11-24-aws-ops-qa-bedrock-agentcore-part1]] 작성 시점에 "1부는 조회 도구 연결에 집중하고 분석은 후속 편에서 다룰 것"이라고 추정했는데, 이번 2부가 정확히 그 분석·시각화 단계를 다룬다. 시리즈 구조에 대한 1부 추정이 2부 등장으로 검증된 드문 사례.
- **Aurora를 인벤토리 저장소로 쓴다** — 구성 정보(리소스 메타데이터, 연결 관계)를 Aurora에 저장해 쿼리 가능한 인벤토리로 만든다. 이는 AgentCore Gateway로 노출한 조회 도구(1부)가 실제로 당겨오는 데이터의 저장 계층이 된다.
- **토폴로지 그래프로 경로·영향 범위 추적** — 진입점(사용자 요청이 들어오는 지점)부터 백엔드까지의 경로를 그래프로 그려, 장애나 변경이 발생했을 때 영향 범위를 분석할 수 있게 한다. "이 리소스를 바꾸면 무엇이 영향받는가"라는 질문에 답하는 구조.
- **분산 관측 자료의 통일된 조회** — 여러 소스(로그, 메트릭, 설정)에 분산된 관측 자료를 동일한 조건으로 조회할 수 있게 해, 운영 가시성을 높이고 변경 검토를 지원한다는 목표를 제시한다.

## 인상 깊은 문장

> "토폴로지 그래프를 통해 진입점부터 백엔드까지의 경로를 파악하고 영향 범위를 분석함" — Slack 발췌 그대로

## 댓글

TechArticles 봇이 Slack에 직접 공유한 AWS 기술블로그 글로, GeekNews를 경유하지 않아 외부 댓글·반응 섹션이 없다. 그래프 구축에 실제로 쓴 그래프 DB나 시각화 도구(Neptune 등)는 Slack 발췌에 명시되지 않아 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — 시리즈 1부와의 직접 연결, "조회 도구 → 토폴로지 분석"이라는 자연스러운 단계

[[2026-11-24-aws-ops-qa-bedrock-agentcore-part1]]이 "AgentCore Gateway로 쿠버네티스·로그·메트릭을 도구화"하는 기반 작업이었다면, 이 2부는 그 도구들이 가져온 데이터를 **그래프로 엮어 "경로"와 "영향 범위"라는 상위 질문에 답하는** 단계다. 개별 도구 호출(1부)만으로는 "이 설정을 바꾸면 뭐가 영향받나"에 답할 수 없고, 토폴로지로 엮어야(2부) 비로소 그 질문이 풀린다는 교훈.

### 핵심 전이 2 — Neptune 온톨로지 계열과 같은 "그래프로 운영 질문에 답한다"는 패턴

이 가든에는 [[2026-11-10-eugene-group-neptune-ontology]], [[2026-11-20-miraeasset-bedrock-neptune-ontology]], [[2026-11-23-hankookilbo-nci-neptune-agentcore]] 등 Neptune 기반 온톨로지로 AgentCore 에이전트가 복잡한 관계 질문에 답하게 하는 사례가 이미 여러 건 쌓여 있다. 저장소가 Aurora냐 Neptune이냐는 다르지만, "관계형 질문에는 그래프 구조가 필요하다"는 같은 원칙이 반복된다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — 온다의 PMS/CRS 연동 아키텍처가 복잡해질수록(호텔 체인별 다른 연동, 여러 OTA 채널), "이 설정을 바꾸면 어떤 호텔·채널이 영향받는가"라는 질문에 즉답하는 토폴로지 그래프가 운영 장애 대응 시간을 줄이는 데 직접 적용 가능하다.

## 연관 자료

- [[2026-11-24-aws-ops-qa-bedrock-agentcore-part1]] — 계열, 이 글이 이어받는 시리즈의 1부(조회 도구 연결)
- [[2026-11-10-eugene-group-neptune-ontology]] — 계열, 그래프 구조로 운영 관계 질문에 답하는 같은 패턴
- [[2026-11-23-hankookilbo-nci-neptune-agentcore]] — 계열, AgentCore + 그래프 온톨로지 결합의 다른 사례

## 한 달 뒤 회고

*(2027-01-11 즈음 — 원문을 직접 확인해 그래프 구축 도구와 실제 운영 적용 사례(장애 대응 시간 단축 수치 등)를 점검.)*

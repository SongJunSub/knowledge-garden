---
title: "Text-to-SQL에서 AM Digital Twin까지, Bedrock AgentCore로 확장한 Datarize AI Studio (AWS) — 단일 질의응답 도구가 플랫폼형 에이전트 운영으로 넘어가는 경로"
source_title: "Text-to-SQL에서 AM Digital Twin까지: Amazon Bedrock AgentCore로 확장한 Datarize AI Studio"
source_url: "https://aws.amazon.com/ko/blogs/tech/datarize-ai-studio-text2sql-to-am-digital-twin-with-bedrock-agentcore/"
source_name: "AWS 한국 기술 블로그"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-01"
category: "ai"
tags: ["aws", "bedrock-agentcore", "text-to-sql", "digital-twin", "datarize", "agent-platform", "출처한계"]
---

# Text-to-SQL에서 AM Digital Twin까지, Bedrock AgentCore로 확장한 Datarize AI Studio (AWS)

> 출처: [Text-to-SQL에서 AM Digital Twin까지: Amazon Bedrock AgentCore로 확장한 Datarize AI Studio](https://aws.amazon.com/ko/blogs/tech/datarize-ai-studio-text2sql-to-am-digital-twin-with-bedrock-agentcore/) (AWS 한국 기술 블로그) · 정리일 2026-12-01
>
> **출처 한계를 먼저 밝힌다.** `aws.amazon.com` 전체 도메인이 이 세션에서 egress 차단돼 원문을 직접 읽지 못했다. WebSearch로 "데이터라이즈 DAIS AgentCore"를 교차확인했지만 이 사례를 다룬 자료는 찾지 못했다. "AM Digital Twin"의 AM이 무엇의 약어인지(Asset Management로 추정)도 발췌만으로는 확정할 수 없다.

## 한 줄 요약

**데이터라이즈가 사내 AI 플랫폼 DAIS(Datarize AI Studio)를 Amazon Bedrock AgentCore 기반으로 확장해, 기존의 단순 Text-to-SQL 방식에서 벗어나 플랫폼화된 에이전트 운영으로 업무 효율을 극대화한 사례(발췌 수준). 반복적인 운영 실무를 AI 에이전트가 지원해 구성원들이 전략적 업무에 집중하도록 협업 구조를 개선했다고 소개한다.**

## 핵심 포인트 (Slack 발췌 기준, 확대 해석하지 않음)

- 데이터라이즈가 사내 AI 플랫폼 ***DAIS***를 Amazon Bedrock AgentCore 기반으로 확장한 사례.
- 반복적인 운영 실무를 AI 에이전트가 지원해 구성원들이 ***전략적 업무에 집중***하도록 협업 구조 개선.
- 기존의 단순 Text-to-SQL 방식에서 벗어나 ***플랫폼화된 에이전트 운영***으로 업무 효율을 극대화.
- 제목이 명시하는 전환의 방향 — "질의응답 도구 하나"에서 "AM Digital Twin"(자산 전체를 모사·시뮬레이션하는 체계로 추정)까지, 기능 확장의 폭이 꽤 크다는 점이 눈에 띄지만 구체 아키텍처는 미확인.

## 인상 깊은 문장

> "Text-to-SQL에서 AM Digital Twin까지" (제목, Slack 발췌 재인용) — 질의응답 도구와 디지털 트윈 사이의 거리가 이 글이 다루는 확장의 크기를 그대로 보여준다.

## 댓글

GeekNews를 거치지 않은 Slack TechArticles 직공유, hada 댓글·HN/Lobsters 큐레이션 해당 없음. AWS 자사 서비스(Bedrock AgentCore)를 홍보하는 벤더 블로그 특성상, "업무 효율을 극대화"라는 표현에 비해 실제 운영 지표(정확도, 비용, 장애 대응)는 이 노트 수준에서 확인되지 않았다.

## 내 생각 · 적용점

### 핵심 전이 — "단일 기능 에이전트"에서 "플랫폼"으로 가는 공통 경로

레포에는 이미 AgentCore 기반 한국 기업 도입 사례가 여럿 쌓여 있다 — [[2026-10-17-aws-bedrock-agentcore-sdbiosensor-data-analysis-agent]](SD바이오센서, 대화형 데이터 분석을 프로덕션으로), [[2026-10-06-quail-ai-sql-inference-engine]](Quail, SQL 추론 엔진 자체를 다룬 글). 이 글이 말하는 "Text-to-SQL → 플랫폼화된 에이전트 운영"이라는 경로는, SD바이오센서 사례의 "프로토타입 → 프로덕션"과 같은 종류의 성숙 경로를 "기능 범위" 축에서 반복하는 것으로 보인다 — 한국 기업들의 AgentCore 도입기가 공통적으로 "작게 시작해 플랫폼으로 넓힌다"는 서사를 따르고 있다는 정황이 쌓인다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** CRS에도 "예약·매출·채널 데이터를 자연어로 묻는" Text-to-SQL형 기능 수요가 있고, 그 다음 단계로 "재고·요금 변화를 시뮬레이션하는 디지털 트윈"으로 확장하는 경로는 수요예측·오버부킹 시뮬레이션과 맞아떨어진다. 다만 원문을 확인하지 못해 데이터라이즈가 실제로 어떤 아키텍처로 이 전환을 이뤘는지는 참고하지 못했다 — 전이 가능한 건 "단일 질의응답 도구에서 시작해 플랫폼으로 단계적으로 넓힌다"는 로드맵의 방향성뿐이다.

## 연관 자료

- [[2026-10-17-aws-bedrock-agentcore-sdbiosensor-data-analysis-agent]] — 같은 AgentCore 생태계, "프로토타입 → 프로덕션" 성숙 경로
- [[2026-10-06-quail-ai-sql-inference-engine]] — Text-to-SQL 자체를 다룬 다른 글
- [[2026-12-01-aws-seed-agentcore-devops-iot-verification]] — 같은 날 같은 매체(AWS 한국 기술 블로그)의 다른 AgentCore 고객사례

## 한 달 뒤 회고

2026-12-30 즈음 — `aws.amazon.com` 접근이 가능해지면 "AM Digital Twin"의 구체 아키텍처와 데이터라이즈의 실제 효과 지표를 확인.

---
title: "Amazon Bedrock AgentCore Runtime과 Kiro로 CloudWatch 알람에서 수정 PR까지 자동화하기 (AWS 공식 기술 블로그) — 격리된 조사 환경과 사람 승인 게이트를 양쪽에 두고 가운데만 자동화했다"
source_title: "Amazon Bedrock AgentCore Runtime과 Kiro로 CloudWatch 알람에서 수정 PR 만들기까지 자동화하기"
source_url: "https://aws.amazon.com/ko/blogs/tech/create-incident-fix-pull-requests-with-amazon-bedrock-agentcore-and-kiro/"
source_name: "AWS 공식 기술 블로그"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가 (원문 접근 차단)"
summarized_at: "2026-12-06"
category: "ai"
tags: ["aws", "bedrock-agentcore", "kiro", "incident-response", "devops-agent", "출처한계"]
---
# Amazon Bedrock AgentCore Runtime과 Kiro로 CloudWatch 알람에서 수정 PR까지 자동화하기 (AWS 공식 기술 블로그)
> 출처: [Amazon Bedrock AgentCore Runtime과 Kiro로 CloudWatch 알람에서 수정 PR 만들기까지 자동화하기](https://aws.amazon.com/ko/blogs/tech/create-incident-fix-pull-requests-with-amazon-bedrock-agentcore-and-kiro/) (AWS 공식 기술 블로그) · Slack #개발-뉴스-dev-news 경유 · 정리일 2026-12-06

## 한 줄 요약

**CloudWatch 알람이 뜨면 Amazon Bedrock AgentCore가 조사 세션마다 격리된 환경에서 원인을 분석하고, 분석 결과를 kiro-agent-sdk로 넘겨 Kiro가 수정 PR까지 자동 생성한다 — 운영자가 서버를 직접 관리할 필요 없이 "알람→분석→PR"이 한 파이프라인으로 이어진다.**

## 핵심 포인트

- **AgentCore Runtime = 조사 세션별 격리 환경**: AgentCore Runtime이 조사 세션마다 독립된 격리 환경을 제공해, 운영자가 별도 서버를 관리할 부담을 줄여준다고 소개함
- **kiro-agent-sdk로 Python에서 에이전트 제어**: kiro-agent-sdk를 통해 Python 코드에서 에이전트의 도구 호출과 응답을 직접 제어하며 자동화 워크플로우를 구성함
- **알람 → 분석 → PR의 엔드투엔드 자동화**: Amazon Bedrock AgentCore와 Kiro를 함께 써서 클라우드 장애 발생 시 원인을 분석하고 수정 PR을 자동 생성하는 흐름을 구축함(이 지점에서 발췌가 끊겨, 사람 승인 게이트의 정확한 위치나 배포 트리거 조건은 발췌만으로 확인하지 못함)
- **WebSearch 교차확인**: AWS DevOps & Developer Productivity 블로그의 유사 사례("automated-incident-remediation-with-aws-devops-agent-and-kiro-cli")에서는 "AWS DevOps Agent가 완화 분석을 끝내면 이벤트 기반 파이프라인이 그 결과를 Kiro CLI로 자동 전달하고, Kiro CLI가 코드베이스에 수정을 적용해 PR을 만들고 사람이 승인하면 배포가 트리거된다"는 더 구체적인 흐름이 확인됨 — 저장소 구조와 리메디에이션 규칙을 담은 steering 파일이 수정 방식을 안내한다는 세부도 함께 확인됨. 다만 이 사례는 AgentCore가 아니라 "AWS DevOps Agent"를 쓴다고 명시되어 있어, Slack 발췌의 AgentCore 버전과 정확히 동일한 글인지는 확정하지 못했다(같은 패턴의 자매 사례일 가능성이 더 크다).

## 인상 깊은 문장

> "AgentCore Runtime은 조사 세션마다 격리된 환경을 제공하여 운영자의 별도 서버 관리 부담을 줄여줌" (Slack 발췌 요약)

## 댓글

AWS 공식 블로그라 원문 코멘트 체계가 없다. **출처 한계**: `aws.amazon.com`이 이 세션에서 WebFetch로 ENOTFOUND 차단되어 원문을 직접 확인하지 못했다. WebSearch로 찾은 가장 가까운 자료("automated-incident-remediation-with-aws-devops-agent-and-kiro-cli")는 AgentCore 대신 "AWS DevOps Agent"라는 이름을 쓰고 있어, Slack 발췌의 제목·URL과 완전히 같은 글인지 확정할 근거는 부족하다. 사람 승인 게이트의 존재(WebSearch 자료 기준)는 확인됐지만, 이것이 이 특정 글에도 동일하게 적용되는지는 발췌에 없어 추정이다.

## 내 생각 · 적용점

- **전이 1 — "조사는 읽기 전용 격리 환경, 수정은 사람 승인"이라는 2단 설계가 반복된다**: [[2026-11-23-naver-agent-incident-triage]]가 "온콜 1단계 조사를 에이전트에 넘기고 사람은 능력 판정과 안전망만 설계했다"고 짚은 것과 같은 구조다. AgentCore의 "격리된 조사 세션"과 WebSearch로 확인한 "사람이 승인해야 배포된다"는 두 안전장치가, 네이버 사례의 "에이전트는 조사만, 사람은 승인만"이라는 분업과 정확히 같은 원칙을 공유한다.
- **전이 2 — PR 자동 생성은 [[2026-11-18-bespin-codex-github-actions-pr-review-automation]]의 "자동 승인이 아니라 심각한 이슈만 걸러낸다"는 설계와 짝을 이룬다**: 베스핀 사례가 리뷰 단계에서 피로도를 줄이는 쪽이라면, 이 AWS 사례는 수정안 생성 단계에서 자동화하는 쪽이다. 둘을 합치면 "에이전트가 조사하고 고치고, 또 다른 단계에서 심각도만 걸러 사람에게 보여준다"는 하나의 완결된 파이프라인이 그려진다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). 온다 CRS도 예약·요금 동기화 실패 같은 운영 알람이 발생하면, "CloudWatch 알람 → 격리된 환경에서 원인 분석 → 수정 PR 생성 → 사람 승인 후 배포"라는 흐름 자체는 그대로 참고할 수 있다. 다만 CRS 장애는 코드 버그보다 외부 OTA/PMS 연동 데이터 불일치가 많아, "코드 수정 PR"보다는 "연동 데이터 재동기화 작업"으로 적용 대상을 바꿔야 할 가능성이 크다.

## 연관 자료

- [[2026-11-23-naver-agent-incident-triage]] — "에이전트는 조사, 사람은 승인"이라는 같은 2단 설계의 국내 사례
- [[2026-11-18-bespin-codex-github-actions-pr-review-automation]] — PR 단계에서 자동화 피로도를 줄이는 짝 사례
- [[2026-11-02-aws-bedrock-agentcore-gitops-eks]] — AgentCore를 선언형으로 배포·검증하는 같은 생태계의 운영 글
- [[2026-12-04-aws-inspector-agentcore-cve-impact-assessment]] — AgentCore를 머신 속도 보안 대응에 쓴 또 다른 사례

## 한 달 뒤 회고

2027-01-06 즈음 — 이 글의 정확한 승인 게이트 위치와 "AgentCore 버전"과 "AWS DevOps Agent 버전"이 같은 제품 라인인지 공식 문서로 재확인한다.

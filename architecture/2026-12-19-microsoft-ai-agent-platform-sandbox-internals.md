---
title: "하루 100만 개가 넘는 샌드박스를 실행하는 Microsoft AI 에이전트 플랫폼의 내부 구조 (Microsoft, Agent 365·MXC·HorizonDB 공식 확인, 'Agent Grid'·'하루 100만' 수치 교차확인 실패) — 통제 장치는 항상 에이전트 바깥에"
source_title: "하루 100만 개가 넘는 샌드박스를 실행하는 Microsoft AI 에이전트 플랫폼의 내부 구조"
source_url: "https://news.hada.io/topic?id=39270"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39270"
published_at: "2025-11 (Agent 365 최초 발표), 2026-05 (GA)"
summarized_at: "2026-12-19"
category: "architecture"
tags: ["microsoft", "agent-365", "mxc", "sandbox", "agent-isolation", "출처한계"]
---

# 하루 100만 개가 넘는 샌드박스를 실행하는 Microsoft AI 에이전트 플랫폼의 내부 구조 (Microsoft, 일부 수치 교차확인 실패)

> 출처: [하루 100만 개가 넘는 샌드박스를 실행하는 Microsoft AI 에이전트 플랫폼의 내부 구조](https://news.hada.io/topic?id=39270) (GeekNews 경유) · 정리일 2026-12-19
>
> **출처 한계**: `news.hada.io` WebFetch ENOTFOUND로 원문 미확인. WebSearch로 **Agent 365**(에이전트용 제어 플레인, 2025-11 Ignite 발표·2026-05 GA), **MXC**(Windows 11 샌드박싱 레이어), **HorizonDB**(PostgreSQL 호환 DB, Ignite 2025 발표)는 모두 실재를 확인했다. 다만 "***하루 100만 개 이상의 샌드박스***"라는 구체 수치와 "***Agent Grid***"라는 제품명은 이번 검색에서 전혀 확인하지 못했다 — Slack 발췌에만 있는 내용이다. "에이전트 5,000만 개 이상 관리"는 Microsoft Tech Community 공식 포스트의 "등록 에이전트 5천만 개 이상"과 정확히 일치해 신뢰도가 높다.

## 한 줄 요약

**Microsoft는 에이전트 5,000만 개 이상을 Agent 365로 관리하며(공식 확인), 에이전트가 잘못된 지시를 따르더라도 권한·평가 기준을 스스로 바꿀 수 없도록 통제 장치를 항상 에이전트 바깥에 둔다 — Windows 11의 MXC가 파일·네트워크 접근을 제한하고, Azure의 단기 인증서 기반 레이어가 샌드박스 밖에서 도구 호출을 검사하며, PostgreSQL 기반 HorizonDB가 쓰기 단일화와 로그 복제로 데이터 계층을 지탱한다.**

## 핵심 포인트

- **규모(공식 확인)**: Agent 365는 ***등록 에이전트 5,000만 개 이상***을 제어 플레인 하나로 관리 — Registry, Access Control, Visualization, Interoperability, Security 5대 핵심 기능.
- **"하루 100만 샌드박스"(교차확인 실패)**: Slack 발췌의 이 수치는 1차 소스에서 확인하지 못했다.
- **설계 원칙(발췌)**: 에이전트가 잘못된 지시를 따르더라도 권한이나 평가 기준을 ***스스로 바꿀 수 없도록 통제 장치를 에이전트 밖에*** 둔다는 설계 철학.
- **MXC(공식 확인)**: Windows 11의 Microsoft Execution Containers — 에이전트가 접근 가능한 파일·네트워크 호스트를 개발자가 선언하면 그 밖은 전부 차단, 프로세스 컨테이너부터 실험적 마이크로 VM까지 여러 격리 수준 제공.
- **"Agent Grid"(교차확인 실패)**: Azure에서 단기 인증서로 호출 주체를 확인해 샌드박스 밖에서 도구 호출을 검사한다는 설명은 Slack 발췌에만 있고, 이 정확한 제품명은 검색에서 찾지 못함 — 다만 그런 기능 자체는 Agent 365의 Access Control·Security 기능과 방향이 일치.
- **HorizonDB(공식 확인, 성능 수치는 벤더 주장)**: PostgreSQL 호환 DB로 쓰기를 처리하는 주 서버 하나를 유지하며 로그 복제 — 공개 상태는 프리뷰 단계(퍼블릭/프라이빗 여부는 소스 간 불일치), "최대 3배" 성능 향상은 검증되지 않은 벤더 주장.

## 인상 깊은 문장

> "에이전트가 잘못된 지시를 따르더라도 권한이나 평가 기준을 스스로 바꿀 수 없도록 통제 장치를 에이전트 밖에 둠" (Slack 봇 발췌)

## 댓글

GeekNews 댓글 수는 news.hada.io 차단으로 확인하지 못했다. **출처 한계**: 핵심 제품(Agent 365, MXC, HorizonDB)은 모두 실재가 확인됐지만, "하루 100만 샌드박스"라는 규모 수치와 "Agent Grid"라는 제품명은 1차 소스를 찾지 못해 Slack 발췌 신뢰 수준에 머문다 — 실존 가능성은 있으나 이 세션은 독립 확인에 실패했다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-10-11-microsoft-mxc-sandbox-execution]]과 직접 연결, 같은 설계가 반복 확인됨

이 레포에 이미 [[2026-10-11-microsoft-mxc-sandbox-execution]]로 MXC를 다룬 적이 있는데, 이 글은 그 MXC가 ***Agent 365·HorizonDB와 묶인 전체 플랫폼의 한 조각***이라는 더 큰 그림을 보여준다 — "격리 강도"라는 한 축만 보던 걸 "제어 플레인+격리+데이터"라는 3층 구조로 넓혀서 다시 읽게 한다.

### 핵심 전이 2 — [[2026-10-18-aws-agent-sandbox-eks-isolation-part1]]과 거의 같은 설계 원칙, 다른 벤더

[[2026-10-18-aws-agent-sandbox-eks-isolation-part1]]에서 다룬 AWS의 "SandboxTemplate·WarmPool·Claim·Sandbox 4개 CRD로 수명주기를 쪼갠다"는 설계와, 이 글의 "통제 장치는 항상 에이전트 바깥"이라는 원칙은 ***같은 결론(에이전트 자신을 신뢰하지 않는다)을 AWS와 Microsoft가 각자 다른 구현으로 수렴***한 사례다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음(구체적)**: "에이전트가 잘못된 지시를 따르더라도 스스로 권한·평가 기준을 바꿀 수 없게 한다"는 원칙은, CRS에 자율 실행형 에이전트(예: 자동 요금 조정, 자동 취소 처리)를 도입할 때 ***반드시 지켜야 할 최소 설계 기준***이다 — 에이전트가 자기 권한 범위나 성공 판정 기준 자체를 수정하지 못하게, 권한·평가 로직을 별도 서비스로 분리해야 한다.

## 연관 자료

- [[2026-10-11-microsoft-mxc-sandbox-execution]] — 이 글에서 다룬 MXC의 선행 노트
- [[2026-10-18-aws-agent-sandbox-eks-isolation-part1]] — 같은 "에이전트 바깥에 통제"라는 원칙의 AWS 버전

## 한 달 뒤 회고

*(2027-01-19 즈음 — "하루 100만 샌드박스"·"Agent Grid" 수치·명칭이 추가 확인됐는지, 사내 자율 실행 에이전트 설계에 "권한·평가 분리" 원칙을 실제로 적용했는지 점검.)*

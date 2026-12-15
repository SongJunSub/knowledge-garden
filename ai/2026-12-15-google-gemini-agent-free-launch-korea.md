---
title: "Gemini Agent 출시 - 하나의 대화에서 여러 작업을 처리하는 AI 비서, 한국 포함 4개국 무료 제공 (Google, GeekNews 경유) — 11월 'Tasks' 6개국 무료 발표와 국가 수·명칭이 엇갈린다"
source_title: "제미나이에게 업무를 맡겨보세요 / Use Gemini Agent for multi-step tasks in Gemini Apps"
source_url: "https://blog.google/intl/ko-kr/company-news/technology/tasks-in-gemini-free-new-features-kr/"
source_name: "Google 공식 블로그(한국), Google 고객센터"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가(2026-12 중 추정)"
summarized_at: "2026-12-15"
category: "ai"
tags: ["google", "gemini", "agent", "ai-assistant", "multi-step-tasks", "free-tier"]
---

# Gemini Agent 출시 - 하나의 대화에서 여러 작업을 처리하는 AI 비서

> 출처: [제미나이에게 업무를 맡겨보세요](https://blog.google/intl/ko-kr/company-news/technology/tasks-in-gemini-free-new-features-kr/) (Google 공식 블로그 한국) · Slack `#개발-뉴스-dev-news`(GeekNews, id=38998) 경유 · 정리일 2026-12-15
>
> **출처 한계**: `news.hada.io` 원문은 WebFetch ENOTFOUND로 막혔다. WebSearch로 Google 공식 한국 블로그와 고객센터 문서를 찾아 "하나의 대화에서 여러 작업을 처리하는 Gemini Agent"가 실재 기능임은 교차확인했다. 다만 Slack 발췌는 "한국·미국·캐나다·호주 4개국 무료"라고 전하는 반면, 이 가든의 기존 노트 [[2026-11-19-gemini-tasks-free-rollout]]은 11월 시점 "Tasks" 기능이 "6개국 무료 전환"이라고 기록해 **국가 수와 기능명(Tasks vs Agent vs Spark)이 서로 엇갈린다**. 같은 기능의 명칭 변경/범위 확대인지, 별개 기능인지 이 세션에서는 1차 출처로 확정하지 못했다.

## 한 줄 요약

**Google이 Gmail·Calendar 기반 선제적 브리핑과 여러 앱을 넘나드는 백그라운드 병렬 작업 처리 기능을 "Gemini Agent"라는 이름으로 한국 등 4개국에 무료 제공한다고 밝혔지만, 같은 기능군이 몇 달 사이 Tasks·Spark·Agent로 이름을 바꿔가며 보도된 정황이 있어 "지금 한국 사용자가 실제로 쓸 수 있는 기능의 정확한 이름과 범위"부터 다시 확인해야 한다.**

## 핵심 포인트

- **하나의 대화, 여러 작업** — Gemini Agent는 하나의 연속된 대화에서 여러 작업을 동시에 처리하고, 필요한 정보를 먼저 알려주는 방식으로 동작한다고 설명한다.
- **Gmail·Calendar 기반 선제적 브리핑** — 맞춤형 아침 브리핑, 일정 충돌, 미납 요금, 항공편 지연, 긴급 이메일 등을 선제적으로 알려준다.
- **백그라운드 병렬 작업** — 여러 앱과 웹을 오가며 이메일 답장 작성, 문서·스프레드시트 생성, 상품 가격 비교 등을 백그라운드에서 병렬로 수행한다고 주장한다.
- **명칭·범위 혼선(이 노트에서 발견)** — ***(교차확인)*** Google 고객센터 문서 제목은 "Use Gemini Agent for multi-step tasks"이고, 별도로 "Gemini Spark"(24시간 개인 AI 에이전트)라는 명칭도 존재한다. 이 가든의 11월 노트는 같은 류의 기능을 "Tasks"로, 무료 국가를 6개국으로 기록했다. 세 명칭이 단계적 리브랜딩인지, 기능이 다른 세 가지인지는 확인하지 못했다.

## 인상 깊은 문장

> (Google 공식 발표문 원문 미열람으로 직접 인용 생략. WebSearch로 얻은 2차 요약에 의존했다.)

## 댓글

GeekNews 댓글 수·HN/Lobsters 큐레이션 여부는 확인하지 못했다. 이 노트에서 가장 중요하게 남길 한계는 "4개국"(Slack 발췌) vs "6개국"([[2026-11-19-gemini-tasks-free-rollout]])의 불일치, 그리고 Tasks/Spark/Agent라는 세 명칭이 혼재한다는 점이다. Google 쪽 발표가 지역·기능별로 단계적으로 나뉘어 나왔을 가능성이 높지만, 사용자 입장에서는 "지금 한국에서 쓸 수 있는 게 정확히 뭔지" 헷갈리게 만드는 발표 방식 자체가 지적할 만하다.

## 내 생각 · 적용점

### 핵심 전이 1 — 같은 제품군의 명칭이 몇 달 새 세 번 바뀌었을 가능성

[[2026-11-19-gemini-tasks-free-rollout]]이 "모델명 Hydrogen은 구글 공식 미확인"이라고 정직하게 밝혔던 것과 같은 패턴이 이번에도 반복된다 — Google의 에이전트 기능 발표는 매번 명칭·국가 범위가 조금씩 다르게 보도돼, 가든에 노트가 쌓일수록 "이게 저번 그 기능 맞나?"를 매번 되짚어야 한다. 이 자체가 하나의 관찰 포인트: **빠르게 출시하는 조직일수록 제품명 안정성이 떨어지고, 이는 외부 기록(이 가든 같은)의 추적 비용을 높인다.**

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — "하나의 대화에서 여러 작업을 백그라운드 병렬 처리"하는 패턴은 CRS 콜센터/프런트 데스크 업무에도 참고할 만하다. 예를 들어 "이 예약 변경하고, 결제 재시도하고, 고객에게 확인 메일 보내줘"처럼 복합 요청을 한 번에 처리하는 상담 에이전트 설계에 Gemini Agent의 "먼저 알려주고 병렬로 처리한다"는 UX 패턴을 참고할 수 있다. 다만 이번 노트처럼 명칭·범위가 수시로 바뀌는 제품을 외부 연동 전제로 설계에 넣는 것은 리스크가 크다.

## 연관 자료

- [[2026-11-19-gemini-tasks-free-rollout]] — 같은 기능군의 11월 버전으로 추정, 국가 수(6개국)와 명칭(Tasks)이 이번 발표(4개국, Agent)와 엇갈림

## 한 달 뒤 회고

*(2027-01-15 즈음 — Google이 Tasks/Spark/Agent 명칭을 하나로 정리했는지, 한국 무료 제공 범위가 4개국/6개국 중 무엇이 맞았는지 재확인한다.)*

---
title: "AI로 소프트웨어 개발이 달라져도 변하지 않은 것들 (Will Larson, lethain.com 원문 존재 확인, 전체 본문 미확인)"
source_title: "Everything that hasn't changed (추정 — hada 제목 기준 한국어 의역)"
source_url: "https://www.lethain.com/everything-that-hasnt-changed/"
source_name: "lethain.com (Will Larson), GeekNews 경유"
referrer_url: "https://news.hada.io/topic?id=39388"
published_at: "2026-12-12"
summarized_at: "2026-12-21"
category: "career"
tags: ["will-larson", "staff-engineer", "ai-era", "engineering-fundamentals", "problem-solving", "원문부분미확인"]
---

# AI로 소프트웨어 개발이 달라져도 변하지 않은 것들 (Will Larson)

> 출처: [Everything that hasn't changed](https://www.lethain.com/everything-that-hasnt-changed/) (Will Larson, lethain.com, 2026-12-12 추정) · GeekNews(id=39388) 경유 · 정리일 2026-12-21

## 출처 한계 — 먼저 밝힘

`news.hada.io`와 `lethain.com` 둘 다 이번 세션에서 egress 차단되어 원문을 직접 읽지 못했다. WebSearch로 lethain.com의 RSS 피드에서 2026년 12월 12일자 "Everything that hasn't changed"라는 제목의 글 존재는 확인했고, 목차 일부("I've navigated ambiguity", "I've rebuilt my expertise", "I've had to opt back in")도 간접 확인했다 — hada 제목과 저자·시점·주제가 합리적으로 일치한다. 다만 전체 본문, 특히 Slack이 인용한 "2016년 Uber 퇴사 후 PR 10건 vs 2026년 10월 주당 100건 이상", "Digg 시절 Cassandra 지식" 같은 구체적 일화는 원문에서 직접 재확인하지 못했다. Will Larson은 실존 인물(전 Uber·Stripe 엔지니어링 리더, 현 Imprint CTO, 《Staff Engineer》 저자)이고 이 가든에도 이미 여러 글이 정리되어 있어 신뢰도는 높게 본다.

## 한 줄 요약

**AI가 개발 도구를 바꿔도, 20년간 스타트업에서 체득한 문제 해결 방식(불확실성 속 판단, 전문성 재구축, 현장 복귀) 자체는 여전히 유효하다는 주장. 저자 자신이 리더 역할을 유지하면서도 코드 생산량을 극적으로 늘린 경험이 근거.**

## 핵심 포인트

- 《스태프 엔지니어》 저자이자 전 Uber·Stripe 엔지니어링 리더 Will Larson이, AI로 개발 도구가 바뀐 뒤에도 ***20년간 스타트업에서 익힌 문제 해결 방식***은 여전히 유효하다고 주장.
- 2016년 Uber 퇴사 후 2025년까지 프로덕션 PR은 10건 남짓이었지만, ***2026년 10월에는 리더 역할을 유지하면서도 주당 100건을 넘김*** — AI 에이전트 활용으로 IC 작업량이 리더십과 공존 가능해졌다는 체감 수치(원문 직접 재확인은 못함).
- Uber 시절 "밀린 작업을 직접 처리하며 자동화를 개선하고 다시 현장으로 복귀하던" 패턴을 지금은 AI 에이전트에 그대로 적용.
- Digg에서 익힌 초기 Cassandra 세부 지식 같은 ***구체적 기술 지식은 낡아도, 그 지식을 체득하던 방법론***은 재사용 가능하다는 논지로 추정(Slack 발췌 문장이 끊겨 전체 결론은 미확인).

## 인상 깊은 문장

> (Slack 발췌, 원문 인용 아님) "2016년 Uber를 떠난 뒤 2025년 전까지 프로덕션에 반영한 PR은 10건 남짓이었지만, 2026년 10월에는 리더 역할을 유지하면서도 한 주에 100건을 넘김"

## 댓글

hada 댓글 수 확인 불가(원문 차단). 저자가 Imprint CTO라는 이해관계(자사 AI 활용 경험을 긍정적으로 서사화할 동기)는 감안해서 읽어야 한다. HN 큐레이션 여부 미확인.

## 내 생각 · 적용점

### 핵심 전이 1 — 같은 저자의 "AI가 속도를 높여도 막는 요소는 그대로"의 재확인

이 가든의 [[2026-06-29-revised-rules-engineering-leadership]](같은 저자, 2026-06)는 "조직 미정렬·불명확성·기술 부채가 여전한 병목"이라고 했다. 이번 글은 그 주장을 개인 차원(문제 해결 방법론)으로 좁혀 재확인한다 — **저자가 반년 넘게 일관되게 밀고 있는 테제**: AI는 속도를 높이지만, 속도를 높인 뒤에도 유효한 것(조직 정렬·방법론)과 그렇지 않은 것(세부 기술 지식)을 구분해야 한다는 것.

### 핵심 전이 2 — 보안 전략 글과의 연결(동일 저자 추정)

[[2026-12-16-ai-era-security-strategy-eliminate-vulnerability-classes]]도 "Will Larson/Imprint 추정" 원문 미확인 글이었다. 두 글 모두 "AI 시대에 개인·조직의 오래된 역량이 무력화되지 않고 형태를 바꿔 재사용된다"는 같은 메시지를 다른 영역(문제해결 방법론 vs 보안 전략)에 적용한다.

### 핵심 전이 3 — "코딩 에이전트에 뭘 맡길 수 있는가" 논의와의 교차

같은 배치에서 정리한 코딩 에이전트의 신뢰 경계 글([[2026-12-21-coding-agent-trust-boundary-tests]])과 묶어 보면, Larson의 "주당 100건 PR"은 바로 그 신뢰 경계를 실제로 밀어붙인 결과다 — **검증 가능한 작업 단위를 잘게 쪼개는 능력이 뒷받침되지 않으면 이 정도 처리량은 불가능**하다는 점에서 두 글이 같은 현상의 양면을 보여준다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음. "AI로 속도가 오르는 것과, 조직 정렬·문제해결 방법론이 바뀌는 것은 별개"라는 원칙은 CRS 운영 조직의 AI 도입 논의에 그대로 옮겨진다 — 예약 자동화 도구를 도입해도 **요금 정책 불일치·팀 간 책임 경계 같은 기존 병목은 저절로 해소되지 않는다**는 경계로 삼을 만하다.

## 연관 자료

- [[2026-06-29-revised-rules-engineering-leadership]] — 같은 저자의 전작, "AI가 속도를 높여도 막는 요소는 그대로"라는 테제의 원형
- [[2026-12-16-ai-era-security-strategy-eliminate-vulnerability-classes]] — 같은 저자 추정, AI 시대 역량 재사용이라는 같은 메시지의 보안 버전
- [[2026-09-30-staff-engineer-guide-to-inventing-work]] — 스태프 엔지니어의 문제 발굴 방법론, "체득한 방법론의 재사용 가능성" 계열
- [[2026-12-21-coding-agent-trust-boundary-tests]] — 검증 가능성이 위임 범위를 결정한다는 같은 배치의 글, "주당 100건 PR"의 메커니즘

## 한 달 뒤 회고

*(2026-01-21 즈음 — lethain.com 원문 전체를 직접 확인해 이 노트의 "미확인" 표기를 해소했는지, 저자의 "주당 100건 PR" 같은 수치를 우리 조직의 AI 도입 생산성 측정에 참고할 지표로 썼는지 기록.)*

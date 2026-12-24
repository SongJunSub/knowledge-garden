---
title: "[당근마켓] 하루 160억 건의 이벤트를 필요한 팀에 실시간으로: Event Bus (medium.com, 원문 접속 차단·봇이 스스로 '제목 기반 추정'이라 밝힌 발췌, 한/영 미러 중복 병합)"
source_title: "16 billion events a day, delivered in real time to the teams that need them: Event Bus"
source_url: "https://medium.com/daangn/16-billion-events-a-day-delivered-in-real-time-to-the-teams-that-need-them-event-bus-e83cc2f9a32e"
source_name: "당근마켓 기술 블로그 (Medium)"
referrer_url: "https://medium.com/daangn/%ED%95%98%EB%A3%A8-160%EC%96%B5-%EA%B1%B4%EC%9D%98-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EB%A5%BC-%ED%95%84%EC%9A%94%ED%95%9C-%ED%8C%80%EC%97%90-%EC%8B%A4%EC%8B%9C%EA%B0%84%EC%9C%BC%EB%A1%9C-event-bus-56851bab985a"
published_at: ""
summarized_at: "2026-12-24"
category: "architecture"
tags: ["당근마켓", "EventBus", "이벤트스트리밍", "pub-sub", "data-infra"]
---

# [당근마켓] 하루 160억 건의 이벤트를 필요한 팀에 실시간으로: Event Bus

> 출처: [16 billion events a day, delivered in real time to the teams that need them: Event Bus](https://medium.com/daangn/16-billion-events-a-day-delivered-in-real-time-to-the-teams-that-need-them-event-bus-e83cc2f9a32e) (당근마켓 기술 블로그 · Slack TechArticles 봇 경유) · 정리일 2026-12-24

## 한 줄 요약
**하루 160억 건에 달하는 이벤트를 생산자와 소비자를 분리해 필요한 팀만 선택적으로 구독하게 만든 당근마켓의 Event Bus 아키텍처(제목 기반 추정 요약).**

## 핵심 포인트
- 당근마켓은 하루 **약 160억 건**의 데이터를 각 서비스 팀이 실시간으로 활용할 수 있어야 하는 규모에 도달했다고 전제한다(봇 발췌).
- 기존 방식으로는 처리 지연·시스템 부하 문제를 해결하기 어려워 ***Event Bus*** 아키텍처를 도입했다고 서술한다(봇 발췌).
- 데이터 생산자와 소비자를 분리해 ***결합도를 낮추고***, 팀이 원하는 데이터만 선택적으로 구독하게 설계했다(봇 발췌).
- 처리 효율 극대화, 실시간성 확보, 서비스 확장성 확보를 기대 효과로 제시한다(봇 발췌).

## 인상 깊은 문장
> "데이터 생산자와 소비자를 분리하여 결합도를 낮추고, 필요한 팀이 원하는 데이터만 선택적으로 구독할 수 있게 설계되었습니다." — Slack TechArticles 봇 재구성

## 댓글
- hada 댓글: 해당 없음(GeekNews 경유 아님).
- HN/Lobsters 큐레이션 확인 불가.
- **출처 한계(중요)**: 원문 URL(medium.com)이 세션 네트워크 정책 밖이라 직접 접속이 거듭 실패했다(`getaddrinfo ENOTFOUND medium.com`). Slack 봇도 1차 메시지에서 "보안 검증 페이지로 연결되어 본문을 확인할 수 없다"고 명시했고, 스레드 답글에서 "제목인 '...Event Bus'를 바탕으로... 요약해 드립니다"라며 **원문을 읽지 않고 제목만으로 구조를 추정 생성**했음을 스스로 인정했다. "하루 160억 건"이라는 숫자는 제목에 있던 그대로이고, "생산자/소비자 분리", "선택적 구독" 같은 설명은 전형적인 pub/sub 아키텍처 교과서 서술을 봇이 재구성한 것일 가능성이 높다 — 당근마켓 고유의 구현 디테일(어떤 메시징 시스템을 썼는지, 스키마 레지스트리는 어떻게 관리하는지 등)은 전혀 확인되지 않았다.
- 같은 날 올라온 한국어판·영어판 메시지를 동일 글의 언어 미러로 판단해 이 노트 1개로 병합했다.

## 내 생각 · 적용점
- "생산자/소비자 분리 + 선택적 구독"이라는 설명은 Kafka류 pub/sub의 전형적 장점이라, 당근마켓이 실제로 무엇을 썼는지(자체 개발 Event Bus인지, Kafka/Kinesis 기반 래퍼인지)를 원문 없이는 판단할 수 없다는 점이 가장 큰 한계다. [[2026-10-02-cloudflare-k2-serverless-event-streams]](Cloudflare K2: 브로커를 지우고 R2 위에 로그를 쌓는 방식)와 비교하면, 벤더마다 "이벤트 스트리밍"을 구현하는 방식이 크게 갈리는데 이 노트는 그 구분을 할 재료가 없다.
- 핵심 전이: 규모가 커질수록 "모두가 모든 이벤트를 받는" 구조에서 "필요한 팀만 구독"하는 구조로 전환하는 패턴은, 이벤트 양이 많아질 때 공통적으로 나타나는 설계 진화 단계다.
- 당근마켓 Medium 블로그가 이 세션에서 반복적으로 Cloudflare에 차단되는 건, 당근마켓이 보안을 위해 봇 트래픽을 적극적으로 걸러내고 있다는 방증이기도 하다(역설적으로 "운영 성숙도"를 보여주는 신호).

## 호스피탈리티 / CRS 적용 포인트
- 적용 가능성 있음(제한적). 예약/재고/요금 변경 이벤트가 여러 팀(채널 동기화, 정산, 알림)에 동시에 필요한 CRS 환경에서, "모든 소비자가 모든 이벤트를 다 받게" 하는 대신 "필요한 이벤트만 선택 구독"하게 하는 설계 방향성은 참고할 만하다. 다만 이 노트의 구체적 구현 방식은 검증되지 않았으므로, 설계 시 당근마켓 사례보다는 표준 pub/sub 패턴(Kafka 토픽 분리, 스키마 레지스트리) 문서를 1차로 참고해야 한다.

## 연관 자료
- [[2026-10-02-cloudflare-k2-serverless-event-streams]] — 다른 벤더의 이벤트 스트리밍 아키텍처(대조).
- [[2026-12-21-daangn-data-monitoring-system]] — 같은 회사, 데이터 모니터링 계열.
- [[2026-12-23-daangn-dns-rdap-domain-monitoring]] — 같은 회사, 같은 Cloudflare 차단 패턴 반복.
- [[2026-12-24-daangn-spark-50k-apps-observability]] — 같은 날 올라온 같은 회사 다른 글, 같은 "봇 추정" 신뢰도 한계.

## 한 달 뒤 회고 (2027-01-24)
- 당근마켓 기술 블로그 접속이 가능해지면 원문을 직접 확인해, Event Bus의 실제 구현 기술 스택을 정정할 것.

---
title: "낮에는 늘리고 밤에는 줄이는 Aurora: 인스턴스 그룹 오토스케일과 이벤트 시간 커넥션 풀(요기요 기술 블로그) — 트래픽 곡선을 미리 알면 오토스케일은 반응이 아니라 예약이 된다"
source_title: "낮에는 늘리고 밤에는 줄이는 Aurora: 인스턴스 그룹 오토스케일과 이벤트 시간 커넥션 풀(RDS Proxy)"
source_url: "https://techblog.yogiyo.co.kr/%EB%82%AE%EC%97%90%EB%8A%94-%EB%8A%98%EB%A6%AC%EA%B3%A0-%EB%B0%A4%EC%97%90%EB%8A%94-%EC%A4%84%EC%9D%B4%EB%8A%94-aurora-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B7%B8%EB%A3%B9-%EC%98%A4%ED%86%A0%EC%8A%A4%EC%BC%80%EC%9D%BC%EA%B3%BC-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%8B%9C%EA%B0%84-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-rds-proxy-535fbe6e5a8c
source_name: "요기요 기술 블로그"
referrer_url: "https://techblog.yogiyo.co.kr/%EB%82%AE%EC%97%90%EB%8A%94-%EB%8A%98%EB%A6%AC%EA%B3%A0-%EB%B0%A4%EC%97%90%EB%8A%94-%EC%A4%84%EC%9D%B4%EB%8A%94-aurora-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B7%B8%EB%A3%B9-%EC%98%A4%ED%86%A0%EC%8A%A4%EC%BC%80%EC%9D%BC%EA%B3%BC-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%8B%9C%EA%B0%84-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-rds-proxy-535fbe6e5a8c"
published_at: "2026-12-10"
summarized_at: "2026-12-10"
category: "backend"
tags: ["aurora", "rds-proxy", "autoscaling", "connection-pooling", "yogiyo"]
---
# 낮에는 늘리고 밤에는 줄이는 Aurora: 인스턴스 그룹 오토스케일과 이벤트 시간 커넥션 풀(요기요 기술 블로그) — 트래픽 곡선을 미리 알면 오토스케일은 반응이 아니라 예약이 된다

> 출처: [낮에는 늘리고 밤에는 줄이는 Aurora: 인스턴스 그룹 오토스케일과 이벤트 시간 커넥션 풀(RDS Proxy)](https://techblog.yogiyo.co.kr/) (요기요 기술 블로그, Slack TechArticles 경유) · 정리일 2026-12-10

## 한 줄 요약

**요기요는 Aurora 읽기 인스턴스 그룹을 낮(주문 피크)에는 늘리고 밤(한산한 시간)에는 줄이는 오토스케일 정책과, 트래픽이 몰리는 이벤트 시간대에 커넥션을 미리 확보해두는 RDS Proxy 풀 전략을 결합해 DB 레이어의 비용과 안정성을 동시에 관리한다.**

## 핵심 포인트

- **일 단위 주기성에 맞춘 인스턴스 그룹 오토스케일** — 배달 주문은 낮~저녁에 몰리고 새벽에는 거의 없는 뚜렷한 일 주기를 보인다. 요기요는 이 패턴을 전제로 Aurora 읽기 인스턴스 그룹의 수를 시간대별로 늘리고 줄여, 피크 시간의 처리량과 비요금 시간의 비용 절감을 동시에 노린다.
- **RDS Proxy로 "이벤트 시간" 커넥션을 미리 풀링** — 할인 이벤트·프로모션처럼 예측 가능한 스파이크 구간에서는 커넥션을 그때그때 새로 맺는 대신 RDS Proxy가 미리 유지해둔 풀에서 꺼내 쓰도록 해, 커넥션 생성 비용과 DB 커넥션 수 폭증을 동시에 줄인다.
- **오토스케일과 커넥션 풀은 같은 문제의 다른 레이어** — 인스턴스 수를 늘려도 각 애플리케이션 인스턴스가 직접 DB에 커넥션을 맺으면 커넥션 수가 인스턴스 수에 비례해 폭증한다. RDS Proxy가 그 사이에서 커넥션을 묶어주지 않으면 오토스케일의 효과가 커넥션 과다로 상쇄된다는 것이 이 글의 핵심 전제로 보인다.
- **공식 Aurora 모범 사례와 같은 방향** — AWS 공식 문서도 RDS Proxy가 Aurora Multi-AZ 장애 조치 시간을 DNS 캐시 우회로 최대 66%까지 줄여준다고 설명한다. 요기요의 "이벤트 시간 커넥션 풀" 전략은 이 장점을 평시 트래픽 관리로 확장한 것에 가깝다.

## 인상 깊은 문장

> "트래픽 변동에 맞춰 인스턴스 수를 조절하고 커넥션 풀을 최적화하여 서비스 안정성을 확보한다." — Slack 발췌(요기요 기술 블로그 요약)

## 댓글

**원문 직접 접속 실패.** techblog.yogiyo.co.kr은 이 세션의 네트워크 허용 목록 밖이라 WebFetch가 ENOTFOUND로 막혔다. WebSearch로 Aurora 오토스케일·RDS Proxy 관련 AWS 공식 문서와 유사 사례(Ktown4u의 CloudWatch 고해상도 메트릭 활용, 롯데이커머스의 커넥션 불균형 해소 사례)를 교차확인했지만, 요기요 블로그 본문 자체(구체적인 인스턴스 수, 스케일링 임계값, 비용 절감 수치)는 확인하지 못했다. 이 노트는 Slack TechArticles 봇의 2줄 발췌를 주된 근거로 작성했다. 하다(GeekNews) 경유가 아니라 TechArticles가 직접 링크한 1차 출처라는 점에서 referrer_url과 source_url이 같다. 하다 댓글란·HN/Lobsters 큐레이션 유무는 확인 대상이 아니다(GeekNews 미경유).

## 내 생각 · 적용점

### 핵심 전이 1 — "커넥션 풀은 오토스케일의 전제조건"이라는 원칙이 [[2026-12-08-pg-proxy-datadog-connection-pooler]]와 정확히 겹친다

이 가든에 이미 있는 [[2026-12-08-pg-proxy-datadog-connection-pooler]]는 PgBouncer의 단일 스레드 한계를 멀티코어로 넘긴 pg-proxy를 다룬다. 두 글을 겹쳐보면 패턴이 보인다 — **DB 인스턴스를 늘리는 것과 그 인스턴스로 가는 커넥션을 효율적으로 묶는 것은 별개의 과제**다. 인스턴스만 늘리고 커넥션 풀링을 하지 않으면 애플리케이션 서버 수 × 커넥션 수만큼 DB 커넥션이 선형으로 늘어나 오히려 병목이 옮겨갈 뿐이다.

### 핵심 전이 2 — [[2026-10-06-daangn-aurora-mysql-ddl-reader-buffer-pool]]과 함께 보면 "Aurora Reader의 숨은 비용"이 이중으로 쌓인다

당근마켓 사례([[2026-10-06-daangn-aurora-mysql-ddl-reader-buffer-pool]])는 Writer의 인덱스 DDL이 Reader의 버퍼풀을 비우는 함정을 다뤘다. 요기요처럼 Reader 인스턴스 그룹을 동적으로 늘리고 줄이는 운영에서는 이 함정이 더 민감해진다 — 스케일 아웃으로 새로 붙는 Reader 인스턴스는 버퍼풀이 비어있는 상태로 시작하므로, 피크 시간에 맞춰 급하게 늘린 인스턴스가 캐시 워밍 전까지 오히려 느릴 수 있다는 점을 요기요 사례에 적용해볼 만하다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음.** 호텔/숙박 예약 트래픽도 요기요의 주문 트래픽과 거의 같은 일 주기를 가진다 — 낮~저녁에 예약 조회·결제가 몰리고 새벽에는 한산하다. CRS/PMS의 예약 DB를 Aurora 기반으로 운영한다면, (1) Reader 인스턴스 그룹을 시간대별 오토스케일로 비용을 줄이고, (2) 특가 오픈·프로모션 같은 "이벤트 시간"에는 RDS Proxy로 커넥션을 미리 풀링해 스파이크 시 커넥션 생성 지연을 없애는 전략을 그대로 가져올 수 있다. 다만 스케일 아웃된 Reader의 버퍼풀 워밍 문제(핵심 전이 2)는 별도로 점검해야 한다.

## 연관 자료

- [[2026-12-08-pg-proxy-datadog-connection-pooler]] — 커넥션 풀링이라는 같은 축, PostgreSQL 쪽 사례
- [[2026-10-06-daangn-aurora-mysql-ddl-reader-buffer-pool]] — Aurora Reader 운영의 숨은 함정, 오토스케일과 겹치면 더 민감
- [[2026-09-10-aurora-postgresql-pgvector-production]] — Aurora 프로덕션 확장 전략의 또 다른 사례(벡터 인덱스 축)

## 한 달 뒤 회고

*(2027-01-10 즈음 — techblog.yogiyo.co.kr 접속이 가능해지면 실제 스케일링 임계값·인스턴스 수·비용 절감 수치를 재확인하고, CRS 예약 DB에 같은 오토스케일+RDS Proxy 조합을 검토할 가치가 있는지 판단.)*

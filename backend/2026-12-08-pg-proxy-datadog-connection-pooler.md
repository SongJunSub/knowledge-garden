---
title: "pg-proxy, Datadog의 오픈소스 PostgreSQL 커넥션 풀러(GeekNews, Datadog 블로그 교차확인) — PgBouncer의 단일 스레드 한계를 멀티코어로 넘고, 인증·관측은 확장점으로 열어뒀다"
source_title: "pg-proxy - Datadog의 오픈소스 PostgreSQL 커넥션 풀러"
source_url: "https://news.hada.io/topic?id=38570"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38570&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "확인 불가"
summarized_at: "2026-12-08"
category: "backend"
tags: ["postgresql", "connection-pooling", "datadog", "open-source", "pgbouncer", "go", "proxy"]
---

# pg-proxy, Datadog의 오픈소스 PostgreSQL 커넥션 풀러(GeekNews)

> 출처: [pg-proxy - Datadog의 오픈소스 PostgreSQL 커넥션 풀러](https://news.hada.io/topic?id=38570) (GeekNews) · 정리일 2026-12-08

> **출처 한계**: `news.hada.io`는 이번에도 WebFetch ENOTFOUND로 차단됐다. 다만 WebSearch로 원 발표를 교차확인했다 — Datadog이 2026년 12월 초 자체 블로그에서 "PG Proxy"라는 이름으로 Go 기반 PostgreSQL 프록시·커넥션 풀러를 오픈소스로 공개했다는 내용이 InfoQ 등에서도 독립 보도됐다. Slack 발췌의 세부 기능 설명(트랜잭션 반환, named prepared statement 유지, 읽기 복제본 분산)은 1차 블로그 원문을 직접 열지 못해 교차검증하지 못한 채 Slack 발췌 그대로 인용한다.

## 한 줄 요약

**Datadog이 내부적으로 수천 대의 PostgreSQL 호스트 앞에서 운영해온 Go 기반 프록시·커넥션 풀러 "PG Proxy"를 오픈소스로 공개했다 — PgBouncer가 풀지 못한 단일 스레드 한계를 멀티코어로 넘고, 인증·관측은 확장점으로 설계했지만 Datadog 내부 전용 기능(부하 제한, DBM 훅, JWT 인증)은 공개판에서 빠졌다.**

## 핵심 포인트

- **PgBouncer의 구조적 한계를 정면으로 겨눈 설계** — PgBouncer는 단일 스레드라 코어 하나만 쓰는데, PG Proxy는 ***인스턴스 하나가 여러 CPU 코어를 쓸 수 있다*** (WebSearch 교차확인).
- **프록시이자 풀러** — 단순 커넥션 풀링을 넘어 트래픽 관리까지 겸하며, 인증·설정·텔레메트리를 ***확장점(extension point)***으로 열어 Datadog 자신도 그 위에 내부 기능을 얹어 썼다는 구조.
- **읽기/쓰기 분리 라우팅** — 동적 라우팅을 켜면 읽기 전용 트랜잭션은 복제본으로, 쓰기 트랜잭션은 주 서버로 보낼 수 있다.
- **공개판에서 빠진 것** — Datadog의 내부 부하 제한(load-shedding), Database Monitoring 훅, JWT 인증은 오픈소스 빌드에 포함되지 않았다. libpq 17의 ALPN 기반 Direct TLS도 아직 미지원.
- **이미 프로덕션 검증된 규모** — Datadog은 이 프록시를 ***수천 대의 PostgreSQL 호스트, 수백 개 논리 클러스터*** 앞에서 이미 운영 중이라고 밝혔다.
- **Slack 발췌 추가 디테일(1차 확인 못함)** — 트랜잭션 종료 시 커넥션을 풀로 반환해 다른 세션이 재사용, 트랜잭션마다 다른 커넥션을 써도 드라이버의 named prepared statement가 유지됨, 복제 지연으로 "방금 쓴 데이터"가 안 보일 수 있다는 caveat에서 발췌가 끊김.

## 인상 깊은 문장

> (원문 미열람. WebSearch 요약 기준: "Unlike PgBouncer, which is single-threaded, each PG Proxy instance can use multiple CPU cores." / "PG Proxy operates in front of thousands of PostgreSQL hosts and hundreds of logical clusters.")

## 댓글

GeekNews 댓글 수·반응 확인 불가(`news.hada.io` 차단). HN/Lobsters 등 외부 큐레이션 존재 여부도 미확인. 다만 InfoQ가 별도 기사로 다뤘다는 점에서 기술 커뮤니티의 관심도는 낮지 않아 보인다.

## 내 생각 · 적용점

### 핵심 전이 1 — 가든에 이미 쌓인 "Postgres 생태계 재편" 흐름의 또 다른 조각

[[2026-11-23-agentic-era-postgres-databases]]가 다룬 "에이전트가 DB를 대량 생성·폐기"하는 흐름과 [[2026-11-27-minipg-postgresql-single-executable]]의 "SQLite처럼 쓰는 Postgres" 흐름은 둘 다 **Postgres 운영 모델이 가벼워지는 쪽**으로 가는데, 이 글은 반대쪽 끝 — **대규모 멀티테넌트 운영에서 커넥션 관리 자체를 벤더가 재작성**하는 사례다. 가벼운 쪽(에이전트용 1회성 DB)과 무거운 쪽(수천 호스트 앞 프록시) 양 극단이 같은 시기에 오픈소스로 공개되는 건, Postgres가 "단일 운영 모델"로 수렴하지 않고 **용도별로 완전히 다른 레이어가 각자 성숙**하고 있다는 신호로 읽힌다.

### 핵심 전이 2 — "내부 전용 기능은 뺀다"는 오픈소스화 패턴

부하 제한·DBM 훅·JWT 인증을 공개판에서 빼는 선택은, 벤더가 오픈소스를 낼 때 **핵심 메커니즘은 공개하고 자사 운영 노하우(언제·어떻게 제한할지의 정책)는 비공개로 남기는** 흔한 패턴이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** CRS가 여러 호텔사·여러 테넌트의 PostgreSQL 연결을 다루는 규모가 되면 PgBouncer 단일 스레드 한계에 부딕힐 수 있다. 다만 온다 규모에서 당장 이 수준의 멀티코어 프록시가 필요한지는 별개 문제 — **읽기/쓰기 분리 라우팅**(예약 조회는 읽기 복제본, 예약 생성/결제는 주 서버) 아이디어만 먼저 참고할 만하다.

## 연관 자료

- [[2026-11-23-agentic-era-postgres-databases]] — 같은 Postgres 생태계, "가벼운 쪽"(에이전트가 DB를 대량 생성)의 대조점
- [[2026-11-27-minipg-postgresql-single-executable]] — 같은 Postgres 생태계, "단일 실행파일로 가볍게"라는 또 다른 극단

## 한 달 뒤 회고

2027-01-08 즈음 — PG Proxy의 GitHub 스타·실제 채택 사례가 늘었는지, Datadog이 빠뜨린 기능(JWT 인증 등)을 커뮤니티가 포크해 채웠는지, 온다 CRS의 DB 연결 수가 PgBouncer 한계에 가까워졌는지 점검한다.

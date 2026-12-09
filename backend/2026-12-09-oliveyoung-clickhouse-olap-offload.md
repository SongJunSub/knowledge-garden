---
title: "운영 DB와 OLAP을 분리하다, 올리브영의 ClickHouse 오프로드(올리브영 기술블로그) — Aurora는 트랜잭션에, ***집계는 ClickHouse***에 맡겨 운영 DB의 CPU를 지켰다"
source_title: "운영 DB야, 인사해. 오늘부터 같이 일할 ClickHouse야."
source_url: "https://oliveyoung.tech/2026-12-09/clickhouse-olap-offload/"
source_name: "올리브영 기술 블로그 (oliveyoung.tech)"
referrer_url: "https://oliveyoung.tech/2026-12-09/clickhouse-olap-offload/"
published_at: "2026-12-09"
summarized_at: "2026-12-09"
category: "backend"
tags: ["clickhouse", "oltp-olap-separation", "amazon-aurora", "data-pipeline", "oliveyoung"]
---
# 운영 DB와 OLAP을 분리하다, 올리브영의 ClickHouse 오프로드(올리브영 기술블로그) — Aurora는 트랜잭션에, ***집계는 ClickHouse***에 맡겨 운영 DB의 CPU를 지켰다

> 출처: [운영 DB야, 인사해. 오늘부터 같이 일할 ClickHouse야.](https://oliveyoung.tech/2026-12-09/clickhouse-olap-offload/) (올리브영 기술 블로그) · 정리일 2026-12-09

## 한 줄 요약

**올리브영은 운영 Amazon Aurora에 걸리던 집계·분석 부하를 ClickHouse로 오프로드해, OLTP(트랜잭션)와 OLAP(분석)을 분리하는 아키텍처로 전환했다. 핵심은 "같은 DB에 성격이 다른 쿼리를 함께 태우지 않는다"는 원칙이다.**

## 핵심 포인트

- **OLTP/OLAP 혼재가 병목의 근원** — 운영 DB(Aurora) 하나에 트랜잭션 처리와 무거운 집계 쿼리가 같이 몰리면 ***CPU 사용률***이 튀고 응답 속도가 떨어진다. 둘을 구조적으로 분리하는 게 해법이다.
- **Aurora + ClickHouse 역할 분담** — Aurora는 트랜잭션 처리를 전담하고, ClickHouse는 고속 집계·분석 쿼리를 전담한다. 쓰기와 읽기-집계를 완전히 다른 엔진에 맡기는 구조다.
- **데이터 파이프라인으로 연결** — Aurora의 데이터를 ClickHouse로 실어 나르는 파이프라인을 구축해, 운영 DB의 CPU 사용률을 안정적으로 유지하고 응답 속도를 개선했다.

## 인상 깊은 문장

> "운영 DB야, 인사해. 오늘부터 같이 일할 ClickHouse야." — 올리브영 기술 블로그 제목

## 댓글

**원문 접속 실패.** oliveyoung.tech는 WebFetch로 ENOTFOUND(이 세션의 네트워크 허용 목록 밖)였고, WebSearch로도 이 글 원문을 찾지 못했다(검색 결과는 Channel.io·Tinybird 등 타사의 ClickHouse/Aurora 비교 글뿐이었다). 이 노트는 Slack TechArticles 봇 발췌 3줄(마지막 줄 "…"으로 잘림)에 전적으로 근거하며, 파이프라인 구현 방식(CDC인지 배치인지), 구체적 성능 개선 수치, 전환 전후 비교 데이터는 전부 미확인이다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든에 이미 쌓인 "ClickHouse를 운영 DB 옆에 둔다"는 패턴의 반복

[[2026-07-03-clickhouse-winning-observability-wars]], [[2026-09-03-clickhouse-miracle-database-technology]]에서 이미 "ClickHouse는 OLTP를 대체하는 게 아니라 분석 레이어로 옆에 둔다"는 원칙을 반복해서 봤다. 올리브영 사례는 이 패턴이 이제 **커머스 운영계까지 내려왔다는 실제 증거**다.

### 핵심 전이 2 — pg-proxy와 같은 "운영 DB 보호" 축, 다른 접근

어제 정리한 [[2026-12-08-pg-proxy-datadog-connection-pooler]]가 "커넥션 풀로 운영 DB를 보호"한다면, 이 사례는 "쿼리 성격으로 분리해 운영 DB를 보호"한다 — 같은 목표(운영 DB의 안정성)를 서로 다른 레이어에서 달성하는 두 접근이다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적) — CRS의 예약·재고 운영 DB도 "실시간 예약 처리"와 "매출/점유율 집계 리포트"가 같은 DB에 몰리면 성수기에 똑같은 문제가 난다. 집계·리포팅 쿼리를 분석 전용 저장소로 분리하는 원칙은 직접 참고할 만하다.

## 연관 자료

- [[2026-07-03-clickhouse-winning-observability-wars]] — ClickHouse를 분석 레이어로 옆에 두는 같은 패턴
- [[2026-09-03-clickhouse-miracle-database-technology]] — ClickHouse 자체 기술 개요
- [[2026-12-08-pg-proxy-datadog-connection-pooler]] — 운영 DB 보호라는 같은 목표, 다른 접근(커넥션 풀 vs 쿼리 분리)

## 한 달 뒤 회고

*(2027-01-09 즈음 — oliveyoung.tech 접속이 가능해지면 CDC 방식과 실제 성능 수치를 재확인하고, CRS 예약 DB에서 집계 쿼리를 분리하는 아이디어가 실제로 검토됐는지 기록.)*

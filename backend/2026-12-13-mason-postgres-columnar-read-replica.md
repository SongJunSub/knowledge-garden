---
title: "Mason, Postgres 집계 쿼리를 DuckDB 컬럼형 엔진으로 가속하는 읽기 복제본(embeddable-hq, GitHub 원문 확인) — 분석 쿼리는 최대 572배 빠르지만 단건 조회는 Postgres가 더 빠르다"
source_title: "Mason - Drop-in Postgres read replica for fast analytics"
source_url: "https://github.com/embeddable-hq/mason-data"
source_name: "GitHub (embeddable-hq/mason-data README, WebFetch 원문 확인)"
referrer_url: "https://news.hada.io/topic?id=38881"
published_at: "2026-12 (추정, GitHub에 정확한 발표일 명시 없음)"
summarized_at: "2026-12-13"
category: "backend"
tags: ["postgresql", "duckdb", "columnar", "read-replica", "olap", "analytics"]
---
# Mason, Postgres 집계 쿼리를 DuckDB 컬럼형 엔진으로 가속하는 읽기 복제본(embeddable-hq, GitHub 원문 확인)

> 출처: [Mason - Drop-in Postgres read replica for fast analytics](https://github.com/embeddable-hq/mason-data) (GitHub, WebFetch 원문 확인) · [GeekNews](https://news.hada.io/topic?id=38881) 경유 · 정리일 2026-12-13

## 한 줄 요약

**Mason은 Postgres의 테이블·컬럼을 선택적으로 동기화해 DuckDB 컬럼형 엔진에 복제하고, 기존 Postgres SQL을 그대로 재작성해 실행하는 오픈소스(Apache-2.0) 읽기 복제본이다 — 벤더 자체 벤치마크 기준 상태별 COUNT 집계는 최대 572배, 조인이 섞인 월별 매출 집계는 최대 60배 빨라지지만, 기본 키 단건 조회는 오히려 2.8배 느려진다.**

## 핵심 포인트

- **"같은 SQL, 같은 답, 분이 아니라 초"** — 애플리케이션 코드를 바꾸지 않고 Postgres 쿼리를 그대로 보내면 Mason이 DuckDB가 실행할 수 있는 형태로 재작성한다. 동기화 방식은 수동(`off`)·주기적 폴링(`poll`)·논리 복제(`replication`) 중 선택할 수 있고, 논리 복제를 쓰려면 Postgres 16+과 퍼블리케이션이 필요하다.
- **스캔·집계 전용, 단건 조회는 열외** — 4 vCPU/8GiB 컨테이너·콜드 캐시·100M행 기준, 상태별 COUNT는 1클라이언트 467배, 10클라이언트 572배 빠르다. 반면 기본 키 단건 조회는 Postgres가 ***2.8배 더 빠르다*** — README 스스로 "Mason은 스캔과 집계용이며, 인덱스를 통한 단건 조회는 Postgres가 더 빠르다"고 명시한다.
- **정확성 검증 수치를 숨기지 않는다** — 타입·함수·연산자·윈도우 함수 등 1,154개 호환성 항목을 검증했고, 8,352개 쿼리로 Postgres와 직접 비교한 결과 94%는 정확히 일치, 1%는 의도적으로 다르게 응답, 6%는 "대체 쿼리를 안내하는 오류로 거부"했다. 잘못된 값을 반환한 사례는 없다고 주장한다 — 침묵하는 오답보다 명시적 거부를 설계 원칙으로 삼은 것.
- **원본 DB는 읽기만 한다** — Mason은 쓰기·스키마 변경을 하지 않으며, 역할 기반 접근 제어(테이블·컬럼·행 단위)와 쿼리 로그, AI 에이전트용 안전한 데이터 접근(MCP 지원)까지 포함한다. Node.js 단일 프로세스로 구성되고 관리형 Mason Cloud도 제공한다.

## 인상 깊은 문장

> "Same SQL. Same answers. Seconds, not minutes." — Mason GitHub README (WebFetch 원문 확인, 영문 그대로 인용)

## 댓글

**GeekNews 원문(news.hada.io)은 이 세션에서 WebFetch ENOTFOUND로 열람 불가**해 Slack 발췌로 토픽을 확인했다. 대신 **GitHub 저장소 README(raw.githubusercontent.com)는 WebFetch로 직접 열람해 성능 수치·호환성 테스트 결과·설치 방법을 원문에서 그대로 확인**했다 — 이번 배치에서는 드물게 원문 직접 확인이 성립한 사례다. 다만 성능 수치(467배~572배)는 Mason 자신이 측정한 벤치마크이며, README도 "실제 환경에서는 직접 측정해 보라"고 권한다. hada 댓글 수·HN/Lobsters 큐레이션 여부는 이 세션에서 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 — "Postgres 본체에 분석 엔진을 얹을 것인가, 떼어낼 것인가"의 세 번째 선택지

[[2026-09-15-pg-chdb-postgres-clickhouse-extension]]은 chDB를 helper 프로세스로 격리해 Postgres 백엔드 프로세스 자체를 지키는 선택이었고, [[2026-12-09-oliveyoung-clickhouse-olap-offload]]는 아예 운영 DB 밖으로 집계를 떼어내 별도 ClickHouse로 보내는 선택이었다. Mason은 그 중간이다 — Postgres SQL 표면은 그대로 두고 **저장 엔진만** DuckDB 컬럼형으로 바꿔치기한다. 세 접근 모두 "같은 질문(OLTP·OLAP을 한 DB에 태우지 않는다)에 대한 다른 답"이라는 점에서, 이 가든이 이미 쌓아온 OLTP/OLAP 분리 축에 세 번째 지점을 추가한다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS/PMS의 예약·매출 집계 리포트(월별 매출, 채널별 점유율 등)가 운영 Postgres에서 직접 무거운 GROUP BY를 돌리고 있다면, Mason류의 "애플리케이션 코드 변경 없이 분석 쿼리만 컬럼형으로 우회"하는 패턴은 올리브영 ClickHouse 오프로드보다 훨씬 가벼운 도입 비용으로 같은 효과를 시험해볼 수 있는 선택지다. 다만 94% 호환·6% 거부라는 수치는 Postgres 고유 함수·확장을 많이 쓰는 CRS 쿼리에서는 달라질 수 있어, 핵심 리포트부터 파일럿으로 검증해야 한다.

## 연관 자료

- [[2026-09-15-pg-chdb-postgres-clickhouse-extension]] — 계열, Postgres 본체 안에 분석 엔진을 얹을지/격리할지의 같은 축, Mason은 "바꿔치기" 쪽 세 번째 선택지
- [[2026-12-09-oliveyoung-clickhouse-olap-offload]] — 계열, OLTP/OLAP 분리라는 같은 목표를 더 무거운 아키텍처(별도 ClickHouse 클러스터)로 푼 대조 사례
- [[2026-08-27-aws-acquires-ducklabs-duckdb]] — 연관, Mason이 의존하는 DuckDB 자체의 거버넌스·생태계 배경

## 한 달 뒤 회고

*(2027-01-13 즈음 — Mason Cloud 관리형 서비스의 가격 정책이 공개됐는지, 그리고 8,352개 쿼리 호환성 테스트의 6% 거부 사례 구체 목록이 공개 문서로 나왔는지 확인.)*

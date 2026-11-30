---
title: "GeekCast, 실시간 데이터 처리와 분석: Kafka·Flink·ClickHouse의 역할(최신 데이터 인프라 이해하기 시즌2 EP06, 오디오 미청취) — 시즌1의 저장-계산 분리 틀을 실시간 분석 흐름으로 확장"
source_title: "실시간 데이터 처리와 분석: Kafka, Flink, ClickHouse의 역할 | 최신 데이터 인프라 이해하기 시즌2 EP06"
source_url: "https://news.hada.io/geekcast/data-infra-s2-ep06"
source_name: "GeekNews GeekCast"
referrer_url: "https://news.hada.io/geekcast/data-infra-s2-ep06"
published_at: "2026-11-30"
summarized_at: "2026-11-30"
category: "backend"
tags: ["kafka", "flink", "clickhouse", "실시간분석", "geekcast", "출처한계"]
---

# GeekCast, 실시간 데이터 처리와 분석: Kafka·Flink·ClickHouse의 역할

> 출처: [최신 데이터 인프라 이해하기 시즌2 EP06](https://news.hada.io/geekcast/data-infra-s2-ep06) (GeekNews GeekCast, 팟캐스트 쇼노트) · 정리일 2026-11-30

## 한 줄 요약

**외부 키워드 광고 캠페인으로 유입된 고객의 방문·클릭·주문 이벤트를 예로, Kafka로 기록을 전달하고 Flink로 상태를 유지하며 계산한 뒤 ClickHouse·Druid에서 빠르게 조회하는 실시간 분석 흐름을 다룬다. 시즌1 이후의 변화(Kafka KRaft, Kinesis 비교, 체크포인트·정확히 한 번 처리, Confluent Tableflow 등)를 이어서 연결한다.**

## 출처 한계 — 먼저 밝힘

이 글은 팟캐스트(오디오) 에피소드라 원문 텍스트 자체가 없다. `news.hada.io` egress 차단으로 GeekCast 페이지와 쇼노트 전체도 확인하지 못했으며, Slack이 전달한 소개 문단만 확보했다. 오디오 내용을 직접 청취하지 못했으므로, 에피소드 안에서 실제로 어떤 결론에 도달했는지는 전혀 확인하지 못한 "소개 문단 수준의 정리"로 다룬다.

## 핵심 포인트 (Slack 소개 문단 기준)

- 계속 들어오는 방문·클릭·주문을 ***실시간 분석 결과***로 만드는 방법을 다룬다.
- 외부 키워드 광고 캠페인으로 유입된 고객의 이벤트를 예로, ***Kafka로 기록을 전달 → Flink로 상태를 유지하며 계산 → ClickHouse·Druid에서 빠르게 조회***하는 흐름을 살펴본다.
- 시즌1 이후의 변화로 ***Kafka의 KRaft 전환, Kinesis와의 운영·비용 차이, Kafka Streams와 Spark 스트리밍, 이벤트 시간과 늦게 도착한 기록, 체크포인트와 정확히 한 번 처리***를 연결한다.
- ***Confluent의 SQL 처리·Tableflow, 실시간 분석 영역의 Imply·Altinity·Rockset 변화***까지 다루는 것으로 보이나, Slack 발췌가 그 지점에서 끊겨 구체적 내용은 확인하지 못했다.

## 댓글

`news.hada.io` egress 차단으로 hada 댓글·조회수를 확인하지 못했고, 팟캐스트이므로 오디오 본편도 직접 청취하지 못했다. Slack 쇼노트 요약 수준의 정리라는 한계를 분명히 밝힌다.

## 내 생각 · 적용점

### 핵심 전이 — 같은 GeekCast 시리즈의 시즌2 EP01과 직접 이어진다

이 EP06은 [[2026-10-15-geeknews-data-infra-map-s2ep01]](5년 만에 다시 보는 데이터 인프라 지도, 시즌2 EP01)과 같은 "최신 데이터 인프라 이해하기" 시리즈의 후속 회차다. EP01이 "저장-계산 분리"라는 큰 틀과 "AI가 연결되면 무엇이 더 필요한가"라는 신규 챕터를 다뤘다면, 이 EP06은 그 틀 안에서 Kafka·Flink·ClickHouse라는 구체적인 실시간 분석 스택 하나를 깊게 파고드는 것으로 보인다. 시리즈 전체를 하나의 지도로 이어서 추적할 가치가 있다.

### 적용점

"방문-클릭-주문"이라는 퍼널 이벤트를 Kafka→Flink→ClickHouse로 흘리는 구조는, 실시간 분석이 필요한 거의 모든 B2C/B2B 서비스에 공통적으로 적용되는 레퍼런스 아키텍처다. 체크포인트·정확히 한 번 처리 같은 디테일은 실시간 집계의 정확성을 보장하는 핵심 메커니즘이다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음. 예약 유입 채널(OTA 광고·메타서치)별 전환을 실시간으로 추적하려면 이 흐름(Kafka로 이벤트 수집 → Flink로 세션/퍼널 상태 유지 → ClickHouse로 대시보드 조회)이 그대로 참고가 된다. 특히 "이벤트 시간과 늦게 도착한 기록" 처리는 여러 채널에서 비동기로 들어오는 예약 확정 이벤트를 다루는 CRS 분석 파이프라인에도 직접 관련된 문제다.

## 연관 자료

- [[2026-10-15-geeknews-data-infra-map-s2ep01]] — 같은 GeekCast 시리즈의 시즌2 EP01, 저장-계산 분리라는 상위 틀

## 한 달 뒤 회고

2026-12-30 즈음 — hada 접근이 풀렸다면 에피소드 오디오나 쇼노트 전체를 확인해 Confluent Tableflow·Imply·Altinity·Rockset 부분의 구체 내용을 보강하고, CRS 실시간 전환 추적 파이프라인 설계에 참고했는지 점검.

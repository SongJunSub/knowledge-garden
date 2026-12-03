---
title: "데이터 품질과 거버넌스: DataHub, Great Expectations, Immuta (GeekCast 데이터 인프라 시즌2 EP08) — 지도의 맨 아래층, 믿고 쓸 수 있는 데이터를 만드는 네 영역"
source_title: "데이터 품질과 거버넌스: DataHub, Great Expectations, Immuta | 최신 데이터 인프라 이해하기 시즌2 EP08"
source_url: "https://news.hada.io/geekcast/data-infra-s2-ep08"
source_name: "GeekNews GeekCast"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-03"
category: "architecture"
tags: ["data-governance", "data-quality", "datahub", "great-expectations", "dbt", "immuta", "data-observability", "geekcast"]
---

# 데이터 품질과 거버넌스: DataHub, Great Expectations, Immuta (GeekCast 데이터 인프라 시즌2 EP08)

> 출처: [데이터 품질과 거버넌스 | 최신 데이터 인프라 이해하기 시즌2 EP08](https://news.hada.io/geekcast/data-infra-s2-ep08) (GeekNews GeekCast, 팟캐스트) · Slack `#개발-뉴스-dev-news` 경유 · 정리일 2026-12-03

## 한 줄 요약

**데이터 인프라 지도의 맨 아래에는 수집부터 분석까지를 가로로 지탱하는 네 영역 — 메타데이터 관리, 품질과 테스트, 권한과 보안, 관측 — 이 있고, 각 영역에는 DataHub(계보 추적), Great Expectations·dbt(규칙 검증), Acceldata·Unravel(지연·장애 탐지), Immuta(행·열 단위 접근 제어)라는 전용 도구가 자리잡고 있다.**

## 핵심 포인트

- 데이터 인프라 지도의 맨 아래층에는 데이터를 ***수집하는 곳부터 분석 결과를 쓰는 곳까지 가로로 이어지는 네 개의 영역***이 있다: 메타데이터 관리, 품질과 테스트, 권한과 보안, 관측.
- ***DataHub***에서는 필요한 테이블을 찾고, 그 데이터가 어디서 왔고 어떤 보고서에 쓰이는지(계보·용도) 확인할 수 있다.
- ***Great Expectations와 dbt***는 데이터가 정해 둔 규칙을 지키는지 검사하고, ***Acceldata와 Unravel***은 데이터 도착이 늦어지거나 가공 작업이 느려지는 문제를 찾는 데 쓰인다.
- ***Immuta***를 통해 같은 테이블에서도 사용자에 따라 보여줄 행과 가릴 값을 어떻게 정하는지(행·열 수준 접근 제어) 다룬다.

## 인상 깊은 문장

> "데이터 인프라 지도의 맨 아래에는 데이터를 수집하는 곳부터 분석 결과를 쓰는 곳까지 가로로 이어지는 네 개의 영역이 있습니다. 메타데이터 관리, 품질과 테스트, 권한과 보안, 그리고 관측인데요." (Slack 발췌 중)

## 댓글

이 노트는 팟캐스트/오디오 콘텐츠이고, 이 세션에서는 음성을 청취할 수 없어 Slack 발췌 텍스트만으로 작성했다 — 레포의 이전 GeekCast 노트들([[2026-12-01-geeknews-geekcast-bi-metrics-definition]] 등)과 같은 "오디오 미청취" 한계를 그대로 안고 있다. hada 자체 댓글 수, HN/Lobsters 큐레이션 여부도 확인하지 못했다. **출처 한계**: 에피소드가 다룬 각 도구(DataHub, Great Expectations, Acceldata, Unravel, Immuta)의 구체적 사례나 발화자의 추가 논평은 Slack 발췌에 담긴 범위 밖이라 다루지 못했다.

## 내 생각 · 적용점

- **이 레포가 이미 쫓아온 "데이터 인프라 지도" 시리즈의 8번째 조각이다.** EP01(지도 전체)부터 EP04(쿼리 엔진), 그리고 라벨이 명시되지 않은 CDC/dbt/Spark, Kafka/Flink/ClickHouse, BI 지표 정의 편까지 — 이 시리즈는 "수집 → 저장 → 처리 → 소비"라는 세로축을 따라 내려오다가, 이번 EP08에서 그 세로축 전체를 가로로 지탱하는 "품질·거버넌스" 계층으로 시선을 옮긴다.
- **"믿고 쓸 수 있는 데이터"는 파이프라인이 끝난 뒤 검수하는 게 아니라 네 가지 역할로 나뉜 전용 도구가 상시 떠받치는 것**이라는 점이 핵심이다. 메타데이터(무엇인지), 품질(맞는지), 권한(누가 볼 수 있는지), 관측(제때 왔는지) — 네 질문이 분리되어 있다는 게 중요하다. 한 도구로 이 네 가지를 다 하려 들면 결국 어느 하나도 제대로 못 한다.
- **[[2026-07-14-on-data-quality-basics]]에서 다룬 "품질은 내재 속성이 아니라 사용 사례에 조건화된 창발 현상"이라는 관점과 정확히 맞물린다.** DataHub가 "어디서 왔고 어떤 보고서에 쓰이는지"를 추적하는 것 자체가, 품질을 "목적 적합성" 레벨에서 판단하기 위한 전제 조건이다.

## 호스피탈리티 / CRS 적용 포인트

CRS·PMS처럼 예약·재고·요금 데이터가 여러 채널(OTA, 직판, 내부 운영)을 거쳐 쌓이는 시스템에서는 "이 숫자가 어디서 왔고 무엇에 쓰이는지"를 추적하는 계보 관리와, "채널별로 같은 테이블이라도 보여줄 범위가 다른" 행·열 수준 접근 제어(Immuta가 하는 일)가 실제로 적용 가능성이 있다. 예: 파트너 호텔에는 자사 재고만, 내부 분석팀에는 전체 재고를 보여주는 구조. 다만 DataHub·Great Expectations 같은 특정 벤더 도구 자체를 도입하자는 이야기는 아니고, "메타데이터·품질·권한·관측을 분리된 역할로 설계한다"는 원칙 수준의 전이다.

## 연관 자료

- [[2026-10-15-geeknews-data-infra-map-s2ep01]] — 같은 시즌2 시리즈의 첫 에피소드(데이터 인프라 지도 전체).
- [[2026-10-22-geeknews-data-infra-warehouse-lake-s2ep02]], [[2026-10-29-geeknews-data-infra-lakehouse-s2ep03]], [[2026-11-05-geeknews-data-infra-query-engines-s2ep04]] — 같은 시리즈의 앞선 에피소드들(저장·처리 계층).
- [[2026-11-30-geeknews-geekcast-kafka-flink-clickhouse]], [[2026-12-01-geeknews-geekcast-bi-metrics-definition]] — 같은 시리즈의 최근 에피소드(스트리밍·BI 소비 계층)로, 이번 EP08은 이 모든 계층을 가로로 지탱하는 품질·거버넌스 층을 다룬다.
- [[2026-07-14-on-data-quality-basics]] — 데이터 품질을 "창발 현상"으로 보는 이론적 틀과 바로 연결.

## 한 달 뒤 회고 (2027-01-03)

- 시즌2 시리즈가 EP09 이후로 이어지는지, 품질·거버넌스 다음에 어떤 계층(예: ML 피처 스토어, 셀프서브 분석)을 다루는지 확인한다.
- DataHub/Immuta류 도구의 "계보+접근제어" 조합을 실제 사내 데이터 플랫폼 논의에서 참고할 기회가 있었는지 점검한다.

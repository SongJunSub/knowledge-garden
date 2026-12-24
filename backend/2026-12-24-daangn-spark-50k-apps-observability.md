---
title: "[당근마켓] 하루 5만 개의 Spark 애플리케이션을 관측하고 최적화하기 (medium.com, 원문 접속 차단·봇이 스스로 '제목 기반 추정'이라 밝힌 발췌, 한/영 미러 중복 병합)"
source_title: "How We Monitor and Optimize 50,000 Spark Applications a Day"
source_url: "https://medium.com/daangn/how-we-monitor-and-optimize-50-000-spark-applications-a-day-8d8cce79f2e7"
source_name: "당근마켓 기술 블로그 (Medium)"
referrer_url: "https://medium.com/daangn/%ED%95%98%EB%A3%A8-5%EB%A7%8C-%EA%B0%9C%EC%9D%98-spark-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98%EC%9D%84-%EA%B4%80%EC%B8%A1%ED%95%98%EA%B3%A0-%EC%B5%9C%EC%A0%81%ED%99%94%ED%95%98%EA%B8%B0-16ecf72037a4"
published_at: ""
summarized_at: "2026-12-24"
category: "backend"
tags: ["당근마켓", "Spark", "observability", "비용최적화", "data-infra"]
---

# [당근마켓] 하루 5만 개의 Spark 애플리케이션을 관측하고 최적화하기

> 출처: [How We Monitor and Optimize 50,000 Spark Applications a Day](https://medium.com/daangn/how-we-monitor-and-optimize-50-000-spark-applications-a-day-8d8cce79f2e7) (당근마켓 기술 블로그 · Slack TechArticles 봇 경유) · 정리일 2026-12-24

## 한 줄 요약
**하루 5만 개 규모로 불어난 Spark 작업을 사람이 하나씩 들여다볼 수 없게 되자, 당근마켓은 리소스 사용 패턴을 자동으로 관측하고 비효율 설정을 찾아 고치는 체계를 만들었다.**

## 핵심 포인트
- 당근마켓은 하루 **약 5만 개**의 Spark 애플리케이션이 돌아가는 규모에서, 개별 작업의 리소스 설정을 수작업으로 튜닝하는 방식이 더 이상 통하지 않는다고 진단했다(봇 발췌).
- 실행 상태를 정밀하게 들여다보는 ***관측(Observability) 체계***를 구축해, 리소스 사용 패턴을 분석하고 과다/과소 할당된 설정을 자동으로 찾아낸다(봇 발췌).
- 찾아낸 비효율을 자동화된 방식으로 개선해 **비용 절감과 시스템 안정성을 동시에** 확보했다고 주장한다(봇 발췌).
- 데이터 처리 규모가 커질수록 발생하는 복잡한 운영 문제를, 사람이 직접 보는 대신 측정 체계로 대체한 사례라는 점이 핵심이다.

## 인상 깊은 문장
> "애플리케이션의 실행 상태를 정밀하게 관측(Observability)하는 체계를 구축했습니다." — Slack TechArticles 봇 발췌 재구성

## 댓글
- hada 댓글: 해당 없음(GeekNews 경유 글이 아니라 Slack TechArticles 봇이 당근마켓 Medium 피드를 자동 수집한 글).
- HN/Lobsters 등 커뮤니티 큐레이션 확인 불가.
- **출처 한계(중요)**: 원문 URL(medium.com)이 이 세션의 네트워크 정책 밖이라 직접 접속이 거듭 실패했다(`getaddrinfo ENOTFOUND medium.com`). Slack 봇 자신도 "클라우드플레어에 의해 차단되어 내용을 확인할 수 없다"고 1차 메시지에 명시했고, 이어진 스레드 답글에서 "제목과 맥락을 바탕으로... 요약해 드립니다"라며 **원문을 읽지 않고 제목만으로 추정 생성한 요약**임을 스스로 인정했다. 위 핵심 포인트·수치는 전부 이 추정 발췌에서 가져온 것이며, 당근마켓이 실제로 이렇게 서술했는지는 확인되지 않았다. "하루 5만 개"라는 숫자도 제목에 있던 수치를 봇이 그대로 반복한 것일 뿐, 본문 교차확인이 아니다.
- 같은 날 올라온 한국어판·영어판 Slack 메시지는 동일 글의 언어 미러로 판단해 이 노트 1개로 병합했다(당근마켓 Medium은 보통 한/영 버전을 함께 발행).

## 내 생각 · 적용점
- 이 글 자체의 신뢰도는 낮지만(봇의 제목 기반 추정), "작업 수가 임계치를 넘으면 수동 튜닝이 관측·자동화로 전환된다"는 패턴은 [[2026-10-17-salesforce-data360-spark-resource-waste]](Salesforce Data 360의 "작업 성공 ≠ 적정 자원 사용" 진단)와 정확히 같은 결의 문제의식이다. 다만 Salesforce 글은 원문이 직접 확인된 반면 이 글은 그렇지 못하다는 신뢰도 차이가 있다.
- [[2026-11-23-naver-spark-distributed-tracing]](네이버의 Spark 배치 파이프라인 트레이싱 도입)과 비교하면, 네이버는 "흐름 추적"에, 이 글(추정상)은 "리소스 사용량 분석"에 방점이 있어 Spark 운영 고도화의 다른 축을 보여준다.
- 핵심 전이: **"작업 개수가 수천 개를 넘는 순간부터는 개별 튜닝이 아니라 플랫폼 레벨의 자동 진단이 필요하다"**는 원칙은 봇 추정이어도 업계 통념과 부합해, 비판적으로 수용할 가치는 있다.

## 호스피탈리티 / CRS 적용 포인트
- 적용 가능성 있음(제한적). 온다 CRS/배치 처리량이 당근마켓의 5만 개 규모에는 한참 못 미치지만, "배치/작업이 많아지면 개별 설정보다 자동 리소스 진단 레이어를 먼저 둬야 한다"는 원칙 자체는 예약 동기화·요금 계산 배치가 늘어날 때 미리 설계에 반영할 만하다. 다만 이 글의 구체 수치·기법은 교차확인되지 않았으므로 설계 디테일을 그대로 베끼지는 않는다.

## 연관 자료
- [[2026-10-17-salesforce-data360-spark-resource-waste]] — 같은 "Spark 리소스 낭비" 문제의식, 이쪽은 원문 직접 확인됨(대조).
- [[2026-11-23-naver-spark-distributed-tracing]] — 같은 Spark 운영 고도화, 추적 쪽에 초점.
- [[2026-12-21-daangn-data-monitoring-system]] — 같은 회사, "모니터링 시스템" 계열의 앞선 노트.
- [[2026-12-23-daangn-dns-rdap-domain-monitoring]] — 같은 회사, 같은 Cloudflare 차단 패턴이 반복되는 계열.

## 한 달 뒤 회고 (2027-01-24)
- 당근마켓 기술 블로그 접속이 가능해지면(또는 다른 경로로) 원문을 직접 확인해 이 노트의 "봇 추정" 신뢰도 등급을 올리거나 내용을 정정할 것.

---
title: "트랜잭션 없는 OpenSearch, 동시 갱신을 어떻게 막을까 - 올리브영의 Kafka 파티션 키 전략 (원문 접속 차단·봇 요약 의존)"
source_title: "트랜잭션 없는 OpenSearch, 동시 갱신을 어떻게 막을까"
source_url: "https://oliveyoung.tech/2026-12-31/opensearch-concurrent-update-kafka-key/"
source_name: "올리브영 기술 블로그"
referrer_url: "Slack #개발-뉴스-dev-news (TechArticles 봇)"
published_at: "2026-12-31"
summarized_at: "2026-12-31"
category: "backend"
tags: ["opensearch", "lost-update", "kafka-partition-key", "concurrency", "oliveyoung", "원문접속차단"]
---

# 트랜잭션 없는 OpenSearch, 동시 갱신을 어떻게 막을까

> 출처: [트랜잭션 없는 OpenSearch, 동시 갱신을 어떻게 막을까](https://oliveyoung.tech/2026-12-31/opensearch-concurrent-update-kafka-key/) (올리브영 기술 블로그) · 정리일 2026-12-31
>
> **출처 한계**: `oliveyoung.tech`가 이 세션 egress 정책상 ENOTFOUND로 직접 접속 불가. Slack TechArticles 봇의 스레드 답글(원문 요약)에 의존했다.

## 한 줄 요약

**상품·쿠폰·프로모션을 조합해 OpenSearch에 저장하는 올리브영의 가격 서빙 시스템이, 트랜잭션·락이 없는 OpenSearch의 Read-Modify-Write 패턴에서 발생하는 갱신 유실(Lost Update)을 낙관적 락이나 배치 처리 대신 Kafka 파티션 키 전략으로 해결했다.**

## 핵심 포인트

- 상품별로 문서를 ***읽고 계산 후 다시 저장***하는 Read-Modify-Write 과정에서, 동시 변경 이벤트가 발생하면 나중에 저장된 데이터가 이전 변경을 덮어쓰는 ***갱신 유실(Lost Update)*** 문제가 발생(Slack 봇 재요약).
- OpenSearch는 ***트랜잭션·락 기능을 지원하지 않아*** 이런 동시성 제어에 구조적으로 취약하다는 전제.
- ***낙관적 락, 배치 처리*** 등 여러 방안을 검토했으나, 시스템 복잡도와 성능을 고려해 최종적으로 ***Kafka 파티션 키 전략***을 선택.
- 동일 상품번호를 ***Kafka 파티션 키로 통일***해, 특정 상품의 모든 변경 이벤트가 반드시 같은 컨슈머 인스턴스에서 순차 처리되도록 강제 — 별도의 락 없이도 데이터 정합성을 보장.

## 인상 깊은 문장

> "동일한 상품번호를 Kafka 파티션 키로 설정하여, 특정 상품에 대한 모든 변경 이벤트가 반드시 동일한 컨슈머 인스턴스에서 순차적으로 처리되도록 강제한 것입니다." (Slack TechArticles 봇 재요약)

## 댓글

원문 비접속으로 댓글 확인 불가. 이 패턴(파티션 키로 순서를 강제해 락을 대체)은 Kafka 기반 동시성 제어의 교과서적 해법이라 기술적으로 새롭지는 않지만, "왜 낙관적 락이나 배치 대신 이걸 골랐는가"에 대한 복잡도/성능 트레이드오프 비교 수치는 봇 요약에 나타나지 않는다.

## 내 생각 · 적용점

이 가든에 쌓인 올리브영 backend 계열 글들과 직접 연결된다 — [[2026-12-30-oliveyoung-us-store-settlement-system]](데이터 생성 방식별로 저장소를 다르게 조합), [[2026-12-29-oliveyoung-global-coupon-load-test]](Redis 동기·DB 비동기 구조의 정합성 문제)와 같은 "동시성·정합성" 계열이다. 특히 [[2026-12-29-oliveyoung-global-coupon-load-test]]가 "여러 컴포넌트 간 동기/비동기 혼합"에서 발생한 정합성 문제였다면, 이 글은 "단일 저장소(OpenSearch) 내부의 Read-Modify-Write" 문제라는 점에서 같은 회사가 동시성 문제를 여러 층위에서 반복적으로 맞닥뜨리고 있음을 보여준다. 락을 "추가"하는 대신 ***파티션 키로 처리 순서 자체를 강제***해 락을 "회피"한다는 설계는, 분산 시스템에서 "동시성 제어는 잠그는 것보다 순서를 고정하는 쪽이 더 단순할 수 있다"는 일반 원칙을 보여주는 사례다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음.** 객실 재고·요금 변경 이벤트도 같은 구조적 위험(여러 채널에서 동시에 같은 객실 상태를 Read-Modify-Write)을 가진다. OpenSearch/Elasticsearch 기반 검색 인덱스에 요금·재고를 함께 색인한다면, "객실번호(또는 재고 단위)를 Kafka 파티션 키로 통일"하는 패턴을 그대로 가져와 락 없이 순서를 보장하는 설계에 직접 참고할 수 있다.

## 연관 자료

- [[2026-12-30-oliveyoung-us-store-settlement-system]] — 같은 회사, 데이터 저장소를 발생 패턴별로 다르게 조합한 설계.
- [[2026-12-29-oliveyoung-global-coupon-load-test]] — 같은 회사, 다른 층위(동기/비동기 혼합)의 정합성 문제.
- [[2026-12-31-cj-oliveyoung-ai-content-review-aidlc]] — 같은 날 정리한 올리브영의 다른 AWS 기반 개선 사례.

## 한 달 뒤 회고

2027-01-31 즈음: 원문 접속이 가능해지면 낙관적 락·배치 처리 대안과의 구체적 성능 비교 수치를 확인해 보강.

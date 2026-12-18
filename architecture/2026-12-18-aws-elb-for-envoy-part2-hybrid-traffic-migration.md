---
title: "ELB for Envoy로 온프레미스-클라우드 트래픽 이전하기, 2부 (AWS 기술블로그) — Ready Pod 수 비례 분배와 Blue/Green이 '전부 아니면 전무' 전환을 막는다"
source_title: "ELB for Envoy 활용하기 [2부: 하이브리드 환경의 트래픽 분배와 이전]"
source_url: "https://aws.amazon.com/ko/blogs/tech/elb-for-envoy-2/"
source_name: "AWS 기술블로그 (Slack #개발-뉴스-dev-news, TechArticles 봇)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "2026-11 (ELB for Envoy GA 발표 시점 추정)"
summarized_at: "2026-12-18"
category: "architecture"
tags: ["envoy", "aws", "elb-for-envoy", "hybrid-cloud", "blue-green-deployment", "traffic-shifting", "dns"]
---

# ELB for Envoy로 온프레미스-클라우드 트래픽 이전하기, 2부 (AWS 기술블로그)

> 출처: [ELB for Envoy 활용하기 [2부: 하이브리드 환경의 트래픽 분배와 이전]](https://aws.amazon.com/ko/blogs/tech/elb-for-envoy-2/) (AWS 기술블로그) · Slack `#개발-뉴스-dev-news`(TechArticles 봇) 경유 · 정리일 2026-12-18
>
> **출처 한계**: `aws.amazon.com` WebFetch가 이 세션에서 ENOTFOUND로 차단돼 원문을 직접 읽지 못했다. 1부와 마찬가지로 TechArticles 봇의 4줄 bullet에 의존했고, "Ready Pod 수 비례 분배"·"사이트별 가중치 고정" 같은 구체 용어는 AWS 공식 기능명과 정확히 일치하는지 추가 교차확인하지 못했다.

## 한 줄 요약

**클라우드로 완전히 이전하기 전, 온프레미스와 AWS 양쪽에 같은 서비스를 띄워두고 트래픽을 점진적으로 옮기는 전략이다. 클러스터별 Ready Pod 수에 비례해 자동으로 분배하거나 사이트별 가중치를 고정해 수동 제어하는 두 방식을 지원하고, Blue/Green 배포로 전환 중 롤백 여지를 남긴다.**

## 핵심 포인트

- **목적**: 온프레미스와 AWS 환경 간 트래픽을 ***분배하고 이전***하는 하이브리드 마이그레이션 전략.
- **분배 방식 1**: ***Ready Pod 수에 비례한 분배*** — 클러스터별로 실제로 트래픽을 받을 준비가 된 파드 수에 따라 자동으로 비중을 조절.
- **분배 방식 2**: ***사이트별 가중치 고정*** — 자동 비례 대신 운영자가 직접 비율을 못 박아 더 보수적으로 제어.
- **전환 기법**: ***Blue/Green 배포***로 두 클러스터(신/구, 또는 온프레미스/클라우드) 간 전환을 단계적으로 수행.
- **서비스 검색**: ***DNS 기반 서비스 검색과 가중치 설정***을 조합해 하이브리드 환경의 트래픽을 지속적으로 관리.

## 인상 깊은 문장

> "Ready Pod 수에 비례한 분배와 사이트별 가중치 고정 방식을 통해 유연한 트래픽 제어가 가능함." (TechArticles 봇 bullet 발췌)

## 댓글

기업 기술블로그 글이라 공개 댓글·HN 큐레이션은 없다. 원문 미확인 상태로 봇 요약만 근거로 삼은 한계를 다시 밝힌다.

## 내 생각 · 적용점

### 핵심 전이 1 — "전부 아니면 전무"가 아니라 "비율을 조절할 수 있는 손잡이"를 만드는 것 자체가 마이그레이션 설계의 핵심

Ready Pod 수 비례든 고정 가중치든, 요점은 **마이그레이션 중간 상태를 수치로 통제 가능하게 만드는 것**이다. 이는 [[2026-10-30-cj-logistics-aws-migration-part2-cutover]](CJ대한통운 AWS 이전 컷오버)에서 다뤘던 "전환 시점을 되돌릴 수 있는 폭으로 설계하라"는 원리와 같은 계열이다 — 마이그레이션 실패의 상당수는 기술이 아니라 **"전부 전환"과 "전부 롤백"만 있고 그 사이가 없는 설계**에서 온다.

### 핵심 전이 2 — DNS 기반 서비스 검색은 1부의 "관리형 위임" 전략과 묶여야 완성된다

1부([[2026-12-18-aws-elb-for-envoy-part1-istio-ingress-replacement]])가 "Envoy 운영을 AWS에 맡기자"는 정적 구조 제안이었다면, 이 글은 **그 구조로 옮겨가는 동적 과정**을 다룬다. 두 글은 사실상 하나의 마이그레이션 플레이북(목표 구조 + 전환 절차)으로 봐야 한다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**: 온프레미스 PMS/CRS에서 클라우드 기반 아키텍처로 이전하는 시나리오라면, "트래픽 비율을 숫자로 조절할 수 있는 단계적 전환"은 예약 시스템처럼 다운타임이 치명적인 서비스에 그대로 쓸모 있는 원칙이다. 다만 이 글 자체는 Envoy/Kubernetes 특화 기술이라 CRS 레거시가 그 생태계 밖에 있다면 직접 적용은 더 멀어진다.

## 연관 자료
- [[2026-12-18-aws-elb-for-envoy-part1-istio-ingress-replacement]] — *같은 시리즈 1부, 목표 구조(관리형 Envoy)*
- [[2026-12-18-aws-elb-for-envoy-part3-mtls-ratelimit-xds-security]] — *같은 시리즈 3부, 보안 설정*
- [[2026-10-30-cj-logistics-aws-migration-part2-cutover]] — *"되돌릴 수 있는 폭으로 전환을 설계하라"는 같은 원리의 다른 사례*

## 한 달 뒤 회고
*(2027-01-18 즈음 — 이 가든에서 다룬 다른 하이브리드/마이그레이션 사례와 비교해 "비율 조절 손잡이"가 실제로 어떤 지표로 구현되는지 더 구체적인 사례를 찾았는지 확인.)*

---
title: "직방의 Amazon VPC Lattice 기반 IP 중복 VPC 간 DB 연결 구축 사례 (AWS 기술블로그, 원문 네트워크 차단) — IP 재채번 대신 논리적 서비스 네트워크로 물리적 제약을 우회하다"
source_title: "직방의 Amazon VPC Lattice 기반 IP 중복 VPC 간 DB 연결 구축 사례"
source_url: "https://aws.amazon.com/ko/blogs/tech/zigbang-vpc-lattice-overlapping-ip-vpc-db-connectivity/"
source_name: "AWS 기술블로그(한국)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-14"
category: "architecture"
tags: ["vpc-lattice", "zigbang", "aws", "networking", "overlapping-cidr", "database-connectivity", "multi-account"]
---

# 직방의 Amazon VPC Lattice 기반 IP 중복 VPC 간 DB 연결 구축 사례 (AWS 기술블로그)

> 출처: [직방의 Amazon VPC Lattice 기반 IP 중복 VPC 간 DB 연결 구축 사례](https://aws.amazon.com/ko/blogs/tech/zigbang-vpc-lattice-overlapping-ip-vpc-db-connectivity/) (AWS 기술블로그) · Slack `#개발-뉴스-dev-news`(TechArticles 봇) 경유 · 정리일 2026-12-14
>
> **출처 한계**: `aws.amazon.com`은 WebFetch ENOTFOUND로 직접 열람 불가했고, WebSearch로도 직방의 이 구체적 사례를 찾지 못했다. 다만 VPC Lattice의 일반 매커니즘(겹치는 CIDR을 지원하도록, 소비자 측 VPC가 로컬 ENI를 통해 자기 VPC 안의 IP만 주소로 사용하는 구조)은 AWS 공식 문서와 커뮤니티 분석으로 확인되어, 아래 기술 설명 중 "어떻게"에 해당하는 부분은 직방 사례 자체가 아니라 VPC Lattice의 일반 동작 원리에 근거했음을 명시한다.

## 한 줄 요약

**직방은 서로 다른 리전·계정의 VPC가 IP 대역이 겹쳐 전통적인 VPC 피어링·Transit Gateway로는 연결할 수 없었던 데이터베이스를, Amazon VPC Lattice의 리소스 접근 기능으로 IP 라우팅 없이 사설 네트워크 연결을 구현해 풀었다 — 기존 애플리케이션의 DB 접속 호스트명을 바꾸지 않고도 안정적인 경로를 확보했다는 점이 핵심이다.**

## 핵심 포인트

- **문제: IP 중복은 피어링을 막는다** — 일반적인 VPC 피어링이나 Transit Gateway는 연결하려는 VPC 간 CIDR이 겹치지 않아야 한다는 제약이 있다. 직방은 서로 다른 리전·계정의 VPC 간 IP 대역이 겹치는 상태에서 DB를 연결해야 했다.
- **VPC Lattice의 해법: 로컬 주소로 원격 리소스를 가리킨다** — VPC Lattice의 리소스 접근 기능은 DB를 "리소스"로 등록하고, 소비자 측 VPC 안에 로컬 ENI(VPC 내부 IP)를 만들어 그 로컬 주소로 원격 DB에 접근하게 한다. 양쪽 VPC의 실제 IP 대역이 겹쳐도 라우팅 충돌이 생기지 않는 이유가 여기에 있다.
- **호스트명을 바꾸지 않는다** — 기존 애플리케이션이 쓰던 DB 접속 호스트명을 그대로 유지한 채 연결 경로만 VPC Lattice로 바꿨다. 재채번(IP 재할당)이라는, AWS가 일반적으로 1순위로 권하는 "정공법"을 쓰지 않고도 안정적인 경로를 확보했다.
- **AWS의 공식 대안 순서와의 대조** — AWS는 통상 IP 중복 문제의 1차 해법으로 "재채번"을 권장한다. 직방처럼 재채번이 현실적으로 어려운(이미 운영 중인 다수 서비스의 IP를 전부 바꿔야 하는) 조직에게 VPC Lattice는 재채번을 피하는 차선책으로 기능한다.

## 인상 깊은 문장

> (원문 미열람으로 직접 인용 생략.)

## 댓글

Slack TechArticles 봇이 AWS 기술블로그를 직접 긁어온 글로, hada 댓글 수·HN/Lobsters 큐레이션은 해당 없음. Slack 스레드에 답글 1개가 있었으나 본문은 확인하지 못했다. 직방의 구체적인 트래픽 규모·장애 이력·마이그레이션 기간 등 수치는 원문 미열람으로 이 노트에 담지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든의 VPC Lattice 노트군에 "IP 중복 극복" 사례가 추가됐다

[[2026-09-01-imweb-vpc-lattice-service-network-redesign]]는 "ALB 타겟 그룹의 물리적 한계를 논리적 서비스 네트워크로 넘어선" 사례였고, [[2026-09-20-aws-devops-agent-vpc-lattice-private-connections]]는 "에이전트를 퍼블릭에 노출하지 않고 프라이빗 서비스에 연결"하는 데 VPC Lattice를 썼다. 이번 직방 사례까지 합치면 VPC Lattice의 공통된 가치는 **"물리적 네트워크 제약(타겟 그룹 한도, 퍼블릭 노출 회피, IP 중복)을 논리적 서비스 매핑으로 우회한다"**는 한 문장으로 수렴한다.

### 핵심 전이 2 — "정공법을 못 쓸 때의 차선책"이라는 선택의 구조

재채번이 정답이지만 현실적으로 어렵다는 상황은, 레거시 시스템을 다루는 모든 조직이 흔히 마주치는 "이상적 해법 vs 실행 가능한 해법"의 갈림길이다. VPC Lattice는 그 갈림길에서 "이상적이진 않지만 실행 가능한" 선택지를 제공한다는 점에서, 과거 다룬 레거시 재작성 논의([[2026-12-09-economics-doesnt-matter-rewrite]] 류)와 같은 긴장 구조를 공유한다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — 인수합병·멀티 브랜드 운영으로 서로 다른 PMS/CRS 인스턴스가 각기 다른 클라우드 계정·VPC에서 독립적으로 운영되다가 통합이 필요해지는 경우, IP 대역이 우연히 겹칠 수 있다. 이때 전체 IP 재설계 없이 VPC Lattice로 DB·API를 상호 연결하는 패턴은 그대로 참고할 수 있다. 다만 이는 멀티 계정 인프라 통합이라는 특정 상황에서만 발생하는 접점이라, 일반적인 단일 CRS 운영에는 당장 적용점이 크지 않다.

## 연관 자료

- [[2026-09-01-imweb-vpc-lattice-service-network-redesign]] — 같은 VPC Lattice, ALB 타겟 그룹 한계를 넘어선 선행 사례
- [[2026-09-20-aws-devops-agent-vpc-lattice-private-connections]] — 같은 VPC Lattice, 에이전트를 프라이빗 서비스에 안전하게 연결한 다른 각도의 사례

## 한 달 뒤 회고

*(2027-01-14 즈음 — 직방 사례의 구체적 트래픽 규모·운영 기간을 원문에서 확인할 수 있게 되면 보강하고, VPC Lattice 노트 3건이 공통으로 가리키는 "논리적 서비스 네트워크" 패턴을 온다의 멀티 테넌트 인프라 설계에 적용할 여지가 생겼는지 점검한다.)*

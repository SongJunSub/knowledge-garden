---
title: "Peat (Zabaca, GeekNews 경유) — Neon이 멈춘 Postgres 18/19를, 커뮤니티 포크가 Kubernetes 오퍼레이터로 이어받았다"
source_title: "Peat: A Fully Open-Source Fork of Neon's Serverless Postgres"
source_url: "https://github.com/Zabaca/peat"
source_name: "GitHub (Zabaca/peat)"
referrer_url: "https://news.hada.io/topic?id=38499"
published_at: "2026-12 (추정, HN 제출 시점 기준)"
summarized_at: "2026-12-07"
category: "backend"
tags: ["postgres", "neon", "serverless-database", "kubernetes", "scale-to-zero", "copy-on-write-branch", "open-source-fork"]
---
# Peat (Zabaca, GeekNews 경유) — Neon이 멈춘 Postgres 18/19를, 커뮤니티 포크가 Kubernetes 오퍼레이터로 이어받았다
> 출처: [Peat: A Fully Open-Source Fork of Neon's Serverless Postgres](https://github.com/Zabaca/peat) (GitHub, Zabaca) · 정리일 2026-12-07

## 한 줄 요약

**Neon의 오픈소스 저장소가 2025년부터 새 Postgres 릴리스를 반영하지 않자, Zabaca가 그 스토리지 엔진을 그대로 포크해 Postgres 18/19까지 끌어올리고 Kubernetes 오퍼레이터로 감쌌다 — "오픈소스라도 벤더가 손을 놓으면 커뮤니티가 포크로 이어받는다"는 흔한 패턴의 또 한 사례다.**

## 핵심 포인트

- Peat는 **Neon의 오픈소스 스토리지 엔진을 그대로 활용**하며, Apache 2.0·PostgreSQL 라이선스를 따른다. Neon·Databricks와 제휴 관계는 **아니다**.
- 포크 동기: Neon의 공개 저장소가 ***새 Postgres 버전을 반영하지 않아*** 멈춰 있었고(Slack 발췌는 이 지점에서 끊겼으나 GitHub 원문은 2025년부터 정체됐다고 명시), Peat가 이를 **Postgres 18과 19**까지 끌어올림.
- **Kubernetes 오퍼레이터**: `Platform` 객체 하나에 버킷과 머신 몇 대를 선언하면, 오퍼레이터가 스토리지·컨트롤 플레인·DB 접속 진입점을 설치·실행한다. 각 데이터베이스도 Kubernetes 객체로 관리되며, ***Postgres 버전 전환도 필드 하나만 바꾸면 된다***.
- **Scale-to-zero**: 사용하지 않는 DB는 데이터를 보존한 채 중지되고, ***재연결 시 몇 초 안에 다시 깨어난다*** — Neon이 처음 내세운 컴퓨팅/스토리지 분리의 핵심 가치를 그대로 유지.
- **브랜치**: Copy-on-write 방식이라 데이터를 복사하지 않고 즉시 생성되며, 이후 변경분에만 비용이 든다.
- 현재 **알파 단계**(`peat.zabaca.com/v1alpha1`)이지만 Zabaca 자체 운영 DB에 실제로 쓰이고 있고, kind 클러스터로 약 2분 만에 시험해볼 수 있는 퀵스타트를 제공한다.

## 인상 깊은 문장

> "Peat is an alpha, community-built fork of Neon's open-source serverless Postgres, updated to Postgres 18 and 19 and packaged with a Kubernetes operator." (WebSearch 교차확인 요약, GitHub README 기반)

## 댓글

hada.io 원문 댓글 수·HN 큐레이션 여부는 `news.hada.io` WebFetch 접근 차단(ENOTFOUND)으로 확인하지 못했다. 대신 GitHub 저장소(`Zabaca/peat`)의 `README.md`·`FORK.md`를 WebFetch로 직접 열어 1차 소스를 확보했고, WebSearch로 PromptZone·zeli.app 등 2차 요약과 교차확인해 핵심 수치(지원 버전, scale-to-zero, Kubernetes 오퍼레이터 구조)가 일치함을 확인했다. **한계**: FORK.md가 전하는 포크 경위(커뮤니티 포크 `jclab-oss/neon`을 경유)와 다른 2차 보도(HN 제출자 본인 설명, "Neon 오픈 저장소가 17.5에서 멈췄다")가 ***미묘하게 다른 서사***를 전해, 정확한 포크 계보는 저장소 커밋 이력까지 봐야 확정할 수 있다. 또한 "알파 단계·커뮤니티 테스트 제한적"이라는 한계를 WebSearch 2차 자료가 공통으로 지적한다 — 범용 Neon 대체재로 보기는 아직 이르다.

## 내 생각 · 적용점

- **전이 1 — "벤더가 멈춘 오픈소스를 커뮤니티가 포크로 잇는다"는 패턴은 이 가든에서 반복 관찰된다**: [[2026-11-23-agentic-era-postgres-databases]]가 다룬 "에이전트가 DB를 만들고 버리는" 서버리스 DB 생태계, [[2026-10-03-supabase-acquires-turso]]가 다룬 "초당 DB 하나" 테넌트별 DB 인수합병 흐름과 나란히 놓으면, Neon류 서버리스 Postgres 생태계가 ***벤더 통합(Supabase-Turso)과 커뮤니티 분화(Peat)가 동시에 일어나는 단계***에 있다는 그림이 보인다. 벤더 단일 제품에 전부 베팅하기보다, 핵심 레이어(스토리지 엔진)가 오픈소스로 남아 있는지를 먼저 본다는 원칙을 세울 만하다.
- **전이 2 — "방치된 오픈소스"를 고를 때는 포크의 포크 계보를 추적하는 비용을 감안해야 한다**: FORK.md와 HN 제출자 설명이 엇갈리는 지점에서 보듯, 알파 단계 커뮤니티 포크는 이력 자체가 불투명할 수 있다. 벤더 선택 전 "이 프로젝트가 왜 포크됐는지"를 1차 소스(README/FORK 문서)로 반드시 확인하는 습관이 필요하다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**. CRS가 멀티테넌트 아키텍처로 전환한다면(테넌트=호텔 체인 혹은 개별 호텔 단위), scale-to-zero + copy-on-write 브랜치 조합은 ***접속 빈도가 낮은 소규모 호텔 테넌트의 DB 비용을 구조적으로 줄이는 선택지***가 된다 — 비수기·심야 시간대 접속이 뜸한 소형 숙박업체 전용 인스턴스를 상시 가동하는 대신, 요청 시 몇 초 내 재기동하는 모델로 바꿀 수 있다는 뜻이다. 다만 Peat는 알파 단계이고 운영 안정성 검증 사례가 Zabaca 자체 운영 1건뿐이라, 지금 당장 CRS 프로덕션에 올릴 근거는 아니다 — "컴퓨팅/스토리지 분리가 테넌트별 DB 비용 구조를 바꿀 수 있다"는 설계 원칙만 먼저 참고하고, 실제 도입은 Neon 자체 상용 제품이나 더 성숙한 대안으로 검토하는 게 현실적이다.

## 연관 자료

- [[2026-11-23-agentic-era-postgres-databases]] — 같은 Neon/Postgres 서버리스 생태계, "에이전트가 DB를 만들고 버린다"는 동일 축의 선행 노트
- [[2026-10-03-supabase-acquires-turso]] — "테넌트 단위로 DB를 만들고 버리는" 같은 서버리스 DB 흐름을 다룬 선행 노트, 벤더 통합과 Peat의 커뮤니티 분화가 대조된다

## 한 달 뒤 회고

2027-01-07 즈음 — Peat가 알파를 벗어나 베타/정식으로 올라갔는지, Zabaca 외 다른 운영 사례가 보고됐는지, FORK.md의 포크 계보 서사가 명확해졌는지 점검한다.

---
title: "GitHub Sponsors, OpenFreeMap에 들어온 1,000달러 후원금을 수수료로 뒤바꿔 기록하고 60달러만 지급(GeekNews 경유, OpenFreeMap/hyperknot 정황만 교차확인)— 오픈소스 메인테이너는 플랫폼의 정산 로직까지 스스로 감사해야 한다"
source_title: "미확인 (GeekNews 발췌 외 원 게시물·이슈를 특정하지 못함)"
source_url: "https://news.hada.io/topic?id=38742"
source_name: "GeekNews, 원문 미확인"
referrer_url: "https://news.hada.io/topic?id=38742"
published_at: "확인 불가"
summarized_at: "2026-12-11"
category: "engineering"
tags: ["open-source", "github-sponsors", "funding", "maintainer", "billing-bug", "출처한계"]
---
# GitHub Sponsors, OpenFreeMap에 들어온 1,000달러 후원금을 수수료로 뒤바꿔 기록하고 60달러만 지급(GeekNews 경유, OpenFreeMap/hyperknot 정황만 교차확인) — 오픈소스 메인테이너는 플랫폼의 정산 로직까지 스스로 감사해야 한다

> 출처: [GitHub Sponsors, 1,000달러 후원금을 수수료 1,000달러로 기록하고 60달러만 지급](https://news.hada.io/topic?id=38742) (원문 게시물 미확인, GeekNews 경유) · 정리일 2026-12-11

## 한 줄 요약

**OpenFreeMap(무료 지도 타일 서비스)에 들어온 단체 후원금 1,000달러가 GitHub Sponsors 정산에서 전액 수수료로 잘못 기록돼 원래 수수료였던 60달러만 지급됐고, 개인 후원 4,200달러 이상도 거래 내역에서 통째로 빠졌다는 주장인데, 이 세션에서는 구체적 사건(오픈 게시물·이슈)의 1차 출처를 찾지 못했다.**

## 핵심 포인트

- **단체 후원 정산 역전** — Slack 발췌에 따르면 단체 후원금 1,000달러는 전액 수수료로 기록되고, 원래 수수료였던 60달러만 프로젝트에 지급됐다고 한다. 단체 후원자에게는 후원금+6% 수수료를 합친 1,060달러가 청구됐다는데, 이게 맞다면 정산 로직이 "후원금"과 "수수료" 레이블을 뒤바꾼 버그로 보인다.
- **개인 후원은 통째로 누락** — 수수료 없는 개인 일회성 후원은 거래 내역 자체에서 빠졌고, 4,200달러 이상이 지급되지 않았다는 주장. 한 개인 후원자 영수증에는 "후원액 0달러, 수수료 200달러"로 찍혔다고 한다.
- **GitHub Sponsors의 공식 수수료 정책** — WebSearch로 확인한 GitHub 공식 문서에 따르면, 개인 계정의 후원은 수수료가 없고(100% 메인테이너에게), 기업/단체 계정의 후원에는 최대 6% 수수료가 붙는다. 이 정책 자체는 Slack 발췌의 "6% 수수료" 설명과 일치한다 — 문제는 그 금액이 반대로 기록된 것이라는 주장이다.
- **원 게시물을 찾지 못함** — OpenFreeMap 메인테이너(hyperknot/Zsolt Ero)의 공개 GitHub Sponsors 페이지와 블로그("First month of OpenFreeMap")는 WebSearch로 확인했지만, 이 구체적인 정산 버그를 보도하거나 기록한 게시물·GitHub Community Discussion·이슈는 찾지 못했다 — 비교적 최근(2026-12-11 전후) 발생한 사건이라 검색 인덱스에 아직 반영되지 않았을 가능성이 있다.

## 인상 깊은 문장

> "GitHub Sponsors charges a fee of up to 6% for sponsorships from organization accounts." — GitHub 공식 문서, WebSearch 교차확인(수수료 정책 자체는 사실로 확인되나, 이번 사건의 "역전" 버그는 별도 확인 필요)

## 댓글

**이 노트는 출처 한계가 크다.** news.hada.io 원문은 ENOTFOUND로 접속 불가했고, WebSearch 2회로 OpenFreeMap·hyperknot·GitHub Sponsors 수수료 정책까지는 확인했지만, Slack 발췌가 설명하는 구체적 버그(후원금-수수료 역전, 4,200달러 누락)를 보도한 1차 자료는 찾지 못했다. 따라서 이 노트는 **"GitHub Sponsors 수수료 정책이 실존하고 OpenFreeMap이 실존 프로젝트라는 것"까지만 교차확인됐고, 핵심 사건 자체는 Slack 발췌를 그대로 신뢰한 것**이라는 한계를 명시한다. hada 댓글 수·반응도 확인 불가.

## 내 생각 · 적용점

### 핵심 전이 1 — "아무도 오픈소스에 돈을 내지 않는다"는 문제의 또 다른 층위: 돈을 내도 전달이 안 된다

[[2026-09-21-nobody-pays-for-open-source]]는 오픈소스 메인테이너에게 돈이 흘러가지 않는다는 구조적 문제를, "진짜 돈은 레지스트리 계층에서 오간다"는 관찰로 설명한다. 이번 사건이 사실이라면 한 단계 더 나쁜 버전이다 — ***돈을 내려는 후원자가 실제로 있어도, 플랫폼의 정산 버그가 그 돈을 메인테이너에게 전달하지 못하게 막는다.*** "돈을 내게 만드는 것"과 "낸 돈이 실제로 전달되는 것"은 별개의 문제라는 걸 보여준다.

### 핵심 전이 2 — 무급 유지보수자 구조의 연장선

[[2026-10-09-open-source-maintainers-internet-plumbers]]는 "40억 대 휴대전화가 한두 명의 무급 유지보수자에게 기대고 있다"는 구조를 다룬다. OpenFreeMap처럼 소수가 운영하는 인프라성 오픈소스가 후원 수입마저 플랫폼 버그로 깎인다면, 이런 구조적 취약성이 한층 더 악화된다.

### 핵심 전이 3 — 지속 가능한 오픈소스 수익화의 성공 사례와 대조

[[2026-11-25-emailengine-open-source-to-source-available-mrr]]는 오픈소스에서 소스 가용(source-available) 라이선스로 전환해 월 반복 매출을 만든 성공 사례다. OpenFreeMap 사건이 사실이라면, "후원"이라는 가장 수동적인 수익화 경로조차 플랫폼을 신뢰할 수 없다는 반증이 되고, EmailEngine처럼 직접 과금 구조를 설계하는 쪽이 더 안전하다는 논거로 쓸 수 있다.

### Claude 활용 관점

이 사건의 교훈은 실무적이다 — 외부 플랫폼(결제·후원·광고 정산 등)에 돈이 걸린 로직을 넣을 때는, 정산 내역을 주기적으로 교차검증하는 스크립트를 만들어두는 게 안전하다. Claude Code로 "이번 달 Stripe/정산 내역과 우리 쪽 장부가 금액·건수 기준으로 일치하는지" 비교하는 간단한 검증 스크립트를 짜두는 루틴은 이런 사고를 조기에 잡는 값싼 보험이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS·PMS도 결제 게이트웨이·OTA 커미션 정산처럼 제3자가 돈의 흐름을 계산해 돌려주는 구조가 많다. 이 사건이 주는 원칙은 "정산 금액을 플랫폼의 보고서만 믿지 말고, 독립적으로 재계산해 교차검증하라"는 것 — 특히 수수료율이 바뀌거나 신규 결제 채널을 추가한 직후에는 1회성 전수 검증이 필요하다.

## 연관 자료

- [[2026-09-21-nobody-pays-for-open-source]] — 계열, 오픈소스에 돈이 흘러가지 않는 구조적 문제의 또 다른 층위
- [[2026-10-09-open-source-maintainers-internet-plumbers]] — 계열, 소수 무급 유지보수자에게 의존하는 인프라 오픈소스의 취약성
- [[2026-11-25-emailengine-open-source-to-source-available-mrr]] — 대조, 후원 대신 직접 과금 구조로 전환해 성공한 사례

## 한 달 뒤 회고

*(2027-01-11 즈음 — OpenFreeMap 메인테이너의 공개 후속 설명이나 GitHub의 정산 버그 수정 공지가 나왔는지, 이 사건의 1차 출처를 다시 검색해 확인.)*

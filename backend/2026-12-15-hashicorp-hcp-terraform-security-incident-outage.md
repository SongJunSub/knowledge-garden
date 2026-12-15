---
title: "HashiCorp HCP Terraform, 보안 사고로 서비스 중단 (GeekNews 경유, '5일간' 표현은 교차확인 실패) — 복구 발표는 지역마다 다르게 들리고, 피해 범위 설명은 늘 '소수 고객'으로 좁혀진다"
source_title: "HashiCorp Suspends HCP Terraform After Finding Unauthorized Access"
source_url: "https://status.hashicorp.com/"
source_name: "HashiCorp 공식 상태 페이지, The Hacker News, BleepingComputer 등 교차확인"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "2026-12-09(침해 발견) ~ 확인 불가(복구 완료 시점)"
summarized_at: "2026-12-15"
category: "backend"
tags: ["hashicorp", "terraform", "security-incident", "outage", "iac", "supply-chain", "incident-response"]
---

# HashiCorp HCP Terraform, 보안 사고로 서비스 중단

> 출처: [HashiCorp 상태 페이지](https://status.hashicorp.com/) 및 교차확인 보도 · Slack `#개발-뉴스-dev-news`(GeekNews, id=38990) 경유 · 정리일 2026-12-15
>
> **출처 한계**: `news.hada.io` 원문은 WebFetch ENOTFOUND로 막혔다. WebSearch로 The Hacker News, BleepingComputer, esecurityplanet 등 복수 매체가 "HCP Terraform 무단 접근으로 서비스 중단"을 보도한 사실은 교차확인했다. 그러나 Slack 발췌의 **"5일간 서비스 중단"이라는 구체 기간과 "12월 15일 오전 10시 복구 목표"는 1차 출처로 확인하지 못했다** — 검색된 보도들은 침해 발견 시점을 2026-12-09 16:13 UTC(HCSEC-2026-64)로 기록하며, 정리일(12월 15일) 기준으로는 6일째이고 복구 완료를 확인한 보도는 찾지 못했다. "5일"은 Slack 봇이 다른 시점 기준으로 계산했거나, 이 노트 작성 시점에 아직 반영되지 않은 더 최신 소식일 가능성이 있다.

## 한 줄 요약

**HashiCorp가 HCP Terraform에서 무단 접근을 발견하고 서비스를 전면 중단한 지 최소 6일(검색 시점 기준)이 지났고, 자체 호스팅·온프레미스 제품은 영향 밖이라고 선을 그었지만 "소수 고객"이라는 피해 범위 설명과 Terraform state 파일·클라우드 자격증명 노출 가능성은 IaC를 쓰는 모든 조직에 공통된 리스크를 환기시킨다.**

## 핵심 포인트

- **침해 발견과 즉시 중단** — ***(교차확인)*** HashiCorp는 2026년 12월 9일 16:13 UTC경 HCP Terraform 환경에서 무단 접근을 확인하고 서비스를 즉시 중단했다(공지 HCSEC-2026-64).
- **영향받은 고객에 개별 통지** — 전체 고객 중 소수가 영향을 받았으며, 해당 고객에게는 개별 통지를 마쳤다고 발표했다.
- **자체 호스팅·온프레미스는 영향 밖** — Vault, Terraform, Packer, Boundary, Consul, Nomad 등 자체 호스팅·온프레미스 제품과 기존에 배포된 제품은 이번 무단 접근의 영향을 받지 않았다고 밝혔다.
- **노출 가능 데이터 — Terraform state, 변수, 클라우드 자격증명** — ***(교차확인, 복수 매체)*** 보도에 따르면 노출될 수 있는 데이터로 Terraform state 파일, 변수, 클라우드 서비스 제공업체 자격증명, 액세스 토큰이 언급된다.
- **CI 시스템 침해와의 연관성은 미확인** — 12월 5일 HashiCorp의 CI 시스템에서도 악성 활동이 발견됐으나, 이것이 이번 HCP Terraform 무단 접근과 연결되는지는 회사가 확인하지 않았다.
- **복구 시점 불일치** — Slack 발췌는 "12월 15일 오전 10시(KST) 복구 목표"를 전하지만, WebSearch로 찾은 보도 중 복구 완료를 확인한 것은 없었다.

## 인상 깊은 문장

> (HashiCorp 공식 공지 전문 직접 열람 실패로 인용 생략. 교차확인된 보도 요약에 의존했다.)

## 댓글

GeekNews 댓글 수·HN/Lobsters 큐레이션 여부는 확인하지 못했다. "5일간 중단"이라는 기간과 "소수 고객"이라는 피해 범위 모두 1차 출처(HashiCorp 공식 공지 전문)를 직접 열람하지 못한 채 2차 보도로만 재구성했다는 한계가 있다. IaC 벤더의 보안 사고 보도는 "피해 고객 수"를 구체적으로 밝히지 않는 경우가 많아, "소수"라는 표현의 실제 규모를 가늠하기 어렵다는 점도 남긴다.

## 내 생각 · 적용점

### 핵심 전이 1 — "복구는 빠르고, 원인 설명은 더디다"는 이 가든의 반복 패턴과 같은 축

[[2026-11-14-microsoft-365-outlook-outage]], [[2026-11-17-microsoft-email-outage-july-patch-defect]], [[2026-11-25-microsoft-code-red-exchange-outage-response]] 세 노트가 "복구 발표는 수 시간, 원인 설명은 며칠 걸리는 패턴이 반복된다"고 연속 기록했던 것과 이번 HashiCorp 사고는 같은 결이다 — 다만 이번엔 그 간극이 "며칠"이 아니라 Slack 발췌와 1차 보도 사이 **아예 기간 자체가 엇갈리는** 더 심한 버전이다. 인프라 벤더의 장애 커뮤니케이션은 시간이 지나도 투명성이 개선되지 않는다는 가설이 이 가든 안에서 계속 재확인되고 있다.

### 핵심 전이 2 — IaC 상태 파일 노출은 보안 사고 챕터의 새 소재

[[2026-12-11-cisco-secure-email-gateway-root-rce-exploited]]가 "패치는 나와 있지만 우회책은 없다"는 네트워크 장비 취약점이었다면, 이번 사고는 Terraform state라는 **IaC 메타데이터 자체가 자격증명을 담고 있어 침해 시 폭발 반경이 큰** 다른 유형의 공급망 리스크를 보여준다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS/PMS 인프라를 Terraform으로 관리한다면, state 파일에 클라우드 자격증명·DB 비밀번호가 평문 또는 재구성 가능한 형태로 남아있지 않은지 점검할 계기가 된다. 호스팅 IaC SaaS(HCP Terraform 등)에 state를 맡기는 경우, 벤더 침해가 곧 우리 인프라 자격증명 노출로 직결될 수 있다는 점을 공급망 리스크 평가에 반영할 만하다. 다만 이번 사고 자체가 온다의 직접적인 운영 의사결정으로 이어지는 사안은 아니다.

## 연관 자료

- [[2026-11-14-microsoft-365-outlook-outage]] — "복구는 빠르고 원인 설명은 느리다" 패턴의 선행 사례
- [[2026-11-17-microsoft-email-outage-july-patch-defect]] — 같은 패턴의 원인 규명 지연 사례
- [[2026-11-25-microsoft-code-red-exchange-outage-response]] — 장애 이후 조직의 공개 커뮤니케이션 방식을 다룬 사례
- [[2026-12-11-cisco-secure-email-gateway-root-rce-exploited]] — 같은 시기의 다른 공급망·인프라 보안 사고

## 한 달 뒤 회고

*(2027-01-15 즈음 — HashiCorp 공식 공지 전문을 직접 확인해 실제 중단 기간과 복구 완료 시점, 영향받은 고객 규모를 재검증하고 이 노트의 "5일" 표기를 바로잡는다.)*

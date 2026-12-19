---
title: "온프레미스 자체 관리 Kerberos와 LDAP으로 AWS 데이터베이스 접근 통제와 쿼리 감사 구성하기 (AWS 기술블로그) — 사내 신원과 IAM 역할을 연결 브로커가 임시 자격 증명으로 매핑한다"
source_title: "온프레미스 자체 관리 Kerberos와 LDAP으로 AWS 데이터베이스 접근 통제와 쿼리 감사 구성하기"
source_url: "https://aws.amazon.com/ko/blogs/tech/control-and-audit-aws-database-access-with-self-managed-kerberos-and-ldap/"
source_name: "AWS 기술블로그 (Slack #개발-뉴스-dev-news, TechArticles 봇)"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-19"
category: "backend"
tags: ["aws", "kerberos", "ldap", "database-access-control", "audit", "출처한계"]
---

# 온프레미스 자체 관리 Kerberos와 LDAP으로 AWS 데이터베이스 접근 통제와 쿼리 감사 구성하기 (AWS 기술블로그)

> 출처: [온프레미스 자체 관리 Kerberos와 LDAP으로 AWS 데이터베이스 접근 통제와 쿼리 감사 구성하기](https://aws.amazon.com/ko/blogs/tech/control-and-audit-aws-database-access-with-self-managed-kerberos-and-ldap/) (AWS 기술블로그) · Slack `#개발-뉴스-dev-news`(TechArticles 봇) 경유 · 정리일 2026-12-19
>
> **출처 한계**: 이 세션은 `aws.amazon.com`에 WebFetch ENOTFOUND로 막혀 원문을 읽지 못했다. TechArticles 봇의 4줄 bullet이 1차 근거이며, AWS가 Kerberos·LDAP 연동 데이터베이스 인증 가이드를 다수 공식 문서로 제공한다는 일반적 배경은 익히 알려진 사실이지만 이 특정 글의 구체 구성(연결 브로커 명칭, 지원 엔진 목록)은 원문 없이는 확인할 수 없다.

## 한 줄 요약

**MIT Kerberos와 OpenLDAP을 연동해 AWS 데이터베이스 접근을 통제하는 구성 방법을 소개하며, 연결 브로커를 통해 사내 신원과 AWS IAM 역할을 매핑해 임시 자격 증명을 발급하는 구조로 엔진별로 다른 인증 방식·데이터 권한 설정을 체계화한다.**

## 핵심 포인트

- **인증 연동**: MIT Kerberos와 OpenLDAP을 연동해 온프레미스 사내 신원 체계를 AWS 데이터베이스 접근에 그대로 사용.
- **자격 증명 매핑**: 연결 브로커가 ***사내 신원과 AWS IAM 역할을 매핑***해 임시 자격 증명을 발급 — 영구 키 대신 단기 토큰 기반 접근.
- **엔진별 체계화**: 데이터베이스 엔진마다 다른 인증 방식과 데이터 권한 설정을 체계화하고, 엔진별 감사 기록의 차이점을 분석.
- **설계 원칙**: 직무별 권한 부여와 변경 사항 반영을 위한 ***체계적인 접근 제어 설계***를 강조(Slack 발췌 절단으로 구체 수치·사례는 미확인).

## 인상 깊은 문장

> "연결 브로커를 통해 사내 신원과 AWS IAM 역할을 매핑하여 임시 자격 증명을 발급하는 구조 설명" (Slack 봇 발췌)

## 댓글

이 글은 TechArticles 봇을 통해서만 수집됐고 hada 댓글 수 자체가 존재하지 않는다. **출처 한계**: 원문 미확인으로 구체적인 연결 브로커 제품명(AWS가 제공하는 특정 서비스인지 커스텀 구축인지), 지원 엔진 목록, 감사 로그 저장 위치 등 실무에 필요한 세부는 확인할 수 없었다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-12-19-aws-active-directory-database-access-control]]과 사실상 같은 주제의 짝 글

같은 날 같은 TechArticles 봇이 올린 [[2026-12-19-aws-active-directory-database-access-control]]은 ***Active Directory 버전***, 이 글은 ***Kerberos·LDAP 버전***으로, 둘 다 "온프레미스 신원 체계를 AWS 데이터베이스 접근 통제에 연결한다"는 같은 문제를 다른 온프레미스 신원 솔루션으로 접근한다. AWS가 같은 날 두 가지 변형을 동시에 발행했다는 사실 자체가, ***온프레미스-클라우드 하이브리드 환경의 접근 통제 수요가 크다***는 신호로 읽힌다.

### 핵심 전이 2 — 영구 키 대신 임시 자격 증명이라는 원칙의 반복

"임시 자격 증명 발급"이라는 설계는 [[2026-09-23-shinyhunters-fbi-breach-claim]] 등 자격 증명 유출 사건들이 반복해서 보여주는 "***영구 키가 유출되면 영구적으로 위험***"이라는 교훈에 대한 구조적 해법이다 — 단기 토큰은 유출돼도 피해 시간을 제한한다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 높음(구체적)**: PMS·CRS가 다루는 고객 결제·개인정보 데이터베이스는 직무별 접근 범위가 명확히 나뉘어야 하고, 특히 ***퇴사·부서 이동 시 접근 회수가 즉시 반영***돼야 한다. 사내 신원 체계(LDAP·AD)와 AWS IAM을 임시 자격 증명으로 매핑하는 이 구조는, 다수 파트너·협력사 직원이 CRS 데이터에 접근해야 하는 온다 환경에 직접 참고할 만한 설계다 — 영구 DB 계정 대신 단기 토큰 기반 접근으로 전환할 근거가 된다.

## 연관 자료

- [[2026-12-19-aws-active-directory-database-access-control]] — 같은 날 같은 주제의 Active Directory 버전
- [[2026-12-19-sinjimoru-aws-quick-erp-automation]] — 같은 배치의 "연결 범위 확장" 축과 짝을 이루는 "접근 통제" 쪽 사례

## 한 달 뒤 회고

*(2027-01-19 즈음 — aws.amazon.com 접근이 풀려 원문의 정확한 구성(연결 브로커 제품명 등)을 확인했는지, 사내 DB 접근에 임시 자격 증명 방식을 검토했는지 점검.)*

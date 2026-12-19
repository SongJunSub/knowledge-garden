---
title: "Oracle VirtualBox, 핵심 개발자 이탈에 전 개발진이 포크 검토 (Phoronix·ItsFOSS 등 다수 매체 공식 확인) — 24년 설계 책임자가 떠난 뒤, 남은 사람들이 이름을 새로 짓고 있다"
source_title: "Oracle VirtualBox, 핵심 개발자 이탈에 전 개발진이 포크 검토"
source_url: "https://news.hada.io/topic?id=39225"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39225"
published_at: "2026-12-17 (Phoronix 보도 기준)"
summarized_at: "2026-12-19"
category: "engineering"
tags: ["virtualbox", "oracle", "open-source-governance", "maintainer-departure", "fork"]
---

# Oracle VirtualBox, 핵심 개발자 이탈에 전 개발진이 포크 검토 (다수 매체 공식 확인)

> 출처: [Oracle VirtualBox, 핵심 개발자 이탈에 전 개발진이 포크 검토](https://news.hada.io/topic?id=39225) (GeekNews 경유) · 정리일 2026-12-19
>
> **출처 확인**: `news.hada.io` WebFetch는 ENOTFOUND로 막혔지만, 이 사건은 ItsFOSS·Phoronix·zeli.app 등 다수 독립 매체로 교차확인됐다 — 이번 배치 중 신뢰도가 가장 높은 항목이다. 다만 "Oracle이 개발팀 전체를 해고했다"는 일부 과장된 보도는 출처가 불분명한 Flathub 댓글로 거슬러 올라가 ***확인되지 않는다***고 Phoronix 등이 명시한다.

## 한 줄 요약

**24년간 VirtualBox 설계를 이끌던 책임자 Knut St. Osmundsen이 2026년 10월 Oracle을 떠나고 다른 개발자들도 잇따라 이탈하면서, 전 개발진이 GitHub 성명을 통해 새 이름으로 프로젝트를 포크하는 방안을 검토 중이라고 밝혔다 — 다만 "Oracle이 팀 전체를 해고했다"는 소문은 1차 출처가 없는 과장이다.**

## 핵심 포인트

- **설계 책임자 이탈(교차확인)**: 2002년 InnoTek 시절부터 24년간 VirtualBox 개발을 이끌어온 Knut St. Osmundsen이 2026년 10월 Oracle을 떠남. Vadim Galitsyn도 11월 이탈한 것으로 보도됨.
- **개발 활동 급감(교차확인)**: 2026년 9월 마지막 2주 동안 개발자 3명이 최소 35건의 커밋을 올린 뒤 ***활동 그래프가 뚝 끊김***.
- **포크 검토(교차확인)**: 2026년 12월 17일 Phoronix 보도에 따르면 전직 VirtualBox 개발자 일부가 새 이름으로 포크를 만드는 방안을 검토 중. Alexander Eichner가 GitHub에 올린 개인 성명은 ***"Oracle의 공식 입장이 아니다"***라고 명시했고, Andreas Loffler·Klaus Espenlaub 등 전직 개발자들이 공동 서명.
- **과장된 소문(교차확인으로 반박됨)**: "Oracle이 VirtualBox 개발팀 전체를 해고했다"는 주장은 출처가 Flathub 댓글 하나로 거슬러 올라가며, Oracle의 공식 발표는 없다 — 다수 매체가 이 점을 명시적으로 지적.
- **현재 상태**: 기존 설치본은 계속 동작하며, 오픈소스 기반(GPL)이라 포크 자체는 법적으로 항상 가능.

## 인상 깊은 문장

> "전직 개발자들은 GitHub 성명을 통해 지난 20년간 만들어 온 제품이 사라지는 것을 원치 않는다고 밝힘" (Slack 봇 발췌, Phoronix 보도와 일치)

## 댓글

GeekNews 댓글 수는 news.hada.io 차단으로 확인하지 못했다. 사실관계 자체는 Phoronix·ItsFOSS 등 다수 독립 매체로 잘 뒷받침되는 드문 사례다 — 다만 "팀 전체 해고" 같은 과장된 파생 소문과 확인된 사실(설계 책임자 등 소수 핵심 인력 이탈)을 구분해서 읽어야 한다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-11-03-occupysaas-ai-oss-saas-alternative]]와 "핵심 인력이 떠나면 커뮤니티가 대체재를 만든다"는 같은 패턴

[[2026-11-03-occupysaas-ai-oss-saas-alternative]]에서 다룬 "해고된 엔지니어들이 AI로 벤더 종속 SaaS의 클린룸 대체재를 만드는" 사례와, 이 글의 "핵심 개발자들이 떠난 자리에서 전 개발진이 직접 포크를 검토하는" 상황은 ***같은 구조(핵심 인력 유출 → 커뮤니티 자구책)***를 상업 소프트웨어와 오픈소스 양쪽에서 보여준다.

### 핵심 전이 2 — [[2026-09-21-nobody-pays-for-open-source]]의 지속가능성 문제가 현실화된 사례

"오픈소스 유지보수자에게 아무도 돈을 내지 않는다"는 구조적 문제([[2026-09-21-nobody-pays-for-open-source]])가, VirtualBox처럼 ***대기업이 품은 오픈소스조차 핵심 인력 이탈 한 번에 사실상 멈출 수 있다***는 걸 보여주는 구체 사례다. 오픈소스화됐다고 해서 지속가능성이 자동으로 보장되지 않는다는 반증.

## 호스피탈리티 / CRS 적용 포인트

**멀다**: 가상화 소프트웨어 자체는 온다 CRS 업무와 직접 접점이 없다. 다만 ***"핵심 설계자 한 명에게 20년 넘게 의존해온 시스템이, 그 사람이 떠나는 순간 사실상 멈출 수 있다"***는 구조적 교훈은, 사내 레거시 시스템 중 특정 개발자 한 명에게 지식이 집중된 모듈이 있는지 점검해야 한다는 가벼운 리스크 관리 원칙으로만 참고할 수 있다 — [[2026-12-18-oliveyoung-settlement-system-improvement-part1]]에서 이미 다룬 "특정 개발자 한 명에게 묶인 장애점"과 같은 교훈.

## 연관 자료

- [[2026-11-03-occupysaas-ai-oss-saas-alternative]] — 핵심 인력 이탈 후 커뮤니티가 대체재를 만드는 같은 패턴
- [[2026-09-21-nobody-pays-for-open-source]] — 오픈소스 지속가능성 문제의 배경
- [[2026-12-18-oliveyoung-settlement-system-improvement-part1]] — "특정 개발자 한 명에게 묶인 장애점"이라는 같은 교훈

## 한 달 뒤 회고

*(2027-01-19 즈음 — 전직 개발진의 포크가 실제로 이름을 갖추고 출시됐는지, Oracle이 공식 입장을 밝혔는지 점검.)*

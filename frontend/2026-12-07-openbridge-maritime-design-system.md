---
title: "OpenBridge - 선박과 산업 장비를 위한 오픈소스 디자인 시스템 (OpenBridge 컨소시엄) — 27개 파트너가 '화면이 다르면 사고가 난다'는 전제로 10년을 설계했다"
source_title: "OpenBridge Design System"
source_url: "https://azalea-iris-ae2b.squarespace.com/about-openbridge"
source_name: "OpenBridge (프로젝트 공식 사이트)"
referrer_url: "https://news.hada.io/topic?id=38443"
published_at: "2025-02 (6.0 버전 공개 기준, 원문 미확인)"
summarized_at: "2026-12-07"
category: "frontend"
tags: ["design-system", "maritime-ux", "safety-critical-ui", "open-source", "출처한계"]
---
# OpenBridge - 선박과 산업 장비를 위한 오픈소스 디자인 시스템 (OpenBridge 컨소시엄)

> 출처: [OpenBridge Design System](https://azalea-iris-ae2b.squarespace.com/about-openbridge) (OpenBridge 공식 사이트 추정, GeekNews 경유) · 정리일 2026-12-07

## 한 줄 요약

**OpenBridge는 선박 조타실·산업 관제실마다 제각각인 항법·경보·제어 화면을 하나의 공통 디자인 언어로 통일하는 27개 파트너 컨소시엄 프로젝트다 — 연구 가이드라인으로 10년 가까이 쌓아온 뒤 2025년에야 "바로 쓸 수 있는 코드 라이브러리"로 전환됐다.**

## 핵심 포인트

- **OpenBridge**는 선박 조타실(bridge)과 산업 관제실(control room)의 항법·계기판·경보·장비 제어 화면을 설계할 때 쓰는 공통 디자인 시스템. 장비 제조사마다 표시·조작 방식이 달라 생기는 혼란을 줄이는 것이 목적
- 원래는 **연구·혁신 프로젝트**로 시작했고(배를 더 낫고 안전하게 조작하도록 하는 사용자 인터페이스 개발), 2025년에 "디자인 가이드라인"에서 **"바로 쓸 수 있는 오픈소스 코드 라이브러리"**(버전 6.0)로 전환됨 — 디자인 자산만 공개하던 단계에서 실제 구현 컴포넌트까지 공개하는 단계로 넘어간 변곡점
- **Figma UI 키트**를 제공해 조타실·원격운영센터(ROC)·관제실용 디자인을 바로 가져다 쓸 수 있고, 해양·산업용 아이콘도 **2,000개 이상** 제공
- 웹 컴포넌트 기술 스택(Lit 등 구체적 프레임워크)은 이번 WebSearch로는 명시적으로 확인되지 않음 — "web components"라는 표현만 2차 자료에 등장하고 구체적 라이브러리명은 공식 저장소를 직접 봐야 확인 가능
- 선박 전용이 아니라 **엔진 제어실, 육상 원격운영센터(ROC)**까지 적용 범위를 넓히는 추세이며, 항해 계기판부터 산업 자동화, AR 오버레이까지 다양한 화면에 같은 컴포넌트를 재사용함
- **27개 파트너로 구성된 오픈 컨소시엄**이 플랫폼을 공동 개발 — 단일 벤더가 아니라 조선·해운·장비 제조사들이 함께 표준을 만드는 거버넌스 구조

## 인상 깊은 문장

> "Openbridge has an open consortium (currently 27 partners) that collaborates to develop the OpenBridge platform." (WebSearch 교차확인, Marine Link 보도 재인용)

## 댓글

hada.io 원문 댓글 수·HN/Lobsters 큐레이션 여부 미확인(news.hada.io WebFetch 접근 차단, marinelink.com·a16z.com급 다른 도메인도 이 세션에서 접속 차단됨). **출처 한계**: WebSearch로 OpenBridge의 실체(연구 컨소시엄, 27개 파트너, 6.0 버전, Figma 키트, 2,000개 이상 아이콘)는 Marine Link·Medium(Ocean Industries Concept Lab)·Product Hunt·공식 사이트 등 복수 2차 자료로 교차확인했으나, **"Lit 기반 Web Components"라는 Slack 발췌의 구체적 기술 스택은 검색으로 직접 확인하지 못했다** — "web components를 제공한다"는 사실까지만 확인되고 Lit이라는 특정 프레임워크명은 1차 저장소 확인이 필요한 미확정 사항으로 남긴다. published_at도 6.0 버전(2025-02) 기준 추정이며, Slack에서 공유된 이번 글/업데이트의 정확한 발행일은 확인하지 못했다.

## 내 생각 · 적용점

- **전이 1 — "안전에 직결된 화면일수록 디자인 일관성의 값이 커진다"는 원칙은 범용 디자인 시스템 논의에 빠져 있는 경우가 많다**: [[2026-08-05-future-of-design-systems-context]]가 말한 "판단층은 조직이 책임지는 결정의 기록이라 양도할 수 없다"는 원칙을, OpenBridge는 "오경보·오조작이 사고로 이어지는 화면"이라는 가장 극단적인 사례로 증명한다. 일반 SaaS 디자인 시스템 논의와 안전critical 시스템 디자인 시스템 논의를 같은 잣대로 보면 안 된다는 교훈.
- **전이 2 — "10년 걸린 연구 가이드라인 → 코드 라이브러리 전환"이라는 타임라인은, 디자인 시스템이 충분히 무르익기 전에 코드로 굳히는 것의 위험을 보여준다**: Astryx([[2026-07-06-astryx-meta-open-source-design-system]])가 "8년 내부 검증 후 공개"했다는 것과 같은 패턴 — 좋은 디자인 시스템은 검증 기간이 길다는 공통 신호로 읽힌다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적이지만 원칙은 구체적으로 전이 가능).** CRS는 여러 PMS·OTA·채널 매니저 벤더의 화면/데이터를 통합해 보여주는 플랫폼이라, "장비마다 다른 표시 방식이 혼란을 일으킨다"는 OpenBridge의 출발 문제의식과 구조적으로 닮아 있다:
- CRS 대시보드에서 과금 오류, 예약 충돌, 연동 실패 같은 **"경보성" 알림**의 색상·배치·우선순위 규칙을 통일하는 것은 OpenBridge의 "경보 표시 공통 규칙"과 바로 대응되는 원칙이다. 지금 각 연동 모듈(PMS 알림, OTA 알림, 결제 알림)이 서로 다른 UI 패턴으로 경고를 띄운다면, 안전critical 디자인 시스템의 관점에서 통일할 가치가 있다.
- 반면 "27개 파트너가 협업하는 산업 컨소시엄 표준"이라는 거버넌스 구조 자체는 온다 같은 단일 B2B 벤더에게는 과한 틀이다. 멀티 벤더 업계 표준을 만드는 수준까지는 가지 않더라도, "안전/과금 critical 화면은 일반 UI보다 더 엄격한 디자인 규칙을 적용한다"는 원칙만 가져오면 충분하다.

## 연관 자료

- [[2026-08-05-future-of-design-systems-context]] — "시스템을 기계가 읽을 수 있게 만들되 판단은 사람이 쥔다"는 원칙이 이 글의 안전critical 맥락에서 가장 극단적으로 확인됨
- [[2026-07-06-astryx-meta-open-source-design-system]] — 같은 "오랜 내부 검증 후 오픈소스 공개" 패턴을 가진 디자인 시스템
- [[2026-11-23-working-with-designers]] — 공용 컴포넌트 팀과 제품 팀 사이 갈등이라는, OpenBridge 같은 컨소시엄형 표준에서 특히 커질 수 있는 긴장

## 한 달 뒤 회고

2027-01-07 즈음 — OpenBridge 공식 GitHub 저장소를 직접 열어 웹 컴포넌트 기술 스택(Lit 여부)과 2026-12 시점 공유된 업데이트의 정확한 발행일을 확인한다.

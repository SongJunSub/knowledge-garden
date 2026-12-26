---
title: "삼성 SmartThings, Home Assistant 클라우드 연동 유료화(월 4.99달러, 2026-12-15 시행) — 무료로 열어뒀던 API를 닫는 데는 공지 한 번이면 충분하다"
source_title: "SmartThings Will Charge Home Assistant Users $4.99 a Month After December 15"
source_url: "https://www.digitalcitizen.life/smartthings-home-assistant-integration-paid-developer-plan-december-15/"
source_name: "DigitalCitizen (WebSearch 요약 경유) + SmartThings 공식 포럼/블로그 공지(WebSearch로 존재·제목만 확인, 본문 직접 접속 실패)"
referrer_url: "https://news.hada.io/topic?id=39639"
published_at: "2026-12-15"
summarized_at: "2026-12-26"
category: "backend"
tags: ["smartthings", "home-assistant", "api", "paywall", "vendor-lock-in", "smart-home", "platform-economics"]
---

# 삼성 SmartThings, Home Assistant 클라우드 연동 유료화(월 4.99달러, 2026-12-15 시행)

> 출처: [SmartThings Will Charge Home Assistant Users $4.99 a Month After December 15](https://www.digitalcitizen.life/smartthings-home-assistant-integration-paid-developer-plan-december-15/) (DigitalCitizen, GeekNews 경유) · 정리일 2026-12-26
> **출처 한계**: `news.hada.io`, `blog.smartthings.com`, `community.smartthings.com`, `digitalcitizen.life` 전부 이 세션의 네트워크 허용 목록 밖이라 WebFetch가 전면 차단(ENOTFOUND)됐다. 아래 내용은 WebSearch 결과 스니펫(DigitalCitizen·NeoTeo·GadgetHacks·AndroidAuthority 등 복수 매체 요약)과 Slack 발췌(GeekNews 봇 요약)를 교차 대조한 것이며, **1차 소스(SmartThings 공식 블로그/포럼 공지 원문)는 직접 읽지 못했다.**

## 한 줄 요약

**삼성이 SmartThings 클라우드 API를 2026년 12월 15일부로 유료화하면서, Home Assistant의 SmartThings 연동도 월 4.99달러짜리 개인용 Developer Plan(월 10만 API 호출, 최대 10개 앱) 가입 없이는 끊긴다 — 한국 등 9개국에만 플랜이 열려 있고, 플랜 자체를 가입할 수 없는 나라는 그냥 무료 연동이 끝난다.**

## 핵심 포인트

- **시행일**: 2026년 12월 15일부터 Home Assistant의 기존 SmartThings 클라우드 연동에 유료 Developer Plan 가입이 필요. 오늘(2026-12-26) 기준 이미 적용 중인 변경.
- **가격·한도**: 개인용 Developer Plan **월 4.99달러(세전)**, 계정당 **월 10만 회 API 호출**, **최대 10개 앱 설치**, 가정용(personal household) 용도로 한정. WebSearch로 확인한 복수 매체(DigitalCitizen, NeoTeo, GadgetHacks)가 같은 숫자를 독립적으로 보도해 금액·한도는 신뢰도가 높다.
- **지역 제한이 핵심 함정**: 플랜은 ***9개국에서만 가입 가능***하고, **가입할 수 없는 국가의 사용자는 돈을 낼 방법조차 없이 기존 무료 연동이 그냥 종료**된다. 한국은 가입 가능국에 포함된 것으로 Slack 발췌가 명시.
- **쿼터 소진 시 동작**: Home Assistant는 서버 전송 이벤트(SSE)로 폴링을 줄여 API 호출량을 아끼지만, **월 한도를 다 쓰면 그 달이 끝날 때까지 SmartThings와 통신 자체가 막힌다** — 집 안 기기 제어가 멈출 수 있다는 뜻.
- **무료로 남는 것(복수 매체 공통 보도)**: SmartThings 앱 자체의 루틴·자동화·씬, 로컬 허브 기반 제어는 유료화 대상이 아니고, **클라우드 API를 직접 거치는 서드파티 연동(Home Assistant 포함)만** 영향을 받는다.
- **타임라인 불일치**: 일부 매체는 "유료 전환이 2026년 10월부터 예고됐고 11월 4일부터 신규 앱 생성이 막혔다"고 보도해, 이번 12월 15일은 최종 시행일이지 발표 시점이 아니다 — **공지와 시행 사이에 유예기간이 있었다.**

## 인상 깊은 문장

> "SmartThings Will Charge Home Assistant Users $4.99 a Month After December 15." (DigitalCitizen 제목)

제목 자체가 이미 논조를 담고 있다 — "요금을 매긴다(charge)"는 동사 선택은 중립적 "유료 플랜 출시"보다 사용자 쪽 프레이밍에 가깝다.

## 댓글

hada 댓글 수 확인 불가(news.hada.io 세션 차단). HN/Lobsters 큐레이션 여부도 확인 못 함. **n=1 매체 아님**: DigitalCitizen·NeoTeo·GadgetHacks·AndroidAuthority 등 복수 독립 매체가 같은 숫자(4.99달러/10만 호출/10개 앱)를 보도해 핵심 수치의 신뢰도는 괜찮다. 다만 **"9개국이 정확히 어디인지"는 교차확인하지 못했고**, 삼성/SmartThings 1차 공지 원문을 읽지 못해 **공식 발표가 쓴 정당화 논리(왜 유료화하는지)는 이 노트에 없다** — 전부 2차 매체의 요약과 반응뿐이다.

## 내 생각 · 적용점

1. **"무료 API"는 약속이 아니라 유예다.** SmartThings 클라우드 API는 수년간 무료로 서드파티 생태계(Home Assistant 등)를 키웠고, 그 생태계가 자리 잡은 뒤에 유료화 공지 한 번으로 끊겼다. [[2026-08-19-google-hotel-ads-third-party-rates-sunset]]과 정확히 같은 패턴 — Google도 몇 년간 무료로 제공하던 "서드파티 요금 조달" 기능을 종료 공지 한 번으로 끝냈다. **벤더가 무료로 열어둔 API/기능은 언제든 유료화 또는 종료될 수 있다는 전제로 설계해야 한다**는 원칙이 두 사례에서 반복 확인된다.
2. **지역 차등이 사용자를 가장 세게 때린다.** 가격 자체(4.99달러)보다, "돈을 낼 방법 자체가 없는 국가에서는 그냥 끊긴다"는 쪽이 더 가혹한 설계다. 글로벌 서비스를 설계할 때 지역별 과금 플랜 출시 타이밍 차이가 그 자체로 차별적 영향을 만든다는 걸 보여주는 사례.
3. **쿼터 소진 시 "하드 컷오프"는 UX 재앙이다.** 월 한도를 다 쓰면 그 달 내내 통신이 막히는 설계는, 스마트홈처럼 사용자가 매일 의존하는 영역에서 특히 체감이 크다. API 과금 모델을 설계할 때 "한도 초과 시 degrade(느려짐)"와 "한도 초과 시 hard cutoff(완전 차단)"는 완전히 다른 사용자 경험이라는 걸 비교 사례로 남겨둔다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 직접적 도메인 일치는 아니지만 원칙이 전이된다: 온다가 연동하는 서드파티 OTA/채널매니저/PMS API 중에도 "지금은 무료거나 저렴하지만 벤더 정책 한 번으로 유료화되거나 쿼터가 생길 수 있는" 의존 관계가 있을 수 있다. [[2026-08-19-google-hotel-ads-third-party-rates-sunset]]이 이미 Google Hotel Ads 사례로 같은 교훈을 남겼고, [[2026-12-24-claude-5-6-structured-outputs-schema-billing]]은 AI 벤더(Anthropic)조차 API 과금 정책을 조용히 바꿀 수 있다는 걸 보여준다. 세 사례를 묶으면: **플랫폼 성격의 벤더 API일수록 "현재 무료/저가"를 계약이 아니라 현재 상태로만 취급하고, 핵심 연동일수록 대체 경로(직접 피드, 로컬 제어, 다른 벤더)를 사전에 확인해두는 것**이 공통 원칙이다. 신규 PMS/CRS 벤더 선정 시 "이 API가 유료화되거나 쿼터가 생기면 우리 쪽 대안이 있는가"를 체크리스트 항목으로 넣을 만하다.

## 연관 자료

- [[2026-08-19-google-hotel-ads-third-party-rates-sunset]] — 같은 패턴(무료로 열어둔 벤더 API/기능을 공지 한 번으로 종료)의 호스피탈리티 도메인 선례. 온다 입장에서는 이 노트가 더 직접적인 참고 사례.
- [[2026-12-24-claude-5-6-structured-outputs-schema-billing]] — "벤더 문서의 완곡한 표현 뒤에 실제 과금/정책 변화가 숨어 있다"는 점에서 거울상. 이쪽은 AI API, SmartThings 쪽은 스마트홈 API로 도메인은 다르지만 같은 경계 원칙.

## 한 달 뒤 회고

2027-01-26 즈음: (1) SmartThings가 유예기간을 더 연장했는지, 가입 가능국이 늘었는지 확인. (2) Home Assistant 커뮤니티에서 로컬 전용(클라우드 미경유) 대안이 얼마나 자리 잡았는지. (3) 이 사례를 계기로 온다 내부에서 서드파티 API 의존도 점검을 실제로 했는지 — 안 했다면 "읽기만 하고 넘긴" 사례로 기록.

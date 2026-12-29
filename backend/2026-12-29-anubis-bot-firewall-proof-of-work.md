---
title: "Anubis, 애니메이션 소녀 캐릭터로 알려진 작업증명 봇 차단 도구 — 리눅스 커널 저장소에서 하루 요청의 3분의 2를 걸러낸다(GitHub 직접 확인)"
source_title: "TecharoHQ/anubis"
source_url: "https://github.com/TecharoHQ/anubis"
source_name: "GitHub (TecharoHQ/anubis), GeekNews(id=39841) 경유"
referrer_url: "https://news.hada.io/topic?id=39841"
published_at: "확인 불가"
summarized_at: "2026-12-29"
category: "backend"
tags: ["anubis", "proof-of-work", "anti-bot", "web-ai-firewall", "open-source", "github-direct-confirmed"]
---

# Anubis, 애니메이션 소녀 캐릭터로 알려진 작업증명 봇 차단 도구 — 리눅스 커널 저장소에서 하루 요청의 3분의 2를 걸러낸다

> 출처: [TecharoHQ/anubis](https://github.com/TecharoHQ/anubis) (GitHub, 직접 확인) · GeekNews 경유(news.hada.io/topic?id=39841) · 정리일 2026-12-29

## 한 줄 요약

**Anubis는 "연결의 영혼의 무게를 잰다"는 설명처럼 브라우저가 직접 연산 퍼즐(작업증명)을 풀게 해, 일반 방문자는 몇 초면 통과하지만 대규모 크롤러에는 상당한 연산 비용을 지우는 오픈소스 봇 차단 유틸리티다 — 리눅스 커널 저장소 운영 사례에서는 하루 약 610만 건 요청 중 약 400만 건을 차단했다.**

## 핵심 포인트

- GitHub README는 "weighs the soul of your connection"이라는 표현으로 하나 이상의 챌린지를 통해 연결을 검증한다고 설명한다 — Slack 발췌가 말하는 ***비트코인에도 쓰이는 작업증명(PoW)*** 메커니즘의 구체 구현 방식(어떤 챌린지인지)은 이번 GitHub README 확인 범위에서는 명시되지 않았다.
- 사이트 운영자가 직접 설치·배포하고, 퍼즐 난이도를 조절할 수 있다. 봇 정책 정의(bot policy definitions)로 특정 봇을 명시적으로 허용 목록에 올릴 수 있어, 외부 CAPTCHA 서비스 의존 없이 운영 가능하다.
- README는 스스로를 ***"a bit of a nuclear response"***라고 표현한다 — 작은 스크래퍼뿐 아니라 Internet Archive 같은 유용한 봇도 함께 막힐 수 있어, 대부분의 경우 먼저 Cloudflare로 원본 서버를 보호하는 걸 우선 고려하라고 안내한다.
- 리눅스 커널 메일링 리스트 저장소 운영 사례(Slack 발췌): 하루 약 610만 건 요청 중 약 400만 건이 차단됐다 — 전체 트래픽의 약 65%.
- GitHub 직접 확인 기준 스타 약 25.3k, 포크 877, 워처 96, MIT 라이선스.

## 인상 깊은 문장

> "weighs the soul of your connection" (GitHub README, 직접 확인)
>
> "a bit of a nuclear response" (GitHub README, 직접 확인 — Internet Archive 등 유용한 봇도 함께 차단될 수 있다는 자체 경고)

## 댓글

GitHub README를 직접 열람해 프로젝트 개요·스타 수·라이선스는 1차 소스로 확인했다. 다만 `news.hada.io`는 egress 차단으로 hada 댓글·HN/Lobsters 반응은 확인 불가. "비트코인에도 쓰이는 작업증명" 같은 메커니즘 세부와 "리눅스 커널 저장소 하루 610만/400만 건" 수치는 GitHub README 확인 범위에서 직접 재확인하지 못해 Slack 발췌에 의존했다 — 두 수치의 출처(공식 블로그 포스트인지 커뮤니티 보고인지)도 특정하지 못한다.

## 내 생각 · 적용점

이 가든은 2026-09-08에 이미 [[2026-09-08-anubis-webassembly-proof-of-work-year]]로 Anubis의 WebAssembly 작업증명 도입기를 다룬 적이 있다 — 그때는 "구현은 며칠, 구형 브라우저 호환이 1년" 걸렸다는 개발 과정에 집중했다면, 이번 자료는 ***실제 운영 효과(리눅스 커널 저장소에서 트래픽의 3분의 2 차단)***라는 성과 지표를 보여준다는 점에서 앞선 노트의 자연스러운 후속이다. "nuclear response"라는 자기 평가는 솔직하다 — 효과가 크다고 공짜는 아니고, 유용한 봇까지 함께 막힐 위험을 운영자가 직접 설계·감수해야 한다는 뜻이다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성이 있다(제한적). CRS/PMS의 공개 예약 페이지나 가격 비교 API가 경쟁사·가격 스크래퍼의 대량 크롤링 대상이 될 수 있는데, Anubis류 PoW 방식은 Cloudflare 같은 상용 서비스에 의존하지 않고 자체 운영할 수 있다는 선택지를 제공한다. 다만 README 스스로가 경고하듯 "일반적인 선택지로는 과한 대응"이라, 실제 봇 트래픽으로 인한 비용·장애가 확인된 뒤에 검토할 사안이다.

## 연관 자료

- [[2026-09-08-anubis-webassembly-proof-of-work-year]] — 같은 프로젝트의 WebAssembly 작업증명 도입 과정(개발 비하인드), 이번 노트는 그 결과물의 실제 운영 효과.

## 한 달 뒤 회고

2027-01-29 즈음: 작업증명 챌린지의 구체 구현(해시 알고리즘, 난이도 조정 방식)과 리눅스 커널 저장소 수치의 1차 출처를 추가로 확인할 수 있는지 점검한다.

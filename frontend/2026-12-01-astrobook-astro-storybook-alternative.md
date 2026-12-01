---
title: "Astrobook (GeekNews) — 프레임워크 7종을 한 카탈로그에 담는, 가벼운 Storybook 대안"
source_title: "Astrobook"
source_url: "https://news.hada.io/topic?id=38159"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38159"
published_at: "2026-12-01"
summarized_at: "2026-12-01"
category: "frontend"
tags: ["storybook", "컴포넌트카탈로그", "astro", "디자인시스템", "출처한계"]
---

# Astrobook — Astro 기반의 가벼운 Storybook 대안

> 출처: [Astrobook](https://news.hada.io/topic?id=38159) (GeekNews) · 정리일 2026-12-01

## 한 줄 요약

**버튼·입력창 같은 UI 컴포넌트를 앱 전체에서 분리해 `.stories.*` 파일만으로 카탈로그화하는 도구로, React·Vue·Svelte·Solid·Preact·Lit·Astro 7개 프레임워크의 컴포넌트를 한 사이드바에서 함께 확인할 수 있다는 점이 Storybook과의 가장 큰 차이다.**

## 출처 한계 — 먼저 밝힘

이 세션에서 `news.hada.io` WebFetch가 전부 ENOTFOUND로 막혀 원문에 직접 접속하지 못했다. Slack이 전달한 발췌도 다섯 번째 불릿 중간("decorators로 배경이나…")에서 끊겨 있어, Component Story Format 3 지원 범위의 나머지 설명과 실제 제작자·GitHub 저장소, hada 댓글 수는 확인하지 못했다. 아래 내용은 전부 이 끊긴 Slack 발췌에 근거한다.

## 핵심 포인트

- 버튼, 입력창 같은 UI 컴포넌트를 ***앱 전체와 분리***해 브라우저에서 독립적으로 확인하는 도구다.
- 컴포넌트의 상태나 설정을 예제로 만들어 모아보는 것이 가능하다.
- ***React, Vue, Svelte, Solid, Preact, Lit, Astro*** 컴포넌트를 한 카탈로그에 담을 수 있다 — Storybook 생태계 대부분을 단일 프레임워크(Astro) 위에서 흡수하려는 설계로 보인다.
- `.stories.*` 파일을 ***자동으로 찾아 사이드바에 표시***한다. 버튼 하나에 기본형·보조형을 정의해두면 각각의 렌더링을 바로 비교할 수 있다.
- Storybook의 Component Story Format 3 일부를 지원해, `args`로 예제에 전달할 props를 정의하고 `decorators`로 배경 등을 감쌀 수 있다(여기서 Slack 발췌 끊김).

## 인상 깊은 문장

원문 미확보로 생략한다. Slack 발췌는 기능 나열형 불릿이라 그대로 인용할 "문장"이 없다.

## 댓글

hada 댓글 수·HN/Lobsters 등 타 사이트 큐레이션 여부 모두 확인하지 못했다(WebFetch 차단).

## 내 생각 · 적용점

Storybook은 설정·플러그인 오버헤드가 크다는 평가를 받아온 도구인데, Astrobook처럼 "여러 프레임워크를 한 바구니에" 담으려는 시도는 [[2026-11-30-ui-pattern-atlas]]가 보여준 "패턴을 설명하는 대신 보여주는" 접근과 같은 축에 있다 — 둘 다 컴포넌트/패턴을 언어로 설명하는 비용을 줄이려는 시도다. 다만 Astrobook은 Astro 특화 도구라 실제로 "가볍다"는 주장이 7개 프레임워크를 동시에 지원하면서도 유지될지는 원문 없이는 판단하기 어렵다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. 온다의 PMS/CRS 프론트엔드가 다중 프레임워크 혼용 상태라면 참고할 수 있지만, 현재 스택이 그렇지 않다면 "한 카탈로그에 여러 프레임워크" 자체는 당장 필요한 요구가 아니다. 다만 어드민 콘솔의 컴포넌트를 `.stories.*` 형태로 사이드바에 자동 노출하는 아이디어는, 신규 입사자나 에이전트가 "이 버튼의 변형이 뭐가 있지?"를 매번 코드로 묻지 않고 바로 확인하게 해준다는 점에서 [[2026-11-30-ui-pattern-atlas]]의 CRS 적용점과 동일한 결로 가볍게 참고할 수 있다.

## 연관 자료

- [[2026-11-30-ui-pattern-atlas]] — 패턴을 설명 대신 "보여주는" 개인 제작 UI 사전이라는 점에서 같은 문제의식.
- [[2026-11-22-vercel-ui-sdk-headless-components]] — 헤드리스 컴포넌트로 프레임워크 종속을 줄이려는 다른 접근.

## 한 달 뒤 회고

2027-01 즈음, Astrobook이 실제로 Storybook 대비 설정 비용이 적은지, GitHub 스타·이슈로 채택 속도를 확인한다.

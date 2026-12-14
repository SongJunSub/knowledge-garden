---
title: "Chrome·Edge, Web Install API를 158부터 기본 활성화(Edge 공식 블로그 확인) — 선언적 `<install>` 요소는 158 안정화 여부가 1차 소스로 확인되지 않는다"
source_title: "Making the web a better place to discover and install apps"
source_url: "https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/"
source_name: "Microsoft Edge Dev Blog (WebSearch 교차확인, WebFetch 접속 불가)"
referrer_url: "https://news.hada.io/topic?id=38900"
published_at: "2026-12-10"
summarized_at: "2026-12-14"
category: "frontend"
tags: ["web-install-api", "pwa", "chrome", "edge", "html-install-element", "cross-origin-install"]
---

# Chrome·Edge, Web Install API를 158부터 기본 활성화

> 출처: [Making the web a better place to discover and install apps](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) (Microsoft Edge Dev Blog, WebSearch 교차확인) · [GeekNews](https://news.hada.io/topic?id=38900) 경유 · 정리일 2026-12-14

## 한 줄 요약

**Chrome과 Edge 158부터 `navigator.install()` 기반 Web Install API가 기본 활성화되어, 사이트가 자체 설치 버튼을 노출하고 같은 출처는 물론 ***다른 출처의 웹 앱 설치***까지 트리거할 수 있게 됐다 — 다만 Slack 발췌가 강조한 선언적 HTML `<install>` 요소 자체가 158에서 안정화됐다는 1차 소스는 이번 조사에서 확인하지 못했다.**

## 핵심 포인트

- **Web Install API 기본 활성화** — Microsoft와 Google이 공동 개발해 Chromium 기반 브라우저(Chrome, Edge 등) 158부터 `navigator.install()`을 기본으로 켰다. Microsoft Edge Dev Blog(2026-12-10)가 이를 공식 발표했다.
- **교차 출처 설치가 핵심 차별점** — 기존 PWA 설치(브라우저 자체 배너)와 달리, ***다른 사이트가 자기 페이지를 벗어나지 않고도 제3자 웹 앱의 설치를 유도***할 수 있다. 앱스토어·추천 사이트가 카탈로그 형태로 여러 웹 앱을 한 번에 소개할 수 있는 구조.
- **브라우저가 설치 절차를 통제** — 사용자 동의 없는 설치는 불가능하며, 설치된 앱은 독립된 창과 아이콘을 받는다. API 자체는 "설치를 요청"할 뿐 강제하지 않는다.
- **선언적 `<install>` 요소는 별개 사양, 안정화 시점 불명확** — Chrome 개발자 블로그(2026-05-12, [install-element-ot](https://developer.chrome.com/blog/install-element-ot))에 따르면 HTML `<install></install>` 한 줄로 버튼을 그려주는 이 요소는 당시 148~153 버전 오리진 트라이얼 단계였다. **Slack 발췌는 이 요소가 "158부터 지원"된다고 압축했지만, 이번 조사에서 `<install>` 요소 자체가 158에서 안정(stable) 상태로 전환됐다는 1차 공식 소스는 찾지 못했다** — GA 발표(12/10)는 명령형 `navigator.install()` API를 중심으로 서술돼 있어, 두 사양(선언적 요소 vs 명령형 API)의 상태를 혼동하지 않는 것이 중요하다.
- **전원 합의는 아니다** — Chromium의 2026-09 "Intent to Ship" 스레드에 따르면 WebKit(Safari)은 사이트 주도 웹 앱 설치 자체에 반대 입장을 밝혔다. Chrome·Edge만의 기능으로 남을 가능성이 있다.

## 인상 깊은 문장

> "Other engines have not committed to these entry points, and WebKit opposes site-initiated web app installation." (Chromium Intent to Ship 스레드 요약, WebSearch 교차확인 재인용)

## 댓글

GeekNews 원문(news.hada.io)은 이 세션에서 **WebFetch ENOTFOUND**로 접속 불가해 hada 댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. Slack 스레드에는 댓글 2개·리액션 1개가 달려 있었으나 본문은 받지 못했다. `developer.chrome.com`, `blogs.windows.com` 모두 이 세션에서 WebFetch가 막혀 WebSearch 스니펫으로만 교차확인했고, Edge 블로그 전문과 Chrome `<install>` 요소 블로그 원문은 직접 열람하지 못했다. 버전 번호(148 vs 158)와 사양 구분(요소 vs API)에 혼선이 있을 수 있어 정확한 적용 전에는 Chrome Platform Status에서 재확인이 필요하다.

## 내 생각 · 적용점

### 핵심 전이 1 — "설치 마찰 감소"는 매번 다른 층위에서 반복되는 주제다

브라우저 벤더가 "설치 버튼 한 줄" 수준까지 마찰을 낮추는 이 흐름은, 결국 네이티브 앱 설치 대비 웹의 약점(발견성·설치 단계)을 좁히려는 시도다. 다만 교차 출처 설치를 하나의 엔진(WebKit)이 거부한다는 사실은, 이런 플랫폼 기능이 "표준"이 되기 전에 **브라우저 점유율이 곧 실질 커버리지**라는 걸 다시 보여준다 — 크로스브라우저 웹 기능을 평가할 때 항상 따라붙는 전제.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**. 온다가 B2B 대시보드(CRS 운영 콘솔)를 PWA로 제공한다면, 교차 출처 설치 기능 자체보다는 "브라우저가 설치를 통제해 신뢰를 준다"는 설계 원칙이 참고가 된다. 다만 호텔 프런트 데스크·운영팀 상당수가 Safari/iOS 환경일 수 있어, WebKit이 빠진 상태에서는 전사 표준 설치 경로로 삼기 어렵다 — Chrome/Edge 데스크톱 운영 환경에 한정된 보조 수단으로 접근하는 편이 현실적이다.

## 연관 자료

*(이 레포에서 PWA 설치·웹 앱 배포 마찰을 직접 다룬 선행 노트를 찾지 못해, 억지로 연결하지 않고 비워둔다.)*

## 한 달 뒤 회고

*(2027-01-14 즈음 — `<install>` HTML 요소가 158 또는 그 이후 버전에서 실제로 안정화됐는지, WebKit의 반대 입장이 바뀌었는지 Chrome Platform Status에서 재확인.)*

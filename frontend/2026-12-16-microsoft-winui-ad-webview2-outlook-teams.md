---
title: "Apple 앱으로 WinUI를 홍보한 Microsoft, 정작 Outlook과 Teams는 웹 기반 (Windows Latest) — 네이티브 전환 메시지와 자사 제품 선택이 정면으로 어긋난다"
source_title: "Microsoft says Windows runs on WinUI and shows off Apple's native apps, but its own Outlook, Teams, and Weather apps are still web-based"
source_url: "https://windowslatest.com/2026/12/14/microsoft-says-windows-runs-on-winui-and-shows-off-apples-native-apps-but-its-own-outlook-teams-and-weather-apps-are-still-web-based"
source_name: "Windows Latest"
referrer_url: "https://news.hada.io/topic?id=39039"
published_at: "2026-12-14"
summarized_at: "2026-12-16"
category: "frontend"
tags: ["winui", "webview2", "electron", "desktop-app", "memory-bloat", "microsoft"]
---

# Apple 앱으로 WinUI를 홍보한 Microsoft, 정작 Outlook과 Teams는 웹 기반

> 출처: [Microsoft says Windows runs on WinUI...](https://windowslatest.com/2026/12/14/microsoft-says-windows-runs-on-winui-and-shows-off-apples-native-apps-but-its-own-outlook-teams-and-weather-apps-are-still-web-based) (Windows Latest) · 정리일 2026-12-16
> **출처 한계**: WebSearch로 Windows Latest 원문은 확인했으나, 기사 내 메모리 수치는 Windows Latest가 여러 시점(2025년 11월~2026년 11월)에 자체 작업 관리자로 측정한 비공식 벤치마크이고, PCGH는 이 수치가 2진 단위를 10진 라벨로 표기한 것이라 지적한다. "Apple 광고"라는 프레이밍도 기사 자체의 해석이며 영상은 Microsoft의 WinUI 홍보물이다.

## 한 줄 요약

**Microsoft의 WinUI 홍보 영상이 자사 네이티브 앱 대신 Apple Music·Apple TV·iCloud 같은 Apple의 WinUI 기반 앱을 전면에 내세웠는데, 정작 Microsoft 자신의 Outlook·Teams·Weather·Clipchamp·OneDrive는 여전히 WebView2(웹 기술) 기반이라 새 Outlook 유휴 메모리(490~636MB)가 구 Outlook Classic(117~148MB)의 3~4배에 달한다.**

## 핵심 포인트

- **홍보 영상의 모순** — Microsoft Windows Developer 팀이 올린 92초 분량 "Modern Apps Are Built with WinUI" 영상은 ***Apple Music, Apple TV, iCloud for Windows*** 를 핵심 사례로 보여줬고, 자사 앱으로는 Paint·Photos·Notepad·새 검색 정도만 등장시켰다.
- **정작 자사 주력 앱은 웹 기반** — Outlook, Teams는 ***WebView2*** 기반이며, Clipchamp와 OneDrive도 웹 기술에 의존한다. WinUI를 "현대적 앱의 표준"으로 내세우면서 정작 가장 많이 쓰이는 자사 생산성 앱은 그 기준을 따르지 않는다.
- **메모리 격차가 구체적** — Windows Latest 측정 기준 새 Outlook 유휴 메모리는 ***490~636MB*** 로 Outlook Classic(117~148MB)의 3~4배. Weather 앱의 WebView2 빌드는 8월 보고서 기준 ***1.2GB 이상*** 을 썼고(macOS Weather는 246.7MB), 채팅 스크롤 시 과거 네이티브 UWP 클라이언트(~250MiB) 대비 현재 WebView2 버전은 ***~1.2GiB*** 를 요구했다.
- **Microsoft의 해명과 대응** — WinUI 자체에도 버그가 있었다고 인정했다 — 앱이 비주얼 스테이트 스토리보드를 반복 생성하거나 정적/테마 리소스를 반복 해석할 때 메모리가 계속 늘어나는 문제이며, 이 수정은 Windows App SDK 업데이트로 배포된다고 밝혔다.

## 인상 깊은 문장

> "Microsoft's own apps: Windows Latest notes that Microsoft's most important apps still use WebView2. The new Outlook and Teams use web technologies." (원문 요지)
> 네이티브 전환을 홍보하는 회사가 자사 핵심 생산성 제품에는 그 기준을 적용하지 않는다는 점을, 기사는 담담하게 사실 나열만으로 드러낸다.

## 댓글

**GeekNews hada 댓글 수·HN/Lobsters 큐레이션 여부는 확인하지 못했다.** 기사 자체의 메모리 수치는 Windows Latest의 자체 측정이고 측정 시점이 여러 달에 걸쳐 있어 동일 조건 비교가 아닐 가능성이 있다 — 이 노트에서도 "비공식 벤치마크"라는 한계를 그대로 유지한다. "Apple 광고"라는 자극적 프레이밍에 낚이지 않고, 핵심은 "네이티브 전환 메시지와 실제 제품 선택의 불일치"라는 사실관계임을 분리해서 본다.

## 내 생각 · 적용점

- **[[2026-11-06-discord-electron-to-rust-rewrite]]** — Discord가 Electron(웹 기술 기반 데스크톱 프레임워크)의 메모리 부담 때문에 네이티브 전환을 모색했던 사례와 같은 축. Discord는 자발적 전환 시도였다면, 이 글의 Microsoft는 "네이티브를 홍보하면서 자사는 웹 기반을 유지"하는 더 모순적인 위치에 있다.
- **[[2026-11-08-discord-rust-gpui-rewrite-update]]** — 웹 기술 기반 데스크톱 앱에서 네이티브(Rust/GPUI)로 전환하려는 또 다른 실제 진행 사례. 이 글과 묶어보면 "왜 다들 웹 기반 데스크톱 앱에서 못 벗어나는가"(개발 생산성·크로스플랫폼 재사용 vs 메모리/성능)라는 트레이드오프가 거의 모든 대형 데스크톱 앱에서 반복되고 있다는 게 보인다.
- **핵심 전이**: "네이티브가 낫다"는 당위와 "그런데도 다들 웹 기술을 쓴다"는 현실 사이의 간극은 결국 **크로스플랫폼 유지보수 비용**이 메모리 비용보다 조직에 더 크게 느껴진다는 뜻이다. 이 글은 그 간극을 Microsoft 자신의 모순적 홍보로 가장 노골적으로 보여준 사례다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 다만 전이 가능한 원칙은 있다 — 온다가 내부 운영 도구(백오피스, 프런트데스크 단말 등)를 데스크톱 앱으로 만들 때 "크로스플랫폼 웹 기술(Electron/WebView 계열) vs 네이티브"를 고를 상황이 생기면, 이 글의 교훈대로 **메모리/성능 요구가 낮은 저사양 프런트데스크 단말 환경에서는 웹 기반 선택이 체감 성능 저하로 직결**될 수 있다는 점을 미리 감안해야 한다.

## 연관 자료

- [[2026-11-06-discord-electron-to-rust-rewrite]] — 같은 축(웹 기반 데스크톱 앱의 메모리 부담)의 선행 사례.
- [[2026-11-08-discord-rust-gpui-rewrite-update]] — 네이티브 전환이 실제로 진행 중인 사례.

## 한 달 뒤 회고

- 2026-01-16 즈음: Windows App SDK 업데이트로 WinUI 메모리 버그가 실제 수정됐는지, Outlook/Teams가 WebView2에서 벗어날 로드맵이 발표됐는지 확인.

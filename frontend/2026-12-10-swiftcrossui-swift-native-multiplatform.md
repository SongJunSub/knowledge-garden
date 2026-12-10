---
title: "SwiftCrossUI, SwiftUI 스타일로 여러 플랫폼의 네이티브 앱을 만드는 Swift 프레임워크(GeekNews 경유, GitHub·WebSearch 교차확인) — API가 아니라 ***패턴***만 빌려 플랫폼마다 다시 그린다"
source_title: "swift-cross-ui"
source_url: "https://github.com/stackotter/swift-cross-ui"
source_name: "GeekNews 경유, GitHub·WebSearch 교차확인"
referrer_url: "https://news.hada.io/topic?id=38698"
published_at: "2026-12-10"
summarized_at: "2026-12-10"
category: "frontend"
tags: ["swift", "cross-platform", "native-ui", "swiftui", "desktop"]
---
# SwiftCrossUI, SwiftUI 스타일로 여러 플랫폼의 네이티브 앱을 만드는 Swift 프레임워크(GeekNews 경유, GitHub·WebSearch 교차확인) — API가 아니라 ***패턴***만 빌려 플랫폼마다 다시 그린다

> 출처: [swift-cross-ui](https://github.com/stackotter/swift-cross-ui) (GitHub, GeekNews 경유) · 정리일 2026-12-10

## 한 줄 요약

**SwiftCrossUI는 Swift 코드를 한 번만 작성해 macOS·Linux·Windows·iOS·Android·tvOS에서 네이티브로 실행하는 UI 프레임워크다. SwiftUI와 똑같은 API를 제공하는 대체재가 아니라, 핵심 패턴만 빌려와 플랫폼마다 그 플랫폼의 진짜 네이티브 툴킷(AppKit, WinUI 3, GTK 4, UIKit 등)으로 다시 그린다는 점이 설계의 핵심이다.**

## 핵심 포인트

- **멀티 플랫폼 렌더링** — 같은 Swift UI 코드를 macOS에서는 ***AppKit***, Windows에서는 ***WinUI 3***, Linux에서는 ***GTK 4***로 렌더링한다. iOS·tvOS는 UIKit, Android는 Android Views를 쓰며, Android 지원은 아직 작업 중(coming soon)인 것으로 확인된다.
- **SwiftUI와의 관계** — 핵심 패턴(선언형 UI, 상태 기반 뷰 갱신)은 SwiftUI와 같지만, API를 그대로 복제한 ***대체재가 아니며*** 모든 SwiftUI API를 지원하지도 않는다. 더 단순하게 설계하는 걸 목표로 한다.
- **실제 존재와 규모** — GitHub(stackotter/swift-cross-ui, 현재는 moreSwift 조직으로 이전)에서 ***약 1.7k 스타, MIT 라이선스***로 확인되는 실재 프로젝트다. 전용 빌드·배포 도구인 Swift Bundler로 예제를 실행한다.
- **예제로 보여준 차이** — 음악 플레이어 예제에서 같은 코드로 만든 재생 목록과 분할 화면이 운영체제마다 ***그 OS의 룩앤필대로*** 다르게 렌더링된다는 점을 보여준다(Slack 발췌 기준, 뒷부분 truncate됨).

## 인상 깊은 문장

> "SwiftCrossUI는 UI를 한 번 작성해 macOS, Linux, Windows, iOS, Android, tvOS에서 실행할 수 있는 Swift 기반 네이티브 앱 프레임워크임. SwiftUI와 같은 핵심 패턴을 사용하지만 그대로 교체할 수 있는 대체재는 아니며, 모든 SwiftUI API를 지원하지는 않음." — Slack 발췌(GeekNews 요약)

## 댓글

**원문(news.hada.io) 접속은 실패, GitHub·WebSearch로 프로젝트 실체는 확인됨.** news.hada.io는 WebFetch로 ENOTFOUND였다. 다만 WebSearch로 실제 GitHub 저장소(원래 stackotter 개인 계정, 현재 moreSwift 조직으로 이전)를 찾아 스타 수(~1.7k)·라이선스(MIT)·빌드 도구(Swift Bundler)·FOSDEM 발표 자료까지 교차확인했다 — 지난 배치들에서 반복됐던 "제품 실체 자체를 못 찾는" 패턴([[2026-12-08-cohere-transcribe-2-nano]], [[2026-12-09-nano-banana-3-layered-image-editing]])과 달리 이번엔 1차 소스(GitHub 저장소)에 바로 도달했다. 다만 GeekNews 원문의 정확한 문구, GN 댓글 수, HN/Lobsters 큐레이션 여부는 확인하지 못했고, Slack 발췌 마지막 줄도 "…"으로 끊겨 있었다.

## 내 생각 · 적용점

### 핵심 전이 1 — Shopify의 "크로스플랫폼 포기"와 정반대 방향 베팅

[[2026-09-11-shopify-react-native-return]]은 "코딩 에이전트가 iOS/Android를 각각 네이티브로 만드는 비용을 낮췄다"는 전제로 React Native(크로스플랫폼)에서 Swift·Kotlin(완전 네이티브)으로 되돌아간 사례였다. SwiftCrossUI는 **정반대 방향**이다 — 코드는 한 번만 쓰고 플랫폼마다 네이티브 툴킷으로 "다시 그려서" 네이티브 성능과 크로스플랫폼 생산성을 동시에 노린다. 같은 문제(네이티브냐 크로스플랫폼이냐)에 대한 두 개의 서로 다른 베팅이 같은 가든에 나란히 쌓인 셈이다.

### 핵심 전이 2 — "API 복제"가 아니라 "패턴만 차용"하는 설계가 반복된다

SwiftCrossUI는 SwiftUI의 API를 그대로 베끼지 않고 핵심 패턴만 가져온다. 이건 라이브러리 설계에서 ***완전한 호환성보다 단순성을 우선***하는 선택이며, 완전 호환을 약속하지 않음으로써 유지보수 부담을 낮추는 전략으로 읽을 수 있다 — 프레임워크를 처음부터 다시 설계할 때 "원본과 100% 호환"을 포기하는 게 오히려 생존 전략이 될 수 있다는 참고 사례다.

## 호스피탈리티 / CRS 적용 포인트

멀다 — CRS/PMS는 대부분 웹·모바일 앱으로 서비스되고, 데스크톱 네이티브 앱 프레임워크 선택은 직접 접점이 없다. 다만 "크로스플랫폼 코드 공유와 네이티브 성능을 동시에 노리는 설계"라는 일반 원칙은, 프런트데스크용 태블릿 앱(iOS·Android 동시 지원)을 설계할 때 네이티브 UI 프레임워크 선택 기준으로만 참고할 수 있다.

## 연관 자료

- [[2026-09-11-shopify-react-native-return]] — 정반대 방향 베팅(크로스플랫폼 포기 → 완전 네이티브)
- [[2026-12-08-cohere-transcribe-2-nano]] — 제품 실체 확인이 어려운 GeekNews 신제품 소식의 반복 패턴(이번엔 예외적으로 1차 소스 확인됨)

## 한 달 뒤 회고

*(2027-01-09 즈음 — Android 지원이 정식 출시됐는지, 음악 플레이어 외 더 복잡한 실제 앱 사례가 나왔는지 추적.)*

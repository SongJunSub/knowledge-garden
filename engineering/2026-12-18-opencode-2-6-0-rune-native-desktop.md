---
title: "OpenCode 2.6.0, Electron 대신 Rune으로 네이티브 데스크톱과 웹 UI 구현 (OpenCode, WebSearch 교차확인) - Chromium을 걷어내자 메모리는 CPU 40MB까지 내려갔지만 내장 브라우저를 켜면 도로 커진다"
source_title: "OpenCode 2.6.0, Electron 대신 Rune으로 네이티브 데스크톱과 웹 UI 구현"
source_url: "https://news.hada.io/topic?id=39184"
source_name: "GeekNews (OpenCode 공식 발표 보도)"
referrer_url: "https://news.hada.io/topic?id=39184"
published_at: "2026-11-28"
summarized_at: "2026-12-18"
category: "engineering"
tags: ["opencode", "rust", "electron-migration", "rune", "desktop-app", "memory-footprint"]
---

# OpenCode 2.6.0, Electron 대신 Rune으로 네이티브 데스크톱과 웹 UI 구현 (WebSearch 교차확인)

> 출처: [OpenCode 2.6.0, Electron 대신 Rune으로 네이티브 데스크톱과 웹 UI 구현](https://news.hada.io/topic?id=39184) (GeekNews 경유) · 정리일 2026-12-18

## 한 줄 요약

**OpenCode가 데스크톱 앱을 Electron·SolidJS에서 Rust·자체 Rune GUI 프레임워크로 다시 구현해, 앱을 띄울 때 더 이상 Chromium을 실행하지 않는다. 속도는 최대 100배, 설치 용량은 최대 40% 줄었다고 주장하지만, 이는 OpenCode 자체 측정치이지 제3자 검증은 아니다 - 그리고 내장 브라우저 기능을 켜면 결국 134~186MB짜리 브라우저 엔진을 다시 내려받는다는 단서가 붙는다.**

## 핵심 포인트

- OpenCode가 Electron+SolidJS 기반 데스크톱 UI를 Rust 기반 자체 GUI 프레임워크 ***Rune***으로 재구현해, 앱 시작 시 Chromium을 실행하지 않는다.
- OpenCode 측 주장으로 속도는 기존 Electron 버전보다 최대 ***100배***, 설치 파일 크기는 최대 ***40%*** 감소했다(WebSearch로 확인한 outlets도 "회사 측 자체 주장"이라고 못 박는다).
- Windows 작업 관리자 측정 기준 메모리 사용량은 ***CPU 메모리 최저 40MB, GPU 메모리 최저 90MB***로 보고된다.
- 다만 ***내장 브라우저 기능을 켜 두면*** 앱 실행 직후 약 ***134~186MB의 브라우저 엔진***을 백그라운드에서 별도로 내려받는다 - Electron을 걷어낸 자리에 선택적으로 브라우저 엔진이 되돌아오는 구조다.
- v2.5.1에서는 자동 마이그레이션되며, Windows·macOS·Linux에서 각각 DirectX 12·Metal·Vulkan을 통해 네이티브로 동작하고 WebGPU로 브라우저 타깃도 지원한다(WebSearch 교차확인).

## 인상 깊은 문장

> "10x에서 100x까지 더 빠르고 가볍다"는 OpenCode 측 주장이며, 독립적인 벤치마크로 검증된 수치는 아니라고 WebSearch로 찾은 2차 보도(alphasignal.ai 등)가 명시한다.

## 댓글

GeekNews 댓글 수는 `news.hada.io` 차단으로 미확인. **출처 한계**: WebSearch로 "OpenCode Rune" 관련 영문 보도를 여러 건 찾아 핵심 사실(Electron/SolidJS → Rust/Rune 전환, Chromium 미실행, 네이티브 GPU API 사용)은 교차확인했지만, "2.6.0"이라는 정확한 버전 번호는 찾지 못했다 - WebSearch 결과는 2026년 11월 28일 공개된 "초기 dev 빌드"로만 표기한다. CPU 40MB/GPU 90MB, 브라우저 엔진 134~186MB 같은 구체적 수치는 Slack TechArticles 봇의 1차 요약에만 있고 독립 검증은 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 - "Electron을 걷어냈다"는 메시지와 "결국 브라우저 엔진이 돌아온다"는 현실이 공존한다

같은 가든의 기존 노트 [[2026-12-16-microsoft-winui-ad-webview2-outlook-teams]]는 Microsoft가 WinUI 네이티브 전환을 광고하면서도 정작 Outlook·Teams는 WebView2(웹 기반)로 남겨뒀다는 모순을 다뤘다. OpenCode는 반대 방향에서 비슷한 긴장을 보여준다 - ***메인 UI는 완전히 네이티브로 옮겼지만, 내장 브라우저라는 선택 기능 하나가 다시 수백 MB의 브라우저 엔진을 불러온다.*** 네이티브 전환은 전부 아니면 전무가 아니라, 어떤 기능을 켜느냐에 따라 부분적으로만 성립한다는 걸 두 사례가 양쪽에서 보여준다.

### 핵심 전이 2 - Electron 탈출은 이제 업계 전반의 흐름이다

[[2026-11-08-discord-rust-gpui-rewrite-update]]의 Discord Rust/GPUI 재작성, [[2026-11-16-dbdelve-rust-gpui-database-client]]의 Rust GUI 클라이언트와 같은 계열이다. OpenCode가 "자체 GUI 프레임워크(Rune)"를 새로 만들었다는 점은 기존 Rust GUI 생태계(GPUI, Tauri 등)로는 부족하다고 판단했다는 신호이기도 하다 - ***데스크톱 앱 생태계가 Electron 이후 단일한 대안으로 수렴하지 않고 각자 프레임워크를 만드는 파편화 단계***에 있다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). 프런트데스크·백오피스 단말이 저사양인 경우가 많은 호스피탈리티 업계에서, 데스크톱 운영 도구의 메모리·CPU 사용량은 실제 운영 비용(단말 교체 주기)에 직결된다. "네이티브로 전환했다"는 발표를 그대로 믿기보다, 이 사례처럼 ***실제로 켜는 기능(내장 브라우저 같은)에 따라 리소스 사용량이 달라질 수 있다는 점을 도입 전 벤치마크로 직접 확인***해야 한다는 원칙만 가져간다.

## 연관 자료
- [[2026-12-16-microsoft-winui-ad-webview2-outlook-teams]] - *네이티브 메시지와 실제 선택이 어긋나는 거울상 사례*
- [[2026-11-08-discord-rust-gpui-rewrite-update]] - *Electron 탈출이라는 같은 계열의 다른 사례*
- [[2026-11-16-dbdelve-rust-gpui-database-client]] - *같은 Rust GUI 전환 트렌드*

## 한 달 뒤 회고
*(2027-01-18 즈음 - OpenCode Rune이 정식 버전(2.6.0 등)으로 안정화됐는지, 100배 속도 주장이 제3자 벤치마크로 검증됐는지 점검.)*

---
title: "Tecolot (Miguel de Icaza) — SwiftTerm을 만든 사람이 다시 만든 macOS 네이티브 터미널, Metal 렌더링과 작업별 탭 영속성"
source_title: "Tecolot - macOS 네이티브 터미널"
source_url: "https://news.hada.io/topic?id=38250"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38250"
published_at: "2026-12-03 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-03"
category: "engineering"
tags: ["macos", "terminal", "swiftui", "metal", "developer-tools", "출처한계"]
---
# Tecolot (Miguel de Icaza) — SwiftTerm을 만든 사람이 다시 만든 macOS 네이티브 터미널, Metal 렌더링과 작업별 탭 영속성
> 출처: [Tecolot - macOS 네이티브 터미널](https://news.hada.io/topic?id=38250) (GeekNews 경유) · 정리일 2026-12-03

## 한 줄 요약

**SwiftTerm(Swift용 터미널 에뮬레이션 라이브러리)을 만든 Miguel de Icaza가, 이번엔 그 위에 SwiftUI·AppKit으로 네이티브 UI를 올리고 Metal로 화면을 렌더링하는 macOS 전용 터미널 Tecolot을 내놨다 — 탭·분할 창을 작업 단위로 통째로 저장·복원하는 것이 핵심 차별점이다.**

## 핵심 포인트

- **SwiftTerm을 만든 Miguel de Icaza**가 개발한 오픈소스 macOS 터미널. SwiftUI와 AppKit으로 만든 네이티브 UI에서 ***탭 통합과 터미널 내 이미지 표시***를 지원한다.
- **Metal로 터미널 화면을 렌더링**하고, 출력이 몰릴 때는 화면 갱신을 묶어서 처리한다.
- **탭과 분할 창을 작업별로 묶어 저장**하고, 앱을 다시 열면 배치와 작업 디렉터리를 복원한다. 로컬 셸과 원격 SSH 세션은 앱 창을 닫아도 계속 실행되도록 설정할 수 있다.
- **프로필**별로 셸, 글꼴, 작업 디렉터리, 환경 변수, 창 동작을 설정할 수 있으며, 내장 테마 141개를 제공한다.

## 인상 깊은 문장

원문 미확보로 생략한다. Slack 발췌는 기능 나열 형태라 직접 인용할 문장이 없다.

## 댓글

hada.io 원문 접속이 차단되어 댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. **출처 한계**: `news.hada.io` WebFetch가 ENOTFOUND로 막혀 원문·GitHub 저장소·라이선스·실제 스크린샷을 확인하지 못했다. Slack 발췌는 "…"로 중간에 끊겨 있어, 기존 iTerm2·Ghostty·Warp 대비 구체적 차별점이나 오픈소스 여부는 확인하지 못했다.

## 내 생각 · 적용점

- **전이 1 — 터미널 엔진이 라이브러리로 독립해 여러 네이티브 UI 위에 재사용되는 흐름**: [[2026-11-08-libghostty-1-0-release]]가 Ghostty의 터미널 코어를 독립 C 라이브러리로 뽑아냈고, [[2026-11-02-kwi-kde-terminal-libghostty]]는 그 라이브러리 위에 KDE용 GPU 가속 터미널을 올렸다. Tecolot도 똑같은 패턴이다 — de Icaza 본인이 만든 SwiftTerm(엔진)을 가져와, 이번엔 SwiftUI/AppKit이라는 다른 네이티브 UI 계층을 올렸다. 터미널 에뮬레이션이라는 핵심 로직은 한 번만 짜고, UI 셸만 플랫폼별로 갈아 끼우는 게 지금 터미널 생태계의 기본 설계 방향으로 보인다.
- **전이 2 — 유지보수자의 "의무 없음"과 1인 재구현**: [[2026-07-10-mitchell-hashimoto-interview-ghostty-zig]]에서 미첼 하시모토가 "오픈소스 유지보수자는 사용자에게 의무가 0"이라고 말한 맥락과 대비된다. de Icaza는 자기가 만든 라이브러리 위에 자기가 다시 앱을 쌓는, 생태계 의존이 아니라 자급자족형 재구현 사례다.
- 작업 단위로 탭·분할 창을 통째로 저장·복원하는 기능은 "터미널 세션 = 작업 컨텍스트"라는 관점을 보여준다. 코딩 에이전트 하네스 쪽에서도 세션 복원이 반복 등장하는 주제([[2026-10-02-pi-durable-resumable-agent-harness]])라, 터미널 UX와 에이전트 하네스 UX가 같은 문제(작업 컨텍스트 보존)를 각자 풀고 있다는 느낌이다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. CRS/PMS 운영 쪽에서 macOS 네이티브 터미널 선택이 실질적 영향을 주는 지점은 거의 없다. 다만 "작업 단위로 탭·창 배치를 저장·복원"하는 아이디어는, 운영 담당자가 반복적으로 열어 쓰는 여러 대시보드·콘솔 창을 "업무 프로파일"로 묶어 저장하는 사내 툴 설계에 참고할 만한 원칙 정도로만 가져갈 수 있다.

## 연관 자료

- [[2026-11-08-libghostty-1-0-release]] — 터미널 엔진을 독립 라이브러리로 분리하는 같은 트렌드.
- [[2026-11-02-kwi-kde-terminal-libghostty]] — 분리된 엔진 위에 다른 네이티브 UI를 올린 동일 패턴의 선례.
- [[2026-07-10-mitchell-hashimoto-interview-ghostty-zig]] — 터미널 생태계의 오픈소스 유지보수 철학.

## 한 달 뒤 회고

2027-01-03 즈음, Tecolot이 GitHub에 공개돼 있다면 실제 라이선스·스타 수·libghostty 계열과의 포지셔닝 차이를 원문으로 확인하고 이 노트를 보강한다.

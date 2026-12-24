---
title: "Argus — Rust·GPUI로 만든, 30일 자원 이력을 보여주는 Windows 작업 관리자"
source_title: "Argus (Ray-lea)"
source_url: "https://github.com/Ray-lea/Argus"
source_name: "GitHub (WebFetch 차단, WebSearch 2차 보도로 확인)"
referrer_url: "https://news.hada.io/topic?id=39602"
published_at: "확인 불가"
summarized_at: "2026-12-24"
category: "engineering"
tags: ["rust", "gpui", "windows", "task-manager", "performance", "desktop-tools"]
---

# Argus — Rust·GPUI로 만든, 30일 자원 이력을 보여주는 Windows 작업 관리자

> 출처: [GeekNews 토픽](https://news.hada.io/topic?id=39602) · [GitHub: Ray-lea/Argus](https://github.com/Ray-lea/Argus)(직접 접근 실패) · 정리일 2026-12-24
>
> **출처 한계**: `news.hada.io`와 GitHub 저장소 모두 이 세션에서 직접 WebFetch 실패(전자는 ENOTFOUND, 후자는 검색 결과에 저장소 자체가 노출되지 않음). WebSearch로 besthub.dev 등 2차 보도를 확인했으나 해당 페이지 자체도 WebFetch로는 차단됐다. 또한 WinGet 패키지 설명에서는 "Tauri 2 + SolidJS" 스택이라는 상충 정보가 나와, Rust/GPUI 스택이라는 설명이 다른 버전/빌드를 가리킬 가능성을 배제할 수 없다.

## 한 줄 요약

**Rust로 Windows 네이티브 API를 직접 호출하고 GPUI Kit으로 UI를 구현한 오픈소스 작업 관리자 Argus는, 자원 사용 기록을 기본 30일간 보관하며 특정 시점을 클릭하면 당시 자원을 가장 많이 쓴 프로세스까지 보여주고, 기본 작업 관리자 대비 수십 배 빠른 반응속도를 자체 주장한다.**

## 핵심 포인트

- **30일 자원 이력 + 시점별 드릴다운** — 기본 ***30일간*** 자원 사용 기록을 보관하며, 원하는 기간의 CPU·메모리 사용량을 그래프로 보고 특정 시점을 클릭하면 ***당시 자원을 가장 많이 사용한 프로세스***까지 확인할 수 있다.
- **네이티브 Windows API + GPUI** — Rust로 ***Windows 네이티브 API를 직접 호출***하고 GPUI Kit으로 UI를 구현했으며, `Ctrl+Shift+Esc`로 기본 작업 관리자를 대체해 실행할 수 있다.
- **성능 수치(자체 주장)** — 유휴 상태 PC에서 페이지 전환·정렬에 28~52ms(기본 작업 관리자 127~871ms), 콜드 스타트 739ms(기본 2,970ms)로 ***자체 측정 기준*** 수십 배 빠르다. 독립 벤치마크로 교차확인하지 못했다.
- **창을 닫아도 백그라운드 샘플링 지속** — 2차 보도에 따르면 창을 닫으면 트레이로 최소화되고, 샘플링·이력 기록·규칙은 계속 동작한다.

## 인상 깊은 문장

> "기본 작업 관리자 127~871ms, Argus 28~52ms." (2차 보도에서 인용된 프로젝트 자체 벤치마크, 독립 검증 없음)

## 댓글

**확인 불가.** hada 댓글 수를 대조하지 못했다. **읽을 때 감안**: 성능 수치는 전부 프로젝트 자체 발표치이고, 일부 패키지 배포 채널(WinGet)에는 스택이 다르게 기재돼 있어 — 버전 간 재작성(rewrite)이 있었거나, 설명 자체에 혼선이 있을 가능성이 있다.

## 내 생각 · 적용점

가든에는 이미 GPUI 기반 데스크톱 도구 계열 노트가 여럿 쌓여 있다 — [[2026-11-08-discord-rust-gpui-rewrite-update]](Discord의 GPUI 재작성), [[2026-11-16-dbdelve-rust-gpui-database-client]](DB 클라이언트), [[2026-12-19-quiet-md-rust-gpui-whiteboard-notes]](화이트보드), [[2026-12-11-zed-gpui-standalone-repository]](GPUI 자체가 독립 저장소로 분리). Argus는 이 계열에 "시스템 유틸리티(작업 관리자)"라는 새 카테고리를 추가한다 — Zed 에디터에서 출발한 GPUI가 데이터베이스 클라이언트, 메모 앱을 거쳐 이제 운영체제 기본 도구 영역까지 침투하고 있다는 뜻으로, 하나의 UI 프레임워크가 생태계를 넓혀가는 패턴을 가든에서 계속 추적할 가치가 있다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다(제한적). 다만 "시점을 클릭하면 당시 최다 자원 사용 프로세스를 보여준다"는 드릴다운 UX는, CRS 운영 모니터링 대시보드에서 "특정 시점의 장애/지연이 어떤 예약·배치 작업 때문이었는지" 역추적하는 화면 설계에 참고할 만한 패턴이다.

## 연관 자료

- [[2026-11-08-discord-rust-gpui-rewrite-update]] — 같은 GPUI 프레임워크를 쓴 대규모 데스크톱 앱 재작성
- [[2026-12-11-zed-gpui-standalone-repository]] — GPUI 자체의 생태계 확장(독립 저장소화)
- [[2026-12-19-quiet-md-rust-gpui-whiteboard-notes]] — GPUI 기반 또 다른 틈새 데스크톱 앱

## 한 달 뒤 회고 (2027-01-24)

- Argus의 실제 GitHub star 추이, WinGet 스택 불일치가 해소됐는지, 독립 벤치마크가 나왔는지 확인.

---
title: "Quiet(Quiet.md), 마크다운과 화이트보드를 결합한 가볍고 빠른 로컬 노트 앱 (s1dashu, 공식 확인) — Zed-Discord에 이은 Rust·GPUI 생태계의 네 번째 확장"
source_title: "Quiet - 마크다운과 화이트보드를 결합한 가볍고 빠른 로컬 노트 앱"
source_url: "https://news.hada.io/topic?id=39266"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39266"
published_at: "확인 불가"
summarized_at: "2026-12-19"
category: "frontend"
tags: ["gpui", "rust", "note-app", "local-first", "excalidraw", "claude-code"]
---

# Quiet(Quiet.md), 마크다운과 화이트보드를 결합한 가볍고 빠른 로컬 노트 앱 (s1dashu, 공식 확인)

> 출처: [Quiet - 마크다운과 화이트보드를 결합한 가볍고 빠른 로컬 노트 앱](https://news.hada.io/topic?id=39266) (GeekNews 경유) · 정리일 2026-12-19
>
> **출처 확인**: `news.hada.io` WebFetch는 ENOTFOUND로 막혔지만, WebSearch로 "Quiet.md"(개발자 s1dashu)라는 실제 프로젝트를 확인했다 — Rust·GPUI 기반, Excalidraw 포크 화이트보드, 로컬 파일 저장이라는 핵심 설명이 Slack 발췌와 일치한다. 리치 노트 포맷(Feishu DocxXML)과 베타 상태 여부는 2차 소스(wingetgui, GitHub 미러) 기준이다.

## 한 줄 요약

**Quiet.md는 모든 노트를 로컬 파일로 관리하는 Rust·GPUI 기반 경량 마크다운 노트 앱으로, 문서 중간에 Excalidraw를 포크한 화이트보드를 삽입해 글과 그림을 한 자리에서 편집할 수 있고, Electron·WebView 없이 GPU로 직접 렌더링해 다운로드 크기가 macOS 약 18MB, Windows 약 14MB에 불과하다.**

## 핵심 포인트

- **스택(공식 확인)**: Rust와 GPU 가속 프레임워크 GPUI로 구현, 모든 노트를 로컬 파일로 관리하며 온라인 계정이 필요 없음.
- **크기(발췌, 2차 확인)**: Electron·WebView 없이 GPU로 UI를 직접 렌더링, 다운로드 크기는 macOS 약 18MB, Windows 약 14MB.
- **화이트보드 통합(공식 확인)**: Excalidraw를 포크해 ***노트 중간에 화이트보드를 삽입*** — 도형을 옮겨도 연결된 화살표가 따라오며, 이미지·스티커 메모·자유 그리기 지원. 독립된 `.excalidraw` 파일로도 저장 가능.
- **플랫폼·라이선스(2차 확인)**: macOS·Windows·Linux, MIT 라이선스, 베타 단계.
- **포맷**: 리치 노트는 Feishu(Lark) DocxXML 포맷을 사용한다는 설명(2차 소스).
- **에이전트 연동(2차 확인)**: 명령줄 도구를 함께 제공해 ***Claude Code 같은 에이전트가 노트를 읽고 검색하고 편집***할 수 있으며, 편집은 앱 엔진을 거쳐 매 저장마다 이전 버전을 보존.

## 인상 깊은 문장

> "Excalidraw를 이식해 도형을 옮겨도 연결된 화살표가 따라오며 이미지, 스티커 메모, 자유 그리기 지원" (Slack 봇 발췌, 공식 소개와 일치)

## 댓글

GeekNews 댓글 수는 news.hada.io 차단으로 확인하지 못했다. 핵심 스택·화이트보드 기능은 교차확인됐지만, 리치 포맷(Feishu DocxXML)과 버전 보존 기능은 2차 매체(GitHub 미러, wingetgui)에만 의존해 공식 신뢰도는 중간 수준이다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-11-16-dbdelve-rust-gpui-database-client]]가 예고한 "GPUI 생태계 확장"의 네 번째 사례

[[2026-11-16-dbdelve-rust-gpui-database-client]]에서 "GPUI 생태계가 Zed → Discord에 이은 세 번째 확장"이라 적었는데, Quiet.md가 ***네 번째 확장***으로 합류한다. Zed Delta([[2026-08-13-zed-delta-multiplayer-agent-coding]])·Discord([[2026-11-08-discord-rust-gpui-rewrite-update]])·DBDelve·Quiet.md로 이어지는 이 패턴은, GPUI가 더 이상 Zed 전용 프레임워크가 아니라 ***독립적인 네이티브 UI 생태계로 자리잡았다***는 걸 보여준다.

### 핵심 전이 2 — "에이전트가 직접 읽고 편집하는 로컬 파일"이라는 설계 원칙의 반복

명령줄 도구로 Claude Code가 직접 노트를 읽고 편집하게 한다는 설계는, [[2026-10-19-t3-code-mobile-coding-agent-control-surface]]나 다른 "에이전트 친화적 로컬 파일" 설계와 같은 축이다 — 벤더 클라우드가 아니라 로컬 파일을 진실 공급원으로 삼고 에이전트가 그 위에서 직접 작업하게 하는 패턴이 노트 앱 영역까지 확장됐다.

## 호스피탈리티 / CRS 적용 포인트

**멀다**: 개인용 로컬 노트 앱은 CRS/PMS 업무와 직접 접점이 없다. 다만 "Electron 없이 GPU 네이티브로 렌더링해 리소스를 극단적으로 줄인다"는 설계 방향은, 저사양 프런트 데스크 단말에 올릴 내부 도구를 고를 때 가볍게 참고할 수 있는 원칙이다.

## 연관 자료

- [[2026-11-16-dbdelve-rust-gpui-database-client]] — "GPUI 생태계 세 번째 확장"이라 적은 선행 노트, 이 글이 네 번째가 됨
- [[2026-11-08-discord-rust-gpui-rewrite-update]], [[2026-08-13-zed-delta-multiplayer-agent-coding]] — 같은 GPUI 생태계 계보

## 한 달 뒤 회고

*(2027-01-19 즈음 — Quiet.md의 베타 딱지가 벗겨졌는지, GPUI 기반 앱이 다섯 번째로 또 등장했는지 점검.)*

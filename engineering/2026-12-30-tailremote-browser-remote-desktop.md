---
title: "TailRemote - 별도 앱 설치 없이 브라우저로 접속하는 0.5MB 원격 데스크톱, 자체 WebRTC 엔진으로 중계 서버를 없앴다"
source_title: "TailRemote: A 0.5 MB remote desktop that streams to any browser at 120fps"
source_url: "https://github.com/LewisOrton/tailremote"
source_name: "GitHub(Lewis Orton) · GeekNews(id=39968) 경유"
referrer_url: "https://news.hada.io/topic?id=39968"
published_at: "확인 불가"
summarized_at: "2026-12-30"
category: "engineering"
tags: ["remote-desktop", "webrtc", "open-source", "github-직접확인"]
---

# TailRemote - 별도 앱 설치 없이 브라우저로 접속하는 0.5MB 원격 데스크톱

> 출처: [GitHub README 직접 확인](https://github.com/LewisOrton/tailremote) · 정리일 2026-12-30
>
> **출처 한계**: `news.hada.io`는 이 세션에서 egress 차단으로 원문(GeekNews 글 자체)을 직접 확인하지 못했다. 다만 **GitHub 저장소 README는 WebFetch로 직접 열람**했고, Slack 발췌의 핵심 사실(0.5MB, Lewis Orton 개발, AGPL-3.0, WebRTC 기반, "TailRTC"라는 자체 구현 엔진명)이 모두 README와 일치함을 확인했다. "120fps" 성능 수치는 자체 측정치이며 독립 검증은 없다고 외부 2차 기사(aiposthub)가 지적한 점은 그대로 남긴다.

## 한 줄 요약

**설치 없이 브라우저로 접속하는 0.5MB짜리 오픈소스 원격 데스크톱 — Tailscale/VPN/LAN 위에서 중계 서버 없이 WebRTC로 화면·소리를 직접 전송한다.**

## 핵심 포인트

- 원격으로 제어할 컴퓨터에만 설치하면, 휴대폰·태블릿·다른 PC에서 ***별도 앱 없이 브라우저로 접속***해 화면을 보고 조작할 수 있는 오픈소스 원격 데스크톱.
- Tailscale이나 기존 VPN, LAN에서 링크를 열거나 QR 코드를 스캔하면 연결되며, ***별도 서비스 가입이나 전용 중계 서버 없이*** WebRTC로 화면·소리를 직접 전송.
- Google의 `libwebrtc` 대신 순수 C로 자체 구현한 ***WebRTC 엔진 "TailRTC"***를 쓴다(GitHub README로 직접 확인). Electron·Qt·FFmpeg 없이 각 OS 네이티브 API를 직접 활용.
- 지원 플랫폼: macOS 14.0+(Apple Silicon), Windows 10/11(x64), Linux(Wayland, Arch/Ubuntu/Debian). 뷰어는 브라우저면 충분하고, iPad·Android·Steam Deck용 네이티브 앱도 있다고 README에 명시.
- 개발자는 Lewis Orton 1인, AGPL-3.0, "클린룸으로 유지되며 외부 PR은 받지 않는다", ***Tailscale Inc와 무관***하다고 README에 명시.

## 인상 깊은 문장

> "Tailscale Inc와 무관하다." (GitHub README 직접 인용, 프로젝트명이 주는 인상과 달리 공식 연계가 없음을 스스로 밝힘)

## 댓글

`news.hada.io` 전면 차단으로 hada 댓글 확인 불가. 성능 수치(120fps)는 자체 측정이며 제3자 검증이 없다고 외부 2차 기사(aiposthub)도 지적하고 있어, 그대로 받아들이지 않는다.

## 내 생각 · 적용점

"0.5MB"와 "중계 서버 없음"이 핵심이다 — RustDesk 같은 경쟁 도구 대비, 외부 인프라(계정, 릴레이 서버) 의존을 최소화한 설계 철학이 뚜렷하다. [[2026-11-06-voxl-browser-remote-desktop]]과 직접 비교되는 글 — 둘 다 "브라우저만으로 원격 데스크톱에 접속한다"는 같은 문제를 풀지만, TailRemote는 ***중계 서버 제거***에, voxl은 (그 노트를 다시 확인해야 하지만) 다른 지점에 초점을 둔 것으로 보인다. [[2026-10-17-sill-remote-mac-windows-iphone-ipad]]도 같은 "가벼운 원격 제어" 계열이다. 1인 개발 + 외부 PR 비수용이라는 운영 방침은, 작은 바이너리 크기를 유지하기 위한 의도적 선택으로 읽힌다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 호텔 현장의 프런트 데스크/키오스크 PC를 본사나 IT팀이 원격 지원할 때, 중계 서버 없이 Tailscale 기반으로 접속할 수 있다면 외부 서비스 계정 관리 부담 없이 간단한 원격 지원 체계를 구성할 수 있다. 다만 AGPL-3.0 라이선스는 상용 내재화 시 소스 공개 의무를 검토해야 한다.

## 연관 자료

- [[2026-11-06-voxl-browser-remote-desktop]] — 같은 "브라우저 기반 원격 데스크톱" 문제를 다루는 다른 프로젝트.
- [[2026-10-17-sill-remote-mac-windows-iphone-ipad]] — 가벼운 원격 제어 도구 계열.

## 한 달 뒤 회고

2027-01-30 즈음: "TailRTC" 엔진명의 정확한 출처와, 120fps 수치에 대한 독립적인 벤치마크가 나오는지 확인한다.

---
title: "Motty - SSH, SFTP, 원격 데스크톱을 한 창에 통합한 오픈소스 서버 관리 앱 (GitHub README 직접 확인)"
source_title: "t8y2/motty"
source_url: "https://github.com/t8y2/motty"
source_name: "GitHub (t8y2/motty)"
referrer_url: "https://news.hada.io/topic?id=40040"
published_at: "확인 불가"
summarized_at: "2026-12-31"
category: "engineering"
tags: ["ssh-client", "developer-tools", "go", "viva-gui", "remote-desktop", "github직접확인"]
---

# Motty - SSH, SFTP, 원격 데스크톱을 한 창에 통합한 오픈소스 서버 관리 앱

> 출처: [t8y2/motty](https://github.com/t8y2/motty) (GitHub README 직접 확인) · 정리일 2026-12-31
>
> **출처 한계**: `news.hada.io`는 egress 차단으로 접속 불가했지만, GitHub README(`raw.githubusercontent.com`)는 직접 확보해 핵심 사실(기능·라이선스·기술 스택)은 1차 자료로 검증했다.

## 한 줄 요약

**Go와 네이티브 GUI 프레임워크 Viva로 만든 Apache-2.0 오픈소스 SSH 클라이언트로, 터미널·SFTP·포트 포워딩·VNC/RDP 원격 데스크톱·AI 어시스턴트를 Electron 없이 한 창에 통합했다.**

## 핵심 포인트

- 터미널에서 디렉터리를 이동하면 ***SFTP 파일 창도 자동으로 따라 이동***하는 동기화가 핵심 UX.
- macOS/Windows/Linux에서 각각 ***Metal/Direct3D/Vulkan으로 직접 렌더링***하며, Electron·내장 브라우저·JS 계층을 쓰지 않는다(GitHub README 직접 확인).
- 호스트 자격 증명은 ***AES-256-GCM 볼트***로 저장, `.mottybak` 암호화 내보내기와 WebDAV/S3 호환 동기화 지원.
- AI 어시스턴트는 질문 모드와 ***승인 게이트가 있는 실행 모드***를 분리 제공, 외부 에이전트용 MCP 서버도 선택적으로 켤 수 있다.
- RDP 코어는 MIT 라이선스 `gopher-rdp`의 수정본 — 제3자 코드는 각자 라이선스를 유지한다고 README에 명시.

## 인상 깊은 문장

> "No Electron, no embedded browser, no JavaScript layer." (GitHub README 직접 인용)

## 댓글

`news.hada.io` 차단으로 hada 댓글·커뮤니티 반응은 확인 불가. 다만 README가 라이선스·기술 스택·플랫폼 지원을 구체적으로 명시해, 다른 Slack 경유 글들보다 1차 검증 가능성이 높았다.

## 내 생각 · 적용점

이 가든엔 이미 Electron 없는 원격 데스크톱 계열 글이 여럿 있다 — [[2026-12-30-tailremote-browser-remote-desktop]](브라우저만으로 접속, 0.5MB)과 비교하면 Motty는 정반대 극단이다. TailRemote가 "클라이언트 설치 자체를 없애는" 방향이라면, Motty는 "네이티브 앱이지만 무거운 런타임(Electron)을 걷어내는" 방향이다. 둘 다 "가벼움"을 추구하지만 어디서 무게를 빼느냐가 다르다. AI 어시스턴트에 ***승인 게이트가 있는 실행 모드***를 분리한 설계는 [[2026-12-21-coding-agent-trust-boundary-tests]]가 말하는 "위임 범위는 검증 가능성이 결정한다"는 원칙과 맞닿아 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 현장 키오스크·PMS 서버 원격 관리에 SFTP+터미널+원격데스크톱이 한 도구에 있으면 운영 효율이 높지만, AES-256-GCM 볼트에 담길 서버 자격 증명이 호텔 다수 지점에 분산될 경우 중앙 비밀 관리(예: Vault)와의 통합 여부부터 확인해야 한다. Apache-2.0이라 상업적 사용에 제약은 없다.

## 연관 자료

- [[2026-12-30-tailremote-browser-remote-desktop]] — 같은 "원격 데스크톱" 장르, 설치 없는 브라우저형이라는 정반대 축.

## 한 달 뒤 회고

2027-01-31 즈음: GitHub stars·커뮤니티 반응이 늘었는지, AI 어시스턴트 기능의 실제 신뢰도 보고가 나왔는지 확인.

---
title: "PhoneBox, 안 쓰는 안드로이드폰을 PC 모니터링 대시보드와 AI 에이전트 승인 리모컨으로(GeekNews 경유, GitHub 원문 확인) — 163개 위젯보다 중요한 건 폰에서 Claude Code 권한 요청에 Allow를 누를 수 있다는 사실이다"
source_title: "PhoneBox (ersinkoc/phonebox)"
source_url: "https://github.com/ersinkoc/phonebox"
source_name: "GitHub (WebFetch 원문 확인)"
referrer_url: "https://news.hada.io/topic?id=38944"
published_at: "원문 미확인"
summarized_at: "2026-12-14"
category: "engineering"
tags: ["android", "open-source", "pc-monitoring", "ai-agent-approval", "developer-tools"]
---

# PhoneBox, 안 쓰는 안드로이드폰을 PC 모니터링 대시보드와 AI 에이전트 승인 리모컨으로(GeekNews 경유, GitHub 원문 확인)

> 출처: [PhoneBox (ersinkoc/phonebox)](https://github.com/ersinkoc/phonebox) (GitHub, WebFetch 원문 확인) · [GeekNews](https://news.hada.io/topic?id=38944) 경유 · 정리일 2026-12-14

> **출처 한계**: GeekNews 원문은 WebFetch ENOTFOUND로 열지 못해 댓글 수·큐레이션 여부는 미확인이다. 대신 `github.com/ersinkoc/phonebox` README를 WebFetch로 직접 확인했다. **위젯·템플릿 개수가 세 곳(Slack 발췌 "163개 위젯·33개 템플릿", README 본문 "163개·34개", 저장소 소개문 "124개·30개")에서 서로 다르다** — 문서 갱신 시점이 달라 생긴 불일치로 보이며, 이 노트는 가장 최근으로 보이는 README 본문 수치(163·34)를 채택하되 불일치 자체를 기록해둔다.

## 한 줄 요약

**PhoneBox는 안 쓰는 안드로이드폰을 PC 상태 모니터링 화면이자 터치 컨트롤러로 바꾸는 오픈소스(MIT) 앱으로, CPU·메모리·네트워크 모니터링과 매크로 실행 같은 전통적 기능에 더해, Claude Code·Codex·OpenCode·Cursor 등 로컬 AI 코딩 에이전트의 권한 요청에 폰에서 Allow/Deny로 응답하는 기능을 지원한다.**

## 핵심 포인트

- **구성** — 데스크톱 에이전트 + 안드로이드 앱으로 구성되며 USB나 Wi-Fi로 연결한다. 브라우저 기반 비주얼 편집기에서 위젯과 템플릿을 조합해 화면을 구성한다(정확한 개수는 출처마다 다름 — 위 출처 한계 참고).
- **AI 에이전트 승인 기능** — Codex, Claude Code, OpenCode, Cursor, Pi, Gentle Shell, WorkBuddy의 권한 요청에 폰에서 Allow 또는 Deny로 응답할 수 있다. 이 기능은 ***사용자가 직접 켜야 작동***하며, "Always allow"는 OpenCode에만 있다. WSL 안에서 실행 중인 세션도 모니터링 대상에 포함된다.
- **지원 범위** — Android 5.0 이상(6.0 이상 권장), Windows 10/11 x64·ARM64, Linux x64/ARM64(glibc 한정, musl 기반은 릴리스 빌드 없음), macOS(Apple Silicon·Intel). 라이선스는 MIT. README 기준 스타 16.3k·포크 1.6k(3rd-party 기사들은 6.7k, 2,300 등 서로 다른 시점의 수치를 보도해 성장 속도를 가늠하기 어렵다).

## 인상 깊은 문장

> "Control PC apps from smartphone" — PhoneBox README 요약 (WebFetch 원문 확인, 의역)

## 댓글

GeekNews 댓글 수는 미확인이다. GitHub README를 직접 열어 기능·라이선스·플랫폼 지원을 1차 확인했지만, 제3자 리뷰 기사들(telefonino.net, it-connect.fr 등)의 스타 수·위젯 개수가 README와 엇갈려 — 빠르게 성장 중인 프로젝트라 문서·기사 간 스냅샷 시점 차이가 크다고 본다.

## 내 생각 · 적용점

### 핵심 전이 1 — "에이전트 승인을 주머니 속 기기로"는 이미 이 가든이 다룬 패턴의 변주다

폰에서 AI 에이전트 권한 요청에 응답하는 기능은, [[2026-12-13-crush-1-0-terminal-coding-agent]]가 다룬 "사람과 에이전트가 키보드 제어권을 주고받는다"는 문제의 ***원격·비동기 버전***이다 — Crush는 같은 화면 안에서 즉시 제어권을 넘기지만, PhoneBox는 아예 다른 기기(주머니 속 폰)에서 승인/거부만 던져준다. 에이전트가 "사람의 즉답"을 필요로 하는 순간을 처리하는 방식이 기기 하나에서 여러 기기로 분산되고 있다.

### 핵심 전이 2 — 여러 에이전트·터미널을 동시에 관리하는 도구군에 "모바일 리모컨"이라는 새 축이 추가됐다

[[2026-10-31-herdr-terminal-coding-agent-manager]]와 [[2026-10-26-corgi-terminal-multi-agent-manager]]가 "여러 에이전트·터미널을 한 데스크톱 화면에서 관리"하는 문제를 풀었다면, PhoneBox는 그 관리 화면을 ***다 쓴 안드로이드폰으로 외주***를 준 셈이다. 똑같이 "에이전트 함대를 어떻게 지켜볼 것인가"라는 문제를, 데스크톱 UI 설계가 아니라 유휴 하드웨어 재활용으로 푸는 다른 해법이다.

## 호스피탈리티 / CRS 적용 포인트

**멀다.** 개발자 개인의 홈랩·멀티 에이전트 관리 도구로, CRS 제품과 직접 접점이 없다. 다만 온다 개발팀이 AI 코딩 에이전트를 여러 세션 병렬로 돌린다면, "유휴 기기를 승인 리모컨으로 재활용한다"는 아이디어 자체는 내부 도구 선택 시 가볍게 참고할 수 있다.

## 연관 자료

- [[2026-12-13-crush-1-0-terminal-coding-agent]] — "사람-에이전트 제어권 공유"라는 같은 문제의 즉시·동일기기 버전
- [[2026-10-31-herdr-terminal-coding-agent-manager]] — 여러 에이전트·터미널을 관리하는 선행 도구, 데스크톱 UI 축
- [[2026-10-26-corgi-terminal-multi-agent-manager]] — 같은 다중 에이전트 관리 문제를 다룬 또 다른 선행 노트

## 한 달 뒤 회고

*(2027-01-14 즈음 — 위젯·템플릿 개수 불일치가 문서 정리로 해소됐는지, AI 에이전트 승인 기능이 실제 사용자들 사이에서 보안 우려 없이 쓰이고 있는지 확인.)*

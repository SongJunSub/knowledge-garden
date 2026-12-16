---
title: "보안 연구자, Apple이 140일간 응답하지 않자 iOS 제로데이 Hotd0g 공개(lostfnm, WebSearch 교차확인) — Shortcuts 권한 검증 누락과 Photos 경로 순회가 결합된 미패치 취약점"
source_title: "Hotd0g: iOS Sandbox Escape Zero-Day Exploit"
source_url: "https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit/"
source_name: "CyberInsider, Gridinsoft 등 복수 매체(WebSearch 교차확인)"
referrer_url: "https://news.hada.io/topic?id=39062"
published_at: "2026-12-11"
summarized_at: "2026-12-16"
category: "engineering"
tags: ["ios-security", "zero-day", "responsible-disclosure", "sandbox-escape", "shortcuts", "vulnerability-research"]
---

# 보안 연구자, Apple이 응답하지 않자 iOS 제로데이 Hotd0g 공개

> 출처: [Hotd0g: iOS Sandbox Escape Zero-Day Exploit](https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit/) (CyberInsider), [Researcher Discloses iPhone Zero-Day After Nearly Five Months Without a Fix](https://blog.gridinsoft.com/hotd0g-iphone-zero-day/) (Gridinsoft) · GeekNews([id=39062](https://news.hada.io/topic?id=39062)) 경유 · 정리일 2026-12-16
>
> **출처 한계**: `news.hada.io`는 이 세션에서 egress 차단으로 직접 열람하지 못했지만, WebSearch로 CyberInsider·Gridinsoft 등 복수 독립 매체를 교차확인해 사건 자체(연구자 lostfnm, Hotd0g 명칭, Shortcuts+Photos 결합 취약점, 미패치 상태)는 확인했다. 다만 ***신고일에 대한 매체 간 불일치***가 있다 — CyberInsider는 2026-07-24 최초 신고로 보도하고 Slack 발췌도 같은 날짜를 전하지만, Gridinsoft는 공개일을 2026-12-11로 보도해 "140일"이라는 Slack 발췌의 기간 계산과 대략 들어맞는다(7/24~12/11은 약 140일). hada 댓글 수는 확인 불가.

## 한 줄 요약

**보안 연구자 lostfnm이 iOS 15.0부터 27.3 RC까지 영향을 주는 샌드박스 탈출 취약점 Hotd0g를, Apple에 신고한 지 약 140일이 지나도록 패치가 나오지 않자 공개했다 — Shortcuts의 권한 검증 누락과 Photos 파일 프로바이더의 경로 순회가 결합돼 악성 앱이 다른 앱의 데이터를 읽고 쓸 수 있다.**

## 핵심 포인트

- **취약점의 구조** — Shortcuts 관련 시스템 서비스가 파일 북마크를 처리할 때 ***권한 검증을 하지 않는 결함***과, Apple Photos 파일 프로바이더의 ***경로 순회(path traversal) 취약점***이 결합된 문제다. 둘 중 하나만으로는 제한적이지만, 결합하면 악성 앱이 다른 앱의 데이터와 사용자 파일을 읽고 수정할 수 있다.
- **영향 범위와 예외** — iOS 15.0부터 27.3 RC(27.2.1 포함)까지 영향을 받는다고 연구자는 주장하지만, 독립 매체의 테스트는 ***그 범위의 일부만*** 재현했다. Keychain은 영향 범위 밖이다.
- **공개 경위** — 2026-07-24 Apple에 신고 후 ***약 5개월(140일)간 패치 없이 진전이 없었고***, 당초 2026년 가을로 예고됐던 패치 일정도 지켜지지 않았다. 이 세션 기준 Apple 보안 업데이트 페이지에도 Hotd0g에 대한 패치 항목이 없다.
- **실사용 사례** — Hotd0g는 이미 오픈소스 파일 관리 유틸리티 **WQ Files**에 통합됐다는 보도가 있다. 다만 이것이 악의적 앱 배포로 이어진 사례는 (이번 조사 기준) 확인되지 않았다.

## 인상 깊은 문장

> "Keychain과 일부 보호된 데이터는 접근 범위에서 제외됨" (Slack 발췌)
> 영향이 전면적이지 않다는 걸 연구자 스스로 명시한 지점으로, 이 노트에서도 과장하지 않고 그대로 유지한다.

## 댓글

**hada 댓글 수·HN/Lobsters 큐레이션 여부는 확인하지 못했다.** 다만 이 글 자체가 "책임있는 공개(responsible disclosure) 기간이 끝나면 패치 없이도 공개한다"는 보안 연구 커뮤니티의 표준 관행을 따른 사례이며, 비난의 초점은 연구자가 아니라 ***5개월간 대응하지 않은 Apple의 패치 속도***에 있다는 점이 매체들의 공통된 논조다.

## 내 생각 · 적용점

- **[[2026-10-22-php-foundation-patch-delay-postmortem]]** — "벤더/유지보수 주체의 패치 지연이 보안 사고의 실질적 원인"이라는 같은 구조. 이번 건은 그 패턴이 Apple처럼 리소스가 풍부한 조직에서도 똑같이 반복된다는 걸 보여준다.
- **[[2026-10-23-zdi-linux-kernel-unpatched-vulnerabilities-lkml]]** — "벤더 패치가 준비되기 전에 공개하는 것이 일부 공개 정책의 원칙"이라는 전례와 같은 축. Hotd0g는 제3자 기관(ZDI) 정책이 아니라 ***개별 연구자의 판단***이라는 점에서 한 단계 더 나아간 사례다.
- **[[2026-10-24-calif-iphone-18-pro-jailbreak-hexacon]]** — 같은 iOS 플랫폼, 두 달 전의 또 다른 샌드박스/탈옥 취약점 공개 사례와 나란히 두면, iOS 보안 연구 생태계가 2026년 하반기 내내 활발했다는 흐름이 보인다.
- **핵심 전이**: "패치 없는 공개"는 연구자 개인에게도 리스크지만, 이 가든에 쌓인 유사 사례들을 보면 ***신고 후 무응답 기간이 길어질수록 공개 압력이 커진다***는 일관된 패턴이 있다 — 벤더 보안 대응 SLA의 중요성을 반복해서 확인시켜준다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). 온다가 PMS·OTA 연동 과정에서 외부 iOS 앱(프런트데스크 앱 등)에 의존한다면, "앱 샌드박스가 완벽하다"는 가정 자체를 재검토할 계기다. 더 직접적인 전이는 **벤더 보안 신고 대응 SLA**다 — 자사가 보안 취약점을 외부로부터 신고받았을 때 5개월간 무응답으로 방치하면 같은 구조의 평판 리스크를 안게 된다는 반면교사로 참고할 수 있다.

## 연관 자료

- [[2026-10-22-php-foundation-patch-delay-postmortem]] — 계열, 벤더 패치 지연이 보안 사고로 이어지는 같은 구조.
- [[2026-10-23-zdi-linux-kernel-unpatched-vulnerabilities-lkml]] — 계열, 패치 전 공개라는 책임있는 공개 정책의 전례.
- [[2026-10-24-calif-iphone-18-pro-jailbreak-hexacon]] — 같은 플랫폼(iOS), 같은 시기의 다른 샌드박스/탈옥 취약점 공개 사례.

## 한 달 뒤 회고

- 2027-01-16 즈음: Apple이 Hotd0g에 대한 공식 패치(CVE 번호 포함)를 냈는지, 신고일(7/24 vs 12/11 보도 불일치)에 대한 추가 확인이 가능한지 점검.

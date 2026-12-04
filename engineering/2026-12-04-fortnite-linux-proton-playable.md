---
title: "Fortnite, 이제 Proton을 통해 Linux에서 플레이 가능 (GeekNews) — 커널 모듈 없이 eBPF와 Secure Boot로 안티치트를 통과시켰다"
source_title: "Fortnite, 이제 Proton을 통해 Linux에서 플레이 가능"
source_url: "https://news.hada.io/topic?id=38283"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38283"
published_at: "2026-12-04 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-04"
category: "engineering"
tags: ["linux", "proton", "anti-cheat", "ebpf", "gaming", "출처한계"]
---
# Fortnite, 이제 Proton을 통해 Linux에서 플레이 가능 (GeekNews) — 커널 모듈 없이 eBPF와 Secure Boot로 안티치트를 통과시켰다
> 출처: [Fortnite, 이제 Proton을 통해 Linux에서 플레이 가능](https://news.hada.io/topic?id=38283) (GeekNews 경유) · 정리일 2026-12-04

## 한 줄 요약

**윈도우용 Fortnite를 Proton으로 Linux에서 실행할 수 있게 됐는데, 핵심은 Easy Anti-Cheat Linux v2가 별도 커널 모듈 설치 없이 Linux의 기존 보안 기능과 eBPF만으로 작동하도록 재설계된 것이고, 이를 실행하려면 Epic이 인정하는 서명된 커널과 Secure Boot·TPM 2.0이 필요하다.**

## 핵심 포인트

- 윈도우용 Fortnite를 **Proton으로 Linux에서 플레이**할 수 있게 됨. 보안 요건을 충족하는 환경에서 Epic Games Launcher로 설치할 수 있음
- **Easy Anti-Cheat Linux v2**는 별도 커널 모듈 설치 없이 Linux의 보안 기능과 **eBPF**를 활용함. 실행하려면 Epic이 인정하는 키로 서명된 커널과 **Secure Boot, TPM 2.0** 등이 필요함
- Epic은 **Bazzite, CachyOS, Fedora, Omarchy, Ubuntu**에서 실행을 확인함. 다른 배포판도 보안 요건을 충족하면 실행할 수 있음
- **Steam Deck과 Steam Machine**은 현재 필요한 Secure Boot 기…(이하 Slack 발췌가 끊겨 미확인)

## 인상 깊은 문장

> "Easy Anti-Cheat Linux v2는 별도 커널 모듈 설치 없이 Linux의 보안 기능과 eBPF를 활용함. 실행하려면 Epic이 인정하는 키로 서명된 커널과 Secure Boot, TPM 2.0 등이 필요함" (Slack 발췌 요약)

## 댓글

hada.io 원문 댓글 수·HN/Lobsters 큐레이션 여부 미확인. **출처 한계**: news.hada.io가 이 세션 네트워크 정책상 WebFetch로 접근 불가(getaddrinfo ENOTFOUND)해, Slack 발췌 불릿만으로 작성했다. 마지막 불릿이 "Steam Deck과 Steam Machine은 현재 필요한 Secure Boot 기…"에서 끊겨, 두 기기가 당장 지원되는지 추후 지원될지는 확인하지 못했다.

## 내 생각 · 적용점

- **전이 1 — 커널 모듈 대신 eBPF로 "신뢰 경계"를 재설계한 사례**: 안티치트는 전통적으로 커널 모듈(ring 0) 수준의 깊은 접근을 요구해왔는데, eBPF로 전환하면 OS가 노출하는 제한된 인터페이스 안에서만 검증 로직이 돌게 된다. 같은 배치에서 정리한 [[2026-12-04-agent-harness-needs-ebpf]]가 "에이전트 하네스에도 eBPF가 필요하다"고 주장한 것과 정확히 같은 설계 원리 — 신뢰할 수 없는 실행 주체(게임 치트든 AI 에이전트든)를 커널이 직접 신뢰하지 않고, eBPF가 검증한 좁은 인터페이스로만 상호작용하게 만드는 패턴이 같은 시기에 서로 무관한 두 도메인(안티치트, 에이전트 보안)에서 동시에 나타난다.
- **전이 2 — Secure Boot·TPM을 "요구사항"으로 내거는 것은 플랫폼 신뢰를 하드웨어 증명으로 이전하는 패턴**: 소프트웨어만으로 신뢰를 보장할 수 없을 때 하드웨어 증명(Secure Boot, TPM)에 기댄다는 점에서, 이번 배치의 양자내성암호·워크로드 인증 논의들(신원을 암호학적으로 증명하는 쪽으로 이동)과 넓게 보면 같은 방향의 신뢰 모델 전환이다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다. 게임 안티치트와 CRS 운영 사이에 직접적 접점은 없다. 다만 "커널 모듈 대신 제한된 인터페이스(eBPF)로 신뢰할 수 없는 실행 코드를 검증한다"는 설계 원칙은, 온다가 외부 벤더 플러그인이나 에이전트 코드를 사내 인프라에서 실행시킬 때 참고할 수 있는 느슨한 유비 정도로만 남긴다.

## 연관 자료

- [[2026-12-04-agent-harness-needs-ebpf]] — 같은 배치에서 정리한, eBPF로 신뢰 경계를 재설계하는 동일한 설계 원리의 다른 도메인(AI 에이전트 하네스) 적용 사례.

## 한 달 뒤 회고

2027-01-04 즈음 — Steam Deck/Steam Machine의 지원 여부가 확정됐는지, 다른 안티치트 벤더들도 커널 모듈 대신 eBPF 방식으로 전환했는지 확인한다.

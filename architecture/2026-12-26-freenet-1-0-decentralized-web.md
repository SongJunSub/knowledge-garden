---
title: "Freenet 1.0 — 사용자가 직접 호스팅을 나눠 지는 탈중앙 웹, 1.0은 완성이 아니라 알파의 끝"
source_title: "Freenet 1.0.0 Release"
source_url: "https://github.com/freenet/freenet-core/releases"
source_name: "GitHub(freenet/freenet-core) 릴리스 노트 직접 확인"
referrer_url: "https://news.hada.io/topic?id=39698"
published_at: "2026-12-25"
summarized_at: "2026-12-26"
category: "architecture"
tags: ["freenet", "decentralized", "p2p", "self-hosting", "distributed-systems"]
---

# Freenet 1.0 — 사용자가 직접 호스팅을 나눠 지는 탈중앙 웹

> 출처: [Freenet 1.0.0 Release](https://github.com/freenet/freenet-core/releases) (GitHub 직접 확인) · GeekNews 경유([id=39698](https://news.hada.io/topic?id=39698)) · 정리일 2026-12-26

## 한 줄 요약

**별도 서버 없이 참여자들이 대역폭·저장공간·연산을 조금씩 나눠 맡는 P2P 플랫폼 Freenet이 2026-12-25 v1.0.0을 냈지만, 릴리스 노트 스스로 "알파 단계가 끝났다는 뜻이지 완성됐다는 뜻은 아니다"라고 선을 긋는다.**

## 핵심 포인트

- GitHub 릴리스 기준 **v1.0.0은 2026-12-25 공개**, 코드는 전날 나온 v0.2.181과 동일하고 ***버전 번호만 바뀌었다*** — 네트워크에 먼저 실전 투입해보려고 0.2.181을 하루 앞서 공개한 뒤 문제없자 1.0 태그를 붙인 순서.
- 릴리스 노트가 명시하는 1.0의 의미: ***"알파 단계의 끝"*** 이지 버그가 없다는 뜻이 아니며, 업데이트가 계속 자주 나올 것이라고 미리 밝힘.
- 알려진 문제로 **큰 앱 데이터 동기화 지연**을 수치로 공개 — 작은 업데이트는 수 초, 수 MB는 대개 2분 이내, 50MB 근처는 ***1시간 이상*** 걸릴 수 있음.
- 설치는 Windows/macOS/Linux 데스크톱만 지원, ***모바일 앱은 아직 없음***.
- 공식 소개(README·발표자료 기준): 참여자의 컴퓨터가 모여 "resilient, distributed platform"을 이루고, 앱 개발자에게도 사용자에 대한 기본 통제권이 주어지지 않는 구조를 지향("Declare your digital independence").
- 실제 가동 중인 앱은 Show HN·공식 발표에서 확인되는 것만 추리면 River(그룹 채팅), Delta(탈중앙 CMS/퍼블리싱), Atlas(검색, 초기 버전), freenet-git(clone/fetch/push 가능) 정도이고 Mail·Raven·Harvest는 "다음 차례"로만 예고됨.

## 인상 깊은 문장

> "v1.0 marks the end of Freenet's alpha phase, not that it's complete. There will still be bugs, and updates will continue to be frequent." — GitHub 릴리스 노트(WebFetch 직접 확인, 원문 축약)

## 댓글

- hada 댓글 수·반응은 news.hada.io 접속 차단(ENOTFOUND)으로 **확인 불가**.
- Hacker News에 Show HN 스레드가 존재("Show HN: Freenet, a peer-to-peer platform for decentralized apps")하고 검색 스니펫 기준 한 스냅숏에서 댓글 98개로 집계됐으나, 포인트 수가 스냅숏마다 189~388로 크게 달라 ***시점이 다른 캐시 간 불일치***로 보이고 댓글 본문 자체는 hn.svelte.dev·hacker-news-wheat.vercel.app 등 미러 접속이 전부 ENOTFOUND로 막혀 내용 교차확인은 실패.
- **출처 한계**: Slack 발췌의 "180개 이상의 앱과 출판물이 운영 중"이라는 수치는 freenet.org(공식 사이트, apps 페이지 포함) 전체가 ENOTFOUND로 막혀 1차 확인이 불가능했고, WebSearch로 찾은 2차 자료에서는 공식이 이름까지 언급한 앱이 River·Delta·Atlas·freenet-git 등 한 자릿수뿐이라 **180이라는 숫자와 실제 공개된 앱 목록 사이의 격차가 크다** — 과장이거나, 비공식 커뮤니티 제작물까지 합친 수치일 가능성 둘 다 열어두고 믿지 않은 채로 남긴다.

## 내 생각 · 적용점

- **1.0 태그의 의미 인플레이션**: "1.0 출시"라는 제목만 보면 완성형 제품처럼 읽히지만, 정작 배포 주체 스스로 "알파가 끝났을 뿐"이라고 축소해 말한다. 벤더·프로젝트가 붙이는 버전 숫자는 ***마케팅 신호***이지 안정성 보증이 아니라는 걸 매번 1차 소스에서 직접 확인해야 한다. [[2026-10-17-iroh-1-0-journey-ipfs-to-pubkey]]의 iroh도 "1.0까지 4년"을 거쳤다고 자평했지만, Freenet은 하루 전 버전에 번호만 바꿔 단 것과는 결이 다르다 — 같은 "P2P 라이브러리 1.0"이라는 타이틀 아래서도 신뢰도 차이가 크다는 걸 보여주는 대조 사례.
- **탈중앙 인프라의 대역폭 한계가 현실로 드러남**: 50MB 동기화에 1시간 이상 걸릴 수 있다는 수치를 릴리스 노트에 자진 공개한 점은 정직하지만, 동시에 ***대용량 데이터 중심 앱에는 아직 안 맞는다***는 걸 자인하는 셈 — "서버가 필요 없다"는 약속과 "큰 데이터는 느리다"는 현실 사이의 트레이드오프를 숫자로 보여준 사례로 기억해둘 만하다.
- [[2026-09-24-tunnet-open-source-tailscale-alternative]]와 **대조**: Tunnet은 "전체 스택을 셀프호스팅할 수 있다는 것과 정말 운영하고 싶은가는 다른 질문"이라는 결론이었는데, Freenet은 아예 운영 주체를 참여자 전체로 분산시켜 그 질문 자체를 회피하는 접근이다. 다만 그 대가가 동기화 지연이라는 걸 이번에 숫자로 확인했다.

## 호스피탈리티 / CRS 적용 포인트

CRS·PMS는 예약·재고 데이터의 ***강한 일관성***과 ***낮은 지연***이 생명이라, 참여자 합의로 데이터가 전파되는 Freenet류 탈중앙 아키텍처를 직접 가져다 쓰기는 멀다 — 50MB 동기화에 1시간이 걸릴 수 있다는 구조로는 객실 상태 업데이트 같은 실시간성 요구를 감당 못 한다. 다만 "1.0 태그를 믿지 말고 릴리스 노트 원문에서 '무엇이 끝났고 무엇이 안 끝났는지'를 직접 확인한다"는 검증 습관 자체는 CRS가 신규 연동 벤더의 "정식 출시" 공지를 받을 때도 그대로 적용할 원칙으로 남긴다.

## 연관 자료

- [[2026-10-17-iroh-1-0-journey-ipfs-to-pubkey]] — 같은 "P2P 1.0" 타이틀이지만 4년 검증을 거친 쪽, Freenet과 신뢰도를 대조.
- [[2026-09-24-tunnet-open-source-tailscale-alternative]] — 벤더 없는 네트워크 인프라를 향한 또 다른 접근(메시 VPN 셀프호스팅) vs 참여자 분산 호스팅.

## 한 달 뒤 회고

- 2026-01-26 즈음: v1.0.0 이후 패치 빈도와 "대용량 동기화 지연" 이슈가 실제로 개선됐는지, freenet.org 접속이 이 세션 환경에서 풀렸다면 공식 apps 페이지로 "180개 앱" 수치를 직접 검증할 것.

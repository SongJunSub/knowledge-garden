---
title: "npkill — node_modules와 빌드 캐시를 찾아 지우는 터미널 도구(voidcosmos) — 삭제보다 '지금 디스크를 뭐가 차지하는지 보여주는 것'이 핵심이다"
source_title: "npkill"
source_url: "https://github.com/voidcosmos/npkill"
source_name: "GitHub(voidcosmos/npkill)"
referrer_url: "https://news.hada.io/topic?id=38033"
published_at: "확인 불가"
summarized_at: "2026-11-29"
category: "engineering"
tags: ["cli-tool", "developer-tools", "node-modules", "disk-cleanup", "terminal"]
---

# npkill — node_modules와 빌드 캐시를 찾아 지우는 터미널 도구(voidcosmos)

> 출처: GeekNews [id=38033](https://news.hada.io/topic?id=38033) 경유, 원문은 [github.com/voidcosmos/npkill](https://github.com/voidcosmos/npkill) · Slack `#개발-뉴스-dev-news` 채널(원문 링크봇) 경유 · 정리일 2026-11-29
>
> **출처 한계**: news.hada.io egress 차단으로 GeekNews 요약·댓글은 직접 보지 못했으나, 도구 자체는 GitHub 저장소(voidcosmos/npkill)와 npm 패키지로 실재가 확인된다. 다만 WebSearch 결과에는 최신 릴리스 날짜나 현재 다운로드 수 등 활성도 지표가 나오지 않아, 프로젝트가 활발히 유지보수되는지는 확인하지 못했다.

## 한 줄 요약

**`npx npkill`을 실행하면 현재 폴더 아래에서 `node_modules`, `.next`, `.nuxt` 같은 개발 폴더를 찾아 용량과 마지막 수정 시점을 보여주고, 사람이 고른 항목만 한꺼번에 지울 수 있는 터미널 도구다 — 1.0부터 Python·Rust·Java·Unity 등 20개 프로필을 지원해 프레임워크별 캐시 폴더까지 검색 범위를 넓혔다.**

## 핵심 포인트

- **설치 없이 즉시 실행** — `npx npkill`로 바로 쓸 수 있고, npm으로 전역 설치도 가능하다. 기본적으로는 명령을 실행한 경로 아래를 스캔한다.
- **보여주고 고르게 하는 UX** — 터미널에서 폴더 용량과 프로젝트의 마지막 변경 시점을 나란히 보여주고, 지울 항목만 골라 한꺼번에 삭제한다. ***전체 일괄 삭제(`--delete-all`) 옵션은 기본적으로 막혀 있다*** — 실수로 쓰면 안 되는 디렉터리까지 지우는 사고를 구조적으로 방지한다.
- **다중 언어 프로필(1.0부터)** — Python의 `.venv`, Rust의 `target`, Unity의 `Library`까지 검색 대상에 포함해, Node 생태계 전용 도구에서 20개 프로젝트 유형을 아우르는 범용 디스크 정리 도구로 확장됐다.
- **이름 충돌 방지** — `target` 같은 흔한 폴더명이 여러 언어에서 겹치는 문제를 해결하기 위해, 예를 들어 Rust의 `target`은 옆에 `Cargo.toml`이 있을 때만 검색 결과에 표시하는 식으로 프로젝트 유형을 구분한다.
- **알려진 제약** — README에 따르면 삭제 중에는 CLI가 블로킹되고, TTY를 쓰지 않는 일부 터미널(Windows의 git bash 등)에서는 동작하지 않는다. Node 14 미만은 지원하지 않는다.

## 인상 깊은 문장

> "npkill does not support node<v14." — 프로젝트 README의 요구사항 안내.

## 댓글

**hada 댓글 수 확인 불가** (원문 접속 차단). HN/Lobsters 등 타 커뮤니티 큐레이션 여부도 확인하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 1 — "작지만 매일 쓰는 도구"의 가치는 선택권을 남기는 UX에서 나온다

[[2026-05-28-favorite-developer-tools]]와 [[2026-08-28-superfile-multi-panel-terminal-file-manager]]가 공통으로 보여주는 패턴은, 터미널 도구의 완성도가 기능 개수가 아니라 ***"사람이 마지막 판단을 내리게 하는 설계"***에서 온다는 점이다. npkill도 일괄 삭제를 기본값에서 막아둔 것이 같은 철학이다 — 자동화는 "찾아서 보여주는 것"까지, "지우는 결정"은 사람에게 남긴다.

### 핵심 전이 2 — 다중 언어 프로필 확장은 범용 CLI 도구의 생존 전략이다

Node 전용 도구로 시작해 Python·Rust·Unity까지 확장한 것은, 특정 생태계에 묶인 작은 도구가 살아남으려면 ***검색 범위(스코프)를 넓히는 것이 거의 유일한 성장 경로***라는 점을 보여준다. 이는 작고 단일 목적인 CLI 도구를 설계할 때 "이름 충돌을 어떻게 구분할 것인가"까지 미리 고민해야 한다는 교훈으로 이어진다.

## 호스피탈리티 / CRS 적용 포인트

**직접 적용은 멀다**: CRS 자체의 운영 로직과는 무관한 범용 개발자 도구다. 다만 사내 개발 환경(CI 러너, 개발자 로컬 머신)의 디스크 정리 자동화 스크립트를 짤 때, "자동 탐지 + 사람이 최종 확인 후 삭제"라는 UX 원칙만 참고할 수 있다.

## 연관 자료

- [[2026-05-28-favorite-developer-tools]] — *작지만 매일 쓰는 개발자 도구 모음, npkill도 같은 계열의 "작은 즐거움" 도구*
- [[2026-08-28-superfile-multi-panel-terminal-file-manager]] — *터미널 UX로 파일 시스템을 다루는 또 다른 사례, "보여주고 고르게 하는" 설계 철학이 겹친다*

## 한 달 뒤 회고

*(2026-12-29 즈음 — 사내 개발 환경 디스크 정리에 실제로 써봤는지, 20개 프로필 중 실제로 쓰는 언어가 몇 개나 겹치는지 확인.)*

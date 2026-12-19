---
title: "Anthropic의 Rattle(?), x86 실행 파일까지 정형 검증한다는 Rust 스타일 언어 (GeekNews 경유, 프로젝트명 'Rattle' 자체 교차확인 실패) — 확인되는 건 Claude가 쓴 180M줄 분량의 RISC-V/x86 바이너리 증명"
source_title: "Anthropic의 Rattle - x86 실행 파일까지 정형 검증하는 Rust 스타일 언어"
source_url: "https://news.hada.io/topic?id=39251"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39251"
published_at: "확인 불가"
summarized_at: "2026-12-19"
category: "engineering"
tags: ["anthropic", "formal-verification", "dependent-types", "rocq", "claude", "출처한계"]
---

# Anthropic의 Rattle(?), x86 실행 파일까지 정형 검증한다는 Rust 스타일 언어 (GeekNews 경유, 프로젝트명 교차확인 실패)

> 출처: [Anthropic의 Rattle - x86 실행 파일까지 정형 검증하는 Rust 스타일 언어](https://news.hada.io/topic?id=39251) (GeekNews 경유) · 정리일 2026-12-19
>
> **출처 한계(중요)**: `news.hada.io` WebFetch ENOTFOUND로 원문 미확인. WebSearch로 "Rattle"이라는 이름의 Anthropic 의존 타입 언어는 전혀 찾지 못했다 — 대신 확인되는 건 Anthropic과 Theorem이 함께한 **별개의 formal-verification 프로젝트**로, Rocq(옛 Coq)로 작성된 약 1억8천만 줄 분량의 증명이 컴파일된 **RISC-V 바이너리**(musl libc 링크, 단일 스레드)를 검증했고, 별도 사례 연구로 **x86 컴파일 Linux 커널 zlib 바이너리**(RFC 1950 스펙 대조)도 증명했다는 내용이다. "Rattle"이라는 새 의존 타입 언어 자체는 1차 소스에서 확인되지 않아, 이 글이 말하는 "언어"와 실제 Anthropic 프로젝트가 ***다른 것이거나, 이 세션이 접근 못한 더 최신 명명일 가능성***을 열어둔다.

## 한 줄 요약

**Slack 발췌는 Anthropic이 Rust와 유사한 의존 타입 언어 "Rattle"로 x86-64 Linux 실행 파일까지 정형 검증한다고 전하지만, WebSearch로 확인되는 건 이름이 다른 별개 프로젝트 — Claude가 Rocq로 작성한 약 1억8천만 줄의 증명이 RISC-V 바이너리를, 별도 사례로 x86 zlib 바이너리를 검증했다는 사실이다.**

## 핵심 포인트

- **Slack 발췌 주장**: Rust 유사 의존 타입 언어 Rattle로 프로그램이 명세대로 동작하는지 x86-64 Linux 실행 파일 수준까지 정형 검증, AnTT로 함수 조건을 기술해 호출자가 벡터 인덱스 유효성을 증명하면 실행 중 경계 검사를 생략할 수 있다는 설명.
- **교차확인된 실제 사실**: Anthropic·Theorem이 작성한 Rocq 증명 약 1억8천만 줄이 ***RISC-V로 컴파일된 바이너리***(중앙값 약 18,000개 명령어, 평균 증명 60만 줄)를 검증 — musl libc 링크, 단일 스레드 정적 바이너리에 한정.
- **x86 부분(부분 교차확인)**: 별도 사례 연구로 ***x86 컴파일 Linux 커널 zlib 바이너리***를 Claude가 생성한 x86 명령어 집합의 형식 의미론 대비 RFC 1950 스펙으로 증명했다는 기록이 있음 — 이는 이 글의 "x86 실행 파일까지" 주장과 부분적으로 부합.
- **한계(교차확인)**: 주요 증명은 단일 스레드·정적·musl 바이너리에 한정되어, ***대부분 사용자가 실제로 쓰는 멀티스레드·glibc 빌드는 다루지 않는다***.
- **의존 타입과의 관계**: 의존 타입을 이용한 x86 어셈블리 안전성 증명 자체는 2005년 Harren·Necula 논문 등 학계에 선례가 있으나, 이번 검색에서 Anthropic이 의존 타입 "언어"를 새로 만들었다는 근거는 찾지 못했다.

## 인상 깊은 문장

> "컴파일러가 중간 표현(MIR)을 기계어로 바꿔도 동작이 보존됨을 증명하며, 소스 코드를 MIR로 옮기는 프런트엔드는 정확하다고 가정함" (Slack 봇 발췌)

## 댓글

GeekNews 댓글 수는 news.hada.io 차단으로 확인하지 못했다. **출처 한계(핵심)**: "Rattle"이라는 언어명 자체가 1차 소스 어디에도 등장하지 않는다는 점에서, 이번 배치의 "GPT-Live-1.2", "Gemini Helium"과 마찬가지로 ***이름이 이 세션의 검색 범위 밖에 있거나 Slack/GeekNews 단계의 오기일 가능성***을 모두 열어둬야 한다. 다만 "Anthropic이 Claude로 대규모 정형 검증을 수행한다"는 핵심 방향성 자체는 anthropic.com의 별도 발표로 뒷받침된다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-11-18-claude-code-team-verification-approach]]와 같은 "검증을 코드로 증명한다"는 철학의 극단

[[2026-11-18-claude-code-team-verification-approach]]에서 "신뢰는 가정이 아니라 실행 결과로 증명한다"는 Claude Code 팀의 원칙을 다뤘다. 이 글(또는 그 배경이 된 실제 Anthropic 프로젝트)은 ***"실행 결과로 증명"을 코드 리뷰 수준이 아니라 수학적 정형 증명 수준까지 밀어붙인 극단***이다 — 같은 회사가 신뢰 구축 철학을 일상 코드 리뷰부터 컴파일러 수준 증명까지 일관되게 적용하고 있다는 그림이 보인다.

## 호스피탈리티 / CRS 적용 포인트

**멀다**: x86 바이너리 정형 검증은 CRS/PMS 같은 비즈니스 애플리케이션 개발과 거리가 먼 연구 영역이다. 다만 "AI가 작성한 증명이라도, 범위를 명시하고(단일 스레드·특정 libc) 그 밖은 커버하지 않는다고 정직하게 밝힌다"는 Anthropic의 태도는, 사내에서 AI가 생성한 테스트·검증 결과를 보고할 때 ***커버리지 범위를 명확히 하라***는 원칙으로 가볍게 참고할 수 있다.

## 연관 자료

- [[2026-11-18-claude-code-team-verification-approach]] — "신뢰는 실행 결과로 증명한다"는 같은 철학의 코드 리뷰 버전

## 한 달 뒤 회고

*(2027-01-19 즈음 — "Rattle"이라는 이름이 실제로 존재했는지, Anthropic 공식 블로그에서 x86 검증 범위에 대한 더 자세한 공지가 나왔는지 점검.)*

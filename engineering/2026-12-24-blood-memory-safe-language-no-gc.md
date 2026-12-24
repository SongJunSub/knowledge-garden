---
title: "Blood — OpenCode 개발사 Anomaly가 만든 가비지 컬렉터 없는 메모리 안전 시스템 언어, '알려진 격차'까지 공개한 얼리 프리알파"
source_title: "Blood"
source_url: "https://github.com/anomalyco/blood"
source_name: "GitHub (anomalyco/blood)"
referrer_url: "https://news.hada.io/topic?id=39535"
published_at: "2026-12-22 (RuntimeWire 보도 기준, GitHub wiki와 날짜 불일치)"
summarized_at: "2026-12-24"
category: "engineering"
tags: ["systems-programming", "memory-safety", "garbage-collector", "webassembly", "opencode"]
---

# Blood

> 출처: [Blood](https://github.com/anomalyco/blood) (GitHub, Anomaly) · GeekNews 경유 · 정리일 2026-12-24
>
> **출처 한계.** news.hada.io 차단. 다만 GitHub 저장소/위키는 직접 WebFetch로 확인했다 — 이번 배치 중 원문 직접 확인에 성공한 몇 안 되는 건이다. 다만 ***출시 시점 자체가 출처마다 다르다***: RuntimeWire는 "12월 22일 컴파일러·표준 라이브러리 공개(Apple Silicon·Linux용 첫 공개 프리알파)"라고 보도했지만, GitHub 위키 페이지는 "전체 컴파일러·표준 라이브러리 소스는 다음 주 공개"라고 적혀 있다 — 어느 쪽이 최신인지 확정하지 못했다.

## 한 줄 요약

**OpenCode(오픈소스 코딩 에이전트)를 만드는 Anomaly가 내놓은 시스템 프로그래밍 언어로, 가비지 컬렉터도 명시적 라이프타임 표기도 없이 컴파일 시점에 소유권을 검사하지만, GitHub 위키 스스로 소유권 검사기에 "알려진 격차(known gaps)"가 있다고 밝힌다 — 완성보다 투명성을 택한 얼리 프리알파.**

## 핵심 포인트

- 네이티브 코드와 WebAssembly로 컴파일되며, `move`(값 이동)·`mut`(가변 참조) 키워드로 소유권을 표현한다.
- 함수가 쓰는 파일 시스템·시계 같은 서비스를 `needs { ... }` 절로 선언하고, 컴파일러가 호출 대상을 컴파일 시점에 해석한다 — 테스트에서는 `provide { ... }`로 다른 구현으로 교체할 수 있다(Slack 발췌의 "증분 검사" 주장과 일치).
- GitHub 위키는 ***소유권 검사기에 알려진 격차가 있다고 명시***하고 자세한 내용은 SECURITY.md를 보라고 안내한다 — Slack 발췌의 "컴파일 시점에 메모리 소유권을 검사"라는 설명만으로는 알 수 없는 중요한 단서다.
- 암호화와 TLS는 ***감사를 받지 않았으므로 프로덕션에 쓰지 말라***는 경고가 공식 위키에 적혀 있다.
- 1.0 이전에는 ***하위 호환성을 보장하지 않는다***고 명시된 얼리 프리알파 단계다.
- HN 커뮤니티 일부는 "이 화제성이 사실상 OpenCode 광고"라는 반응을 보였다 — 사실이 아니라 의견이므로 그대로 옮긴다.

## 인상 깊은 문장

> "no garbage collector, no explicit lifetime parameters" (저장소 설명, 소유권 검사는 컴파일 시점)

## 댓글

hada 댓글 수 확인 불가(원문 차단). HN 코멘트 중 "OpenCode 광고" 비판이 있었다는 점만 2차 출처로 확인.

## 내 생각 · 적용점

핵심 전이는 [[2026-12-21-go-vs-rust-compile-memory-concurrency]]·[[2026-12-10-zig-c-rust-go-which-language-for-which-job]]과의 연결이다 — 두 노트가 공통으로 세운 원칙("언어 선택은 취향이 아니라 기존 코드베이스·하드웨어 제약부터 소거")을 Blood에도 그대로 적용하면, "GC 없이 Rust 같은 안전성"이라는 매력적인 조합보다 먼저 봐야 할 건 ***"알려진 격차"가 구체적으로 뭔지, 그리고 암호화·TLS처럼 보안이 중요한 경로에 아직 못 쓴다는 제약***이다. 새 언어의 매력적인 설계 철학과 "프로덕션 준비 상태"는 별개로 평가해야 한다는 반복되는 교훈.

## 호스피탈리티 / CRS 적용 포인트

멀다(제한적). 신규 언어 채택은 CRS처럼 안정성이 중요한 도메인에서 쓸 단계가 전혀 아니다. 다만 "서비스(service) 의존성을 `needs`로 명시하고 테스트에서 `provide`로 교체한다"는 설계 패턴 자체는 CRS 내부 모듈의 의존성 주입·테스트 전략을 설계할 때 참고할 만한 아이디어다.

## 연관 자료

- [[2026-12-21-go-vs-rust-compile-memory-concurrency]] — 컴파일 시점 안전성 보장이라는 같은 축, Rust와의 직접 비교 대상.
- [[2026-12-10-zig-c-rust-go-which-language-for-which-job]] — "언어 선택은 제약 소거부터" 원칙의 출처.

## 한 달 뒤 회고 (2027-01-24)

전체 컴파일러·표준 라이브러리가 실제로 공개됐는지, "알려진 격차"의 구체적 내용(SECURITY.md)이 공개돼 실무 위험도를 가늠할 수 있는지 확인.

---
title: "ESLint를 Rust로 다시 쓰지 않는 이유 (Nicholas Zakas, GeekNews 경유) — 전면 재작성이 아니라 유지보수 여력이 진짜 제약이다"
source_title: "ESLint를 Rust로 다시 작성하지 않는 이유는?"
source_url: "https://news.hada.io/topic?id=38435"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38435"
published_at: "2026-12-06 (Slack 공유일 기준 추정)"
summarized_at: "2026-12-06"
category: "engineering"
tags: ["eslint", "rust", "rewrite", "maintainer-capacity", "javascript", "출처한계"]
---
# ESLint를 Rust로 다시 쓰지 않는 이유 (Nicholas Zakas, GeekNews 경유) — 전면 재작성이 아니라 유지보수 여력이 진짜 제약이다
> 출처: [ESLint를 Rust로 다시 작성하지 않는 이유는?](https://news.hada.io/topic?id=38435) (GeekNews 경유) · 정리일 2026-12-06

## 한 줄 요약

**ESLint 창시자 Nicholas Zakas는 "Rust가 더 빠르다"는 기술적 이유가 아니라, "전임 유지관리자 없이 여가 시간으로만 운영되는 팀에 전면 재작성을 병행할 여력이 없다"는 조직 역량 이유로 전면 Rust 재작성을 피하고, 대신 기존 JavaScript 코드의 성능 개선과 일부 핫패스만 Rust/NAPI로 옮기는 점진적 경로를 택했다.**

## 핵심 포인트

- ESLint 유지관리자 nzakas는 팀의 작업 여력과 JavaScript 플러그인 생태계를 고려하면 ***Rust 전면 재작성보다 기존 JavaScript 코드의 성능 개선***이 현실적인 경로라고 판단함
- ESLint에는 ***전임 유지관리자가 없으며, 모두 여가 시간에 기여***하므로 기존 유지보수와 전면 재작성을 병행할 여력이 없음
  - 가장 활발한 팀원도 주당 약 10시간을 투입하고, 대부분은 그보다 훨씬 적게 작업함
  - AI를 사용하더라도 전면 재작성에는 상당한 작업과 조율, 검증이 필요함
- Rust 전환은 JavaScript와 TypeScript에 전문성을… (이후 발췌 끊김, 핵심 결론은 확보됨)

## 인상 깊은 문장

> "가장 활발한 팀원도 주당 약 10시간을 투입하고, 대부분은 그보다 훨씬 적게 작업함" (Slack 발췌 재인용) — 전면 재작성 논쟁이 흔히 "어떤 언어가 빠른가"로 흐르지만, 실제 결정 변수는 "그 재작성을 누가, 얼마나 지속적으로 끝낼 수 있는가"라는 점을 가장 직접적으로 보여주는 문장이다.

## 댓글

hada.io 원문 댓글 수·HN/Lobsters 큐레이션 여부 미확인(원문 접속 차단, `news.hada.io` ENOTFOUND). **WebSearch 교차확인**: Zakas 본인의 2022년 "complete rewrite" 제안과 ESLint의 2024년 공식 블로그("What's coming next for ESLint")를 찾았다. 두 자료 모두 "핵심은 vanilla JS로 유지하되, 파일시스템·성능에 민감한 일부만 Rust 기반 NAPI 모듈이나 WebAssembly로 옮기는 선택지를 검토했다"는 취지로, Slack 발췌의 "전면 재작성 대신 기존 코드 성능 개선"이라는 결론과 방향이 일치한다. 다만 이번 Slack 공유가 그 2022~2024년 논의의 재조명인지, 2026년의 새로운 발언인지는 발췌만으로 특정하지 못했다 — 날짜가 명확한 1차 자료(GitHub discussion #16557 또는 2026년 발언 원문)를 직접 확인하지는 못했다는 점을 출처 한계로 남긴다.

## 내 생각 · 적용점

- **전이 1 — "재작성 비용 대비 줄어드는 오류/성능 비중을 먼저 계산하라"는 원칙의 또 다른 데이터 포인트**: [[2026-12-01-hancom-why-rewrite-in-rust]]는 Rust 재작성을 "학습 비용·빌드 시간·검증 비용과 실제로 줄어드는 오류 비중을 저울질하는 의사결정"으로 틀 지었다. ESLint 사례는 그 저울질에서 "팀 역량(주당 10시간 미만의 여가 기여)"이라는, 기술적 비용보다 훨씬 압도적인 변수가 등장한 경우다. 기술 부채 해소 능력 자체가 유지관리자 수에 종속된다는 걸 보여준다.
- **전이 2 — 전면 재작성 대신 "느린 부분만" 옮기는 선택은 이 가든이 이미 여러 번 본 패턴**: [[2026-11-23-fast-anything-rewrite-slow-5-percent]]가 "전체를 재작성하지 말고 느린 5%만 검증 가능하게 교체하라"고 했던 원칙과 정확히 같은 결이다. ESLint의 "핫패스만 Rust/NAPI"도 결국 같은 전략이며, [[2026-10-24-software-slow-bad-design-not-slow-language]]가 짚은 "언어보다 설계(여기서는 조직 역량)가 진짜 병목"이라는 관찰과도 포개진다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 온다 CRS 코드베이스를 전면 재작성(언어·프레임워크 전환)할지 고민할 때, "기술적으로 더 낫다"는 이유보다 먼저 "이 전면 재작성을 끝까지 책임지고 유지보수할 사람이 실제로 몇 명, 주당 몇 시간을 쓸 수 있는가"를 1차 판단 기준으로 세우는 원칙은 그대로 옮길 수 있다. 오픈소스 여가 기여라는 극단적 제약은 다르지만, "팀 역량이 재작성 여력의 상한선"이라는 구조는 사내 레거시 모듈에도 동일하게 적용된다.

## 연관 자료

- [[2026-12-01-hancom-why-rewrite-in-rust]] — Rust 재작성 의사결정 기준(학습·빌드·검증 비용 대비 오류 비중)이라는 같은 축, ESLint는 거기에 "팀 역량"이라는 변수를 더한 사례
- [[2026-11-23-fast-anything-rewrite-slow-5-percent]] — "전면 재작성 대신 느린 부분만" 같은 전략의 또 다른 도구 사례
- [[2026-10-24-software-slow-bad-design-not-slow-language]] — 언어보다 설계(조직 역량 포함)가 진짜 병목이라는 같은 관찰

## 한 달 뒤 회고

2027-01-06 즈음 — `news.hada.io` 접근이 가능해지거나 1차 자료(GitHub discussion, Zakas 본인 글)를 찾으면 이 발언이 2022~2024년 논의의 재인용인지 2026년 새 발언인지 확정한다.

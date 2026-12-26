---
title: "Ruby 4.1.0 정식 출시 — 추측성 preview 수치가 전부 확인됐고, 진짜 하이라이트는 Ractor별 GC 8.6배였다"
source_title: "Ruby 4.1.0 Released"
source_url: "https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/"
source_name: "ruby-lang.org 공식 릴리스 공지 직접 확인"
referrer_url: "https://news.hada.io/topic?id=39682"
published_at: "2026-12-25"
summarized_at: "2026-12-26"
category: "engineering"
tags: ["ruby", "zjit", "ractor", "garbage-collection", "runtime-internals", "pqc"]
---

# Ruby 4.1.0 정식 출시 — preview 수치가 전부 확인됐고, 진짜 하이라이트는 Ractor별 GC였다

> 출처: [Ruby 4.1.0 Released](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/) (ruby-lang.org 공식 공지, 직접 확인) · GeekNews 경유([id=39682](https://news.hada.io/topic?id=39682)) · 정리일 2026-12-26

## 한 줄 요약

**[[2026-12-22-ruby-4-1-memory-usage-reduction]]에서 출처 불명으로 남겨뒀던 preview2 수치(railsbench 96MB, 작은 해시 160→64바이트)가 공식 릴리스 공지로 전부 확인됐고, 정작 이번 릴리스의 진짜 하이라이트는 메모리가 아니라 Ractor별 독립 GC로 JSON 파싱 벤치마크가 8.6배 빨라진 것이었다.**

## 핵심 포인트

- **메모리(검증 완료)**: railsbench에서 Ruby 4.1은 96MB 사용, Ruby 4.0 대비 ***16% 감소*** — 지난 노트가 Slack 발췌만으로 남겨뒀던 "96MB" 숫자가 공식 공지로 그대로 확인됨. 작은 해시도 160→64바이트로 동일하게 확인.
- **ZJIT 프로덕션 투입**: rubybench 기준 마이크로벤치마크 제외 49개 중 30개에서 YJIT보다 빠르지만, ***실제 앱에 가까운 16개에서는 평균 약 3% 느림*** — "빠르다"는 한 줄 홍보 문구 뒤에 숨은 트레이드오프를 공식 공지가 직접 공개.
- **Ractor별 독립 GC(진짜 하이라이트)**: 기본 GC가 Ractor마다 독립 실행되어(Feature #22227) 다른 Ractor를 멈추지 않음 — JSON 파싱 워커 16개 벤치마크에서 Ruby 4.0은 8.27초, Ruby 4.1은 0.96초로 ***8.6배*** 빨라졌고, 워커 8개 이상에서는 포크 방식보다도 빠름. `Ractor.new`의 "experimental" 경고도 이번에 사라짐.
- **시작 시간**: error_highlight·did_you_mean·syntax_suggest를 부팅 시가 아니라 ***에러 발생 시점***에 지연 로드(Feature #21951)해 단축 — Slack 발췌의 "114ms→30ms" 수치는 공식 공지 본문에서 재확인하지 못함(세부 수치는 공지에 없고 Windows `sleep` 지연 단축만 수치로 제시됨 — 15.6ms→1.5ms).
- **양자내성암호(PQC) 표준 탑재**: OpenSSL 3.5 이상에서 ML-KEM·ML-DSA·SLH-DSA를 표준 라이브러리 전반에서 사용 가능, RubyGems는 ML-DSA로 gem 서명 — AI 릴리스 러시에 가려 묻히기 쉬운 변화지만 암호 전환 타임라인에서는 비중 있는 항목.
- **호환성 변경**: Ractor는 다른 Ractor가 소유한 클래스를 수정할 수 없고, `ObjectSpace._id2ref` 제거, `Regexp`·`Symbol#to_s` 반환값이 frozen으로 바뀜 — 기존 코드가 조용히 깨질 수 있는 지점들.

## 인상 깊은 문장

> "Workloads with 8+ workers now run faster than fork-based parallelism." — ruby-lang.org 공식 릴리스 공지(WebFetch 직접 확인, 원문 축약)

## 댓글

- hada 댓글 수는 news.hada.io 접속 차단(ENOTFOUND)으로 **확인 불가**.
- HN/Lobsters 큐레이션 여부는 이번 조사에서 확인하지 못함.
- **정직성 노트**: 이 글 자체는 공식 1차 소스로 전부 확인돼 출처 한계가 거의 없다. 다만 Slack 발췌의 "114ms→30ms 시작 시간 단축" 수치만은 공식 공지 본문에서 재확인하지 못했다는 점을 분명히 남긴다(공지에는 다른 수치만 있음).

## 내 생각 · 적용점

- **[[2026-12-22-ruby-4-1-memory-usage-reduction]]의 후속 검증**: 그 노트는 "ruby-core 메일링 리스트가 오히려 4.0의 메모리 증가를 다루고 있어 96MB 주장과 어떻게 양립하는지 원문을 봐야 판단 가능하다"고 판단을 보류해뒀다. 이번 공식 공지로 ***preview2 숫자가 정식 릴리스에 그대로 반영됐다***는 사실이 확인됐다 — 두 노트를 합치면 "소문(preview, 출처 불명) → 공식 확인(release notes)"이라는 검증 흐름 하나가 완성된다.
- **GC 설계의 단위가 프로세스에서 Ractor로 내려감**: Ractor별 독립 GC는 멀티코어 활용을 "별도 프로세스 포크"가 아니라 "언어 런타임 내부의 격리된 힙"으로 옮기는 방향이다. 포크보다 빠르다는 건 공유 메모리 오버헤드를 줄였다는 뜻 — 멀티테넌트 백엔드에서 "프로세스 격리 vs 경량 격리" 트레이드오프를 다시 생각하게 만든다.
- **ZJIT의 정직한 트레이드오프 공개**: "실제 앱에서는 3% 느릴 수 있다"를 공식 공지가 숨기지 않고 밝힌 점은, 지난 며칠 정리한 여러 벤더 발표(1.0 태그, 전신 모델 프리뷰 등)의 과장 패턴과 대조된다 — 오픈소스 언어 런타임 공지가 벤더 마케팅보다 더 정직한 사례로 기억해둘 만하다.

## 호스피탈리티 / CRS 적용 포인트

멀다(제한적). 온다 CRS 스택이 Ruby 기반이 아니라면 이 릴리스를 직접 도입할 일은 없다. 다만 "동시성 단위를 프로세스가 아니라 언어 런타임의 경량 격리 단위로 내리면 멀티코어 활용이 개선된다"는 원칙은, 향후 멀티테넌트 예약 처리 파이프라인의 격리 전략을 검토할 때 참고할 수 있는 일반 원칙 정도로만 남긴다.

## 연관 자료

- [[2026-12-22-ruby-4-1-memory-usage-reduction]] — preview2 단계에서 출처 불명으로 남겨둔 메모리 수치의 정식 확인판(후속).
- [[2026-12-21-go-vs-rust-compile-memory-concurrency]] — 언어별 메모리/동시성 설계 철학 비교의 연장선.

## 한 달 뒤 회고

- 2026-01-26 즈음: ZJIT 프로덕션 채택 사례가 늘었는지, Ractor별 GC가 실제 Rails 애플리케이션에서 보고되는지 확인.

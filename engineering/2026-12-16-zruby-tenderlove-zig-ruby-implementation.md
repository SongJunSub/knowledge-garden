---
title: "ZRuby, Ruby 코어 개발자 tenderlove가 Zig로 새로 짜는 Ruby — 속도를 위해 동적 기능을 '언어 수준에서' 포기하는 트레이드오프"
source_title: "tenderlove/zruby: A Ruby implementation in Zig"
source_url: "https://github.com/tenderlove/zruby"
source_name: "GitHub(tenderlove), Hacker News(id=50844396) · GeekNews(id=39069) 경유"
referrer_url: "https://news.hada.io/topic?id=39069"
published_at: "확인 불가(README만으로는 최초 공개일 특정 안 됨)"
summarized_at: "2026-12-16"
category: "engineering"
tags: ["ruby", "zig", "compiler", "language-design", "tenderlove", "ractor", "rbs", "performance"]
---

# ZRuby, Ruby 코어 개발자 tenderlove가 Zig로 새로 짜는 Ruby

> 출처: [tenderlove/zruby](https://github.com/tenderlove/zruby) (GitHub) · Hacker News [ZRuby: A Ruby implementation written in Zig](https://news.ycombinator.com/item?id=50844396) · Slack `#개발-뉴스-dev-news`(GeekNews id=39069) 경유 · 정리일 2026-12-16
> **출처 한계**: `news.hada.io`·`news.ycombinator.com`이 이 세션에서 egress 차단돼 GeekNews 토픽 페이지와 HN 댓글 원문은 직접 읽지 못했다. 대신 **GitHub 저장소 README는 WebFetch로 직접 확인**했으므로 프로젝트 목표·현재 상태·제한사항·로드맵은 1차 소스 기준이다. HN 포인트는 WebSearch 결과 스니펫에서 "233~250점대"로 언급됐으나 정확한 점수·댓글 수·논조는 교차확인하지 못했다.

## 한 줄 요약

**Ruby/Rails 코어 개발자 Aaron Patterson(tenderlove)이 Prism 파서와 MMTk GC 위에 Zig로 새 Ruby 구현체 ZRuby를 만들고 있다 — 원래는 ZJIT(Ruby 4.0에 들어간 JIT)를 만들기 전 컴파일러 기법을 실험하려고 시작한 프로젝트인데, "드물게 쓰이는 동적 기능은 과감히 포기하고 흔한 코드·관용구만 완벽히 지원"하는 언어 수준의 트레이드오프로 대규모 애플리케이션에서의 고속 실행을 노린다.**

## 핵심 포인트

- **출발점이 JIT의 부산물** — ZRuby는 ZJIT(Ruby 4.0 공식 JIT)에 들어갈 컴파일러 기법을 미리 실험하려는 목적으로 시작됐다. 사이드 프로젝트가 ***별도의 전체 Ruby 구현체***로 커졌다.
- **호환성이 아니라 트레이드오프가 설계 원칙** — "최대한 호환"이 아니라 ***드물게 쓰는 기능은 의도적으로 깬다***는 게 핵심이다. 문자열 리터럴 기본 frozen, `Time` 객체 기본 frozen, 대부분의 내장 메서드(`Integer#+` 등) 재정의 금지(`ZRUBY_RELAXED=1`로 완화 가능), `eval`/`binding`의 별칭 호출 불가 등 CRuby와 다른 지점을 README에 명시적으로 나열한다.
- **동시성 모델** — 전역 VM 잠금(GVL) 없이 ***그린 스레드 + kqueue/epoll 논블로킹 IO***, 그리고 Ractor로 진짜 CPU 병렬성을 지원한다. 단, 정규식 매칭 중에는 Onigmo의 버퍼 고정 요구 때문에 해당 Ractor의 모든 그린 스레드가 블록된다는 구체적 한계도 README가 자백한다.
- **정적 보장 장치** — RBS 타입 주석을 선택이 아니라 ***강제***로 쓴다. 타입 검사 실패는 rescue 불가능한 치명적 오류가 된다. 빌트인 클래스는 "신뢰됨"으로 취급해 몽키패치를 최적화 시 무시한다.
- **현재 진행도가 정직하게 공개됨** — CRuby의 btest는 알려진 실패 7건을 빼고 통과, `ruby/spec` 약 3,790개 중 약 2,970개가 CI에서 실행된다. ***"CRuby보다 느리다"는 것도 README가 스스로 인정***한다. 개발 환경은 macOS arm64, CI는 x86_64 Linux까지만 확인됐고 다른 플랫폼은 미지원 가능성이 크다.
- **4단계 로드맵** — ①대규모 앱 호환성 확보 → ②인라이닝·GVN 등 최적화 컴파일러 → ③gem/앱 전체를 컴파일 단위로 삼는 AOT + 추측성 JIT → ④컴파일러 인식 FFI 등 생태계 완성. 지금은 명백히 1단계다.

## 인상 깊은 문장

> "흔히 쓰는 코드와 관용구는 매우 잘 지원하고, 드물게 쓰이는 기능은 지원하지 않는 것을 기대치로 제시한다." (GitHub README 요약)
> 호환성 100%를 포기하겠다고 README 맨 앞에서 선언하는 구현체는 흔치 않다. "빠른 서브셋"이 아니라 "다른 언어"가 될 각오를 전제로 한다.

## 댓글

**hada 댓글 수는 egress 차단으로 확인 못 했다.** HN에는 "ZRuby: A Ruby Implementation in Zig" 제목으로 올라와 WebSearch 스니펫 기준 233~250점대로 언급되지만, 정확한 점수·댓글 수·논조(성능 회의론 vs 설계 호응)는 교차확인하지 못했다 — 추정치를 사실처럼 쓰지 않는다.

## 내 생각 · 적용점

- **[[2026-11-06-github-copilot-runtime-rust-migration]]** — "성능을 위해 런타임을 다른 언어로 다시 쓴다"는 동기는 같지만 결이 다르다. GitHub Copilot 사례는 ***기존 기능을 그대로 유지하며*** Node.js 의존성만 걷어낸 이식이었고, ZRuby는 애초에 ***기능 일부를 포기하는 걸 전제***로 삼는다 — "느려도 호환"과 "빨라지려면 호환을 깬다" 두 전략의 대조로 읽을 수 있다.
- **핵심 전이**: 이 가든에 쌓인 "AI 시대 언어 설계" 계열 글([[2026-12-15-armin-ronacher-language-for-agents-blood]] 등)은 에이전트가 에이전트를 위해 언어를 만드는 쪽이었다면, ZRuby는 그와 무관하게 ***사람이 사람을 위해 기존 언어의 트레이드오프 공간을 다시 그리는*** 전통적 시도라 직접 연결은 과하다 — 다만 "범용 호환성을 버리고 목적에 맞춰 언어 표면을 좁힌다"는 설계 철학만 참고로 남긴다.
- README가 "느리다"·"플랫폼 미지원"·"실험적 C 확장"을 숨기지 않고 로드맵 1단계임을 분명히 한 점은, 이 가든에서 반복적으로 강조해온 "PASS만 보고하지 않는" 정직성 기준과 같은 결이다.

## 호스피탈리티 / CRS 적용 포인트

멀다. ZRuby는 범용 프로그래밍 언어 런타임 구현체로, CRS/PMS 같은 B2B 호스피탈리티 시스템이 당장 가져다 쓸 요소가 없다. 다만 "레거시 전체를 한 번에 바꾸지 않고 자주 쓰는 경로만 먼저 최적화하고 드문 경로는 명시적으로 깨진 것으로 표시한다"는 **단계적 트레이드오프 공개 원칙**은, CRS 마이그레이션에서 "핵심 예약 플로우부터 신규 아키텍처로 옮기고 희귀 엣지케이스는 당분간 미지원으로 명시한다"는 식으로 전이해볼 수 있는 정도다.

## 연관 자료

- [[2026-11-06-github-copilot-runtime-rust-migration]] — 같은 "성능을 위한 런타임 재작성" 동기, 다른 전략(호환 유지 vs 호환 포기).
- [[2026-12-15-armin-ronacher-language-for-agents-blood]] — 같은 시기 등장한 또 다른 "언어 설계 재검토" 글이지만 대상(에이전트 vs 사람)이 달라 느슨한 연결.

## 한 달 뒤 회고

- 2026-01-16 즈음: news.ycombinator.com 접속이 가능해지면 HN 댓글의 실제 포인트·논조(성능 회의론이 우세한지)를 확인.
- ZRuby가 1단계(대규모 앱 호환성)를 벗어나 벤치마크 수치를 공개했는지 GitHub 저장소를 다시 확인.

---
title: "RSCode, AI 에이전트가 Rust로 재구현한 VS Code(GeekNews 경유, 실제 저장소는 VSRustium·GitHub 직접 확인) — 442개 구성 요소가 1:1로 들어맞고, 콜드 스타트는 12.6초에서 1.9초로 줄었다"
source_title: "VSRustium (rokartur/vsrustium)"
source_url: "https://github.com/rokartur/vsrustium"
source_name: "GitHub (WebFetch 원문 확인)"
referrer_url: "https://news.hada.io/topic?id=38917"
published_at: "원문 미확인(README 기준 작업 기간 2026-11-23~2026-12-11)"
summarized_at: "2026-12-14"
category: "engineering"
tags: ["ai-agent-rewrite", "rust", "gpui", "vscode", "benchmark", "developer-tools"]
---

# RSCode, AI 에이전트가 Rust로 재구현한 VS Code(GeekNews 경유, 실제 저장소는 VSRustium·GitHub 직접 확인)

> 출처: [VSRustium (rokartur/vsrustium)](https://github.com/rokartur/vsrustium) (GitHub, WebFetch 원문 확인) · [GeekNews](https://news.hada.io/topic?id=38917) 경유 · 정리일 2026-12-14

> **출처 한계**: GeekNews(news.hada.io)는 이 세션에서 WebFetch ENOTFOUND로 막혀 원문 게시글의 제목·댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. Slack 발췌는 프로젝트명을 "RSCode"로 표기했지만, WebSearch·GitHub 직접 확인 결과 실제 저장소명은 **VSRustium**(작성자 rokartur)이다 — GeekNews가 제목을 의역·축약했을 가능성이 있어 혼동하지 않도록 둘 다 밝혀둔다.

## 한 줄 요약

**VSRustium은 VS Code 1.148.0(이후 1.150.0 기준 비교)의 워크벤치·편집기·서비스를 Rust+GPUI 네이티브 앱으로 통째로 재구현한 프로젝트로, AI 에이전트가 거의 2,000세션·145,096회 모델 호출로 만들었다고 README에 명시한다. 벤치마크상 VS Code 소스 폴더(21,627개 파일) 기준 준비 완료 시간이 12.6초→1.9초, 최대 메모리가 1,153MiB→199MiB로 줄었다.**

## 핵심 포인트

- **이식 범위** — README는 전체 633개 항목 중 442개가 VS Code 1.150.0과 ***1:1로 일치***하고 나머지가 100% 완료됐다고 밝히며, AI 기능·Microsoft 서비스·텔레메트리·원격 기능 등 156개는 ***의도적으로 제외***했다고 명시한다.
- **벤치마크(Mac Studio M1 Max, 5회 중앙값)** — 같은 VS Code 소스 폴더를 열 때 "준비 완료(CPU 안정)"까지 VS Code 1.150.0은 12.6초, VSRustium은 ***1.9초***. 최대 메모리 footprint는 1,153MiB → 199MiB로 줄었다. 비교 대상에 Zed 1.32.0도 포함돼 2.7초·326MiB로 중간 위치다.
- **AI 저작 규모를 스스로 공개** — README는 2026-11-23~12-11 사이 코디네이터·서브에이전트가 ***1,997세션, 모델 호출 145,096회, 비용 약 $10,434***를 썼다고 명시한다. 흔한 "AI가 다 짰다"는 홍보 문구가 아니라 구체적 비용·세션 수를 공개한 드문 사례다.
- **기존 확장 생태계 호환** — 기존 VS Code 확장은 ***수정 없이 Bun 기반 확장 호스트***에서 실행되며 Open VSX(및 다른 갤러리)를 통해 설치할 수 있다. 라이선스는 Apache-2.0이고 원본 VS Code의 MIT 고지는 NOTICE.txt에 유지된다. Microsoft와는 제휴 관계가 아니다.

## 인상 깊은 문장

> "442 out of 633 components match VS Code 1.150.0 1:1" — VSRustium README (WebFetch 원문 확인, 의미 그대로 재구성 인용)

## 댓글

GeekNews 원문 댓글 수·HN/Lobsters 큐레이션 여부는 WebFetch 차단으로 확인하지 못했다. 대신 **`github.com/rokartur/vsrustium` 저장소 README를 WebFetch로 직접 열어** 벤치마크 수치·이식 범위·AI 세션 비용을 1차 확인했다. 다만 README의 벤치마크·비용 수치는 ***프로젝트 스스로가 공개한 자체 측정치***이며 제3자 재현 검증은 없다 — "AI가 462세션으로 만들었다"는 Slack 발췌는 실제 README의 1,997세션과 달라, Slack 요약 단계에서 숫자가 와전됐을 가능성이 있다(이 노트는 README 원문 수치를 채택).

## 내 생각 · 적용점

### 핵심 전이 1 — GPUI가 "에디터의 부속 엔진"에서 "범용 네이티브 UI 프레임워크"로 반복 입증되고 있다

[[2026-12-11-zed-gpui-standalone-repository]]는 Zed의 GPUI가 독립 저장소로 분리돼 에디터 바깥에서도 쓰이는 흐름을 다뤘고, [[2026-11-16-dbdelve-rust-gpui-database-client]]는 DB 클라이언트에 GPUI를 재사용한 사례였다. VSRustium은 같은 프레임워크로 ***VS Code라는 압도적으로 큰 애플리케이션 전체***를 재구현했다는 점에서, "GPUI로 무엇까지 만들 수 있는가"의 상한선을 다시 끌어올리는 세 번째 데이터 포인트다.

### 핵심 전이 2 — "AI가 다 만들었다"의 증거 수준이 달라지고 있다

비용·세션 수·모델 호출 횟수를 구체적으로 공개한 점은, 이 가든이 반복해서 경계해온 "검증 없는 벤더/개인 주장"(예: OpenAI abc 추측 증명류) 문제에 대한 ***반례에 가까운 좋은 선례***다. 다만 벤치마크 자체는 여전히 자체 측정이라 비교 기준은 똑같이 적용된다 — "구체적 숫자를 공개하는 것"과 "제3자가 재현하는 것"은 다른 신뢰 단계라는 점을 분리해서 봐야 한다.

## 호스피탈리티 / CRS 적용 포인트

**멀다.** 에디터/IDE 재구현 자체는 온다의 CRS 제품과 직접 접점이 없다. 다만 "거대한 기존 애플리케이션을 AI 에이전트가 처음부터 다시 짜는 것이 메모리·시작시간 같은 구체적 지표로 실제 이득을 낼 수 있다"는 증거 사례로서, 레거시 PMS/CRS 모듈을 재작성할지 판단할 때 참고할 만한 "대규모 AI 재작성의 실측 사례" 축적 정도로만 남겨둔다.

## 연관 자료

- [[2026-12-11-zed-gpui-standalone-repository]] — 같은 GPUI 프레임워크가 에디터 밖에서 재사용되는 선행 사례
- [[2026-11-16-dbdelve-rust-gpui-database-client]] — GPUI를 DB 클라이언트에 재사용한 또 다른 선행 사례

## 한 달 뒤 회고

*(2027-01-14 즈음 — VSRustium이 1.150.0 이후 버전(의도적으로 제외한 AI 기능·원격 기능)까지 따라잡았는지, 제3자가 벤치마크를 재현했는지, Microsoft나 커뮤니티의 반응이 있었는지 확인.)*

---
title: "Cloudflare CLI (cf) 1.0 정식 출시(GeekNews 경유, Cloudflare 공식 블로그 교차확인) — 베타 3개월 만에 Wrangler의 후계자가 됐다"
source_title: "Cloudflare CLI (cf) 1.0 정식 출시"
source_url: "https://news.hada.io/topic?id=38665"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38665"
published_at: "2026-12-10"
summarized_at: "2026-12-10"
category: "engineering"
tags: ["cloudflare", "cli", "developer-tools", "wrangler", "agentic-cli"]
---
# Cloudflare CLI (cf) 1.0 정식 출시(GeekNews 경유, Cloudflare 공식 블로그 교차확인) — 베타 3개월 만에 Wrangler의 후계자가 됐다

> 출처: [Cloudflare CLI (cf) 1.0 정식 출시](https://news.hada.io/topic?id=38665) (GeekNews) · 정리일 2026-12-10

## 한 줄 요약

**Cloudflare가 전체 API를 다루는 에이전트 친화적 CLI `cf`를 1.0으로 정식 출시했다. 2,900개 이상의 명령, JSON 출력과 표준 오류 분리, TypeScript 설정(`cloudflare.config.ts`)으로 대화형 작업과 셸 파이프라인, 코딩 에이전트를 함께 지원하며, Wrangler는 이제 `cf`로 넘어가는 다리 역할만 남는다.**

## 핵심 포인트

- **API 스키마에서 생성한 2,900개+ 명령** — Cloudflare API 전체를 사람이 하나씩 CLI로 옮긴 게 아니라, API 스키마에서 자동 생성했다. 그만큼 API와 CLI의 커버리지 격차가 거의 없다.
- **JSON 출력 + 표준 오류 분리 + 요청 미리보기** — 대화형 사용(사람이 터미널에서 직접 타이핑)과 셸 파이프라인(스크립트), 코딩 에이전트(자동화) 세 가지 사용 양식을 동시에 겨냥한 설계다. 요청을 실제로 보내기 전에 미리보기를 제공하는 것도 에이전트가 실행 전에 부작용을 검토할 수 있게 하는 장치다.
- **`cloudflare.config.ts`로 설정을 코드로** — 설정을 TypeScript로 작성·검증할 수 있고, Worker 타입과 연동되며 모드별 분기로 환경별 설정 중복을 줄인다.
- **베타(9월 28일) → 1.0(이번 발표) 불과 약 2개월** — Cloudflare 공식 체인지로그에 따르면 `cf`는 2026년 9월 28일 오픈 베타로 시작했고, 이번이 안정 버전 출시다. 이 가든은 이미 [[2026-09-30-cloudflare-cf-agentic-cli]]에서 베타 출시를 다뤘다 — 같은 도구의 후속 단계다.
- **Wrangler는 마지막 메이저 버전 이후 18개월 유지보수** — Cloudflare는 베타 종료 시 Wrangler의 마지막 메이저 버전을 `cf`로 안내하는 역할로 내놓고, 그 뒤 18개월간 Wrangler를 계속 유지보수하겠다고 밝혔다(체인지로그 기준). 급격한 단절이 아니라 전환 기간을 둔 점이 눈에 띈다.
- **Vite 8·Rolldown 통합** — Slack 발췌에 따르면 Vite 8과 Rolldown 기반 개발 환경을 통합하고 표준 빌드 산출물 체계를 정리했다(세부 내용은 원문 미확인).

## 인상 깊은 문장

> "Cloudflare는 신규 및 기존 프로젝트 모두에 `cf`를 기본 CLI로 권장함." — Slack 발췌(GeekNews 요약)

## 댓글

**원문 직접 접속 실패, Cloudflare 공식 블로그로 보강.** news.hada.io는 ENOTFOUND로 막혔지만, WebSearch로 Cloudflare 공식 발표("Introducing cf: the agentic CLI for the entire Cloudflare API", 저자 Matt "TK" Taylor·Samuel Macleod)와 다국어 번역본(한국어판 포함), 개발자 체인지로그를 교차확인했다. 다만 WebSearch 결과는 "9월 28일 오픈 베타"와 "2,900개 명령"을 확실히 확인해줬지만, **1.0 정식 출시의 정확한 날짜·버전 변경점(베타 대비 무엇이 바뀌었는지)은 검색 결과에서 찾지 못했다** — 이 부분은 Slack 발췌와 GeekNews 제목에 의존한 추정이다. Vite 8/Rolldown 통합 디테일도 원문 미확인으로 정확한 내용은 보강하지 못했다.

## 내 생각 · 적용점

### 핵심 전이 — 이 가든의 [[2026-09-30-cloudflare-cf-agentic-cli]]와 사실상 2부작

이 글은 독립된 주제가 아니라 [[2026-09-30-cloudflare-cf-agentic-cli]]에서 다룬 베타의 정식 출시다. 당시 그 노트는 "Wrangler 명령의 절반이 이미 사람이 아니라 에이전트가 친 것"이라는 통찰을 담았는데, 1.0 출시로 그 방향이 되돌릴 수 없는 기본 노선이 됐다는 뜻이다. **벤더가 자사 CLI를 설계할 때 "사람이 칠 명령"과 "에이전트가 칠 명령"을 더 이상 구분하지 않고 하나의 인터페이스로 합치는 흐름**이, 이번 달 정리한 다른 에이전트 도구 글들([[2026-12-09-github-copilot-fusion-coding-agent]] 등)과 같은 방향을 가리킨다.

## 호스피탈리티 / CRS 적용 포인트

**멀다.** Cloudflare 인프라를 직접 쓰지 않는다면 이 CLI 자체는 적용점이 없다. 다만 CRS 팀이 Cloudflare(Workers, DNS, WAF 등)를 쓰고 있다면, 코딩 에이전트에게 인프라 변경 작업을 맡길 때 "실행 전 요청 미리보기" 같은 안전장치를 갖춘 CLI를 우선 채택해야 한다는 원칙만 참고할 만하다.

## 연관 자료

- [[2026-09-30-cloudflare-cf-agentic-cli]] — 같은 도구의 베타 출시, 이 글의 직접적인 전편
- [[2026-12-09-github-copilot-fusion-coding-agent]] — 벤더가 에이전트 중심으로 도구를 재설계하는 비슷한 흐름

## 한 달 뒤 회고

*(2027-01-10 즈음 — Wrangler → cf 전환 공지가 실제로 어떻게 진행되는지, 1.0과 베타의 실질적 차이가 무엇이었는지 재확인.)*

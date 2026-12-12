---
title: "GPT-6.3 Astra 출시(GeekNews 경유, 버전명 독립 재확인 못함) — 오디오·동영상 직접 이해 + 지속 모드, '6.2'에서 또 한 세대"
source_title: "GPT-6.3 Astra 출시 - 오디오와 동영상을 직접 이해하고 장시간 작업 모드 추가"
source_url: "확인 불가"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38823"
published_at: "확인 불가"
summarized_at: "2026-12-12"
category: "ai"
tags: ["openai", "gpt-6-astra", "multimodal", "persistent-mode", "model-release"]
---
# GPT-6.3 Astra 출시(GeekNews 경유, 버전명 독립 재확인 못함)

> 출처: [GPT-6.3 Astra 출시 - 오디오와 동영상을 직접 이해하고 장시간 작업 모드 추가](https://news.hada.io/topic?id=38823) (GeekNews 경유, 원문 접속 불가) · 정리일 2026-12-12

## 한 줄 요약

**OpenAI가 코딩·시각 디자인·전문 업무 역량을 강화한 플래그십 GPT-6.3 Astra를 공개했다. 오디오와 동영상을 전사문·정지화면 대신 직접 이해해 말투·배경음·미세한 움직임-소리 관계를 파악하고, Codex·Responses API에 도입된 지속 모드(persistent mode)는 한 요청을 수 시간, 때로는 하루 넘게 독립 처리한다.**

## 핵심 포인트

- **Terminal-Bench 4.1 67.3%, 비용은 Fable 5.2의 약 10분의 1** — 벤더 자체 발표 기준 수치로, 제3자 재현은 확인하지 못함.
- **오디오·동영상 네이티브 이해** — 동영상 프레임을 함께 인코딩해 분석에 필요한 토큰·비용을 줄이면서, 전사문이나 정지 화면으로는 놓칠 수 있는 말투·배경음·움직임-소리 관계를 파악한다고 주장한다.
- **지속 모드(persistent mode)** — Codex와 Responses API에 도입, 한 요청을 수 시간~하루 넘게 독립적으로 처리한다. 문제당 최대 24시간을 부여한 내부 평가에서 수학 연구 문제·AI 하드웨어용 커널 작성 성적이 향상됐다고 밝힌다.
- **버전 번호의 신뢰도 문제** — WebSearch로는 "GPT-6.3 Astra"의 공식 출시를 독립 확인하지 못했다. 대신 2026-12-10 TestingCatalog 보도가 `reasoning.persistent`라는 새 옵션이 테스트 빌드에 등장했다고 전했을 뿐, 당시엔 "OpenAI가 모델명·날짜를 공식화한 적 없다"는 상태였다 — 오늘(12/12) GeekNews의 공식 출시 보도는 그 이틀 뒤 실제 발표로 이어진 자연스러운 흐름으로 보이나, 발표 전문은 여전히 확인하지 못했다.

## 인상 깊은 문장

> "동영상 프레임을 함께 인코딩해 분석에 필요한 토큰과 비용을 줄임" — Slack 발췌(GeekNews 요약)

## 댓글

**원문 이중 차단.** news.hada.io·openai.com 둘 다 WebFetch로 ENOTFOUND. WebSearch로는 "GPT-6 Astra"(2026년 9월 출시, Daybreak 프로그램 경유)까지만 확인되고, "GPT-6.3"이라는 버전 번호는 2026-12-10 TestingCatalog의 미확정 루머 보도에서만 발견됐다 — 이 가든이 이미 추적해온 ***"출시 소식과 출시 확정은 다르다"***([[2026-11-18-gpt-6-2-astra-sol-unconfirmed-release]])는 패턴이 이번에도 반복될 가능성이 있다. hada 댓글 수·HN 큐레이션 여부는 확인하지 못했고, 반응 eyes 2·화아이팅 1은 Slack 리액션으로만 확인됨(실제 hada 댓글과는 다른 수치).

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든의 GPT-6 Astra 버전 추적 시리즈 최신 조각

[[2026-09-04-openai-gpt-6-astra-release]](최초 출시) → [[2026-11-18-gpt-6-2-astra-sol-unconfirmed-release]](6.2, 공식화 논쟁) → [[2026-11-22-gpt-6-2-astra-sol-simplebench-decline]](6.2 벤치마크 부진) → 이번 6.3(오디오/비디오+지속모드)으로 이어지는 흐름이다. 매 버전마다 "공식 확정 vs 소식"의 간극이 반복되는 걸 보면, ***GeekNews 보도 시점과 OpenAI의 실제 공식 발표 시점 사이에 구조적인 시차가 있다***고 봐야 한다.

### 핵심 전이 2 — 지속 모드(persistent mode)는 "장기 실행 에이전트" 트렌드의 벤더 측 수렴

[[2026-05-04-long-running-agents]]가 다룬 "며칠 동안 실행되는 에이전트"라는 서드파티·오픈소스 쪽 트렌드가, 이번 GPT-6.3 Astra의 persistent mode로 ***플랫폼 네이티브 기능***에 흡수되는 사례다. 벤더가 직접 "한 요청을 하루 넘게 처리"하는 모드를 Responses API 레벨에 넣었다는 것은, 체크포인트·재개 같은 하네스 설계를 사용자가 직접 구현할 필요가 줄어드는 방향을 가리킨다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — 오디오/동영상 네이티브 이해는 콜센터 통화 분석(말투·배경음까지)이나 CCTV·투숙객 시설 이용 영상 분석에 전이 가능성이 있으나, 개인정보·법적 이슈가 커 신중한 검토가 선행돼야 한다. 지속 모드는 "야간 배치 리포트 생성" 같은 장시간 비대화형 작업에 직접 적용 후보.

## 연관 자료

- [[2026-09-04-openai-gpt-6-astra-release]] — 계열, 최초 GPT-6 Astra 출시
- [[2026-11-18-gpt-6-2-astra-sol-unconfirmed-release]] — 계열, "출시 소식 vs 공식 확정" 간극이 반복되는 선행 사례
- [[2026-05-04-long-running-agents]] — 계열, 장기 실행 에이전트 트렌드가 벤더 네이티브 기능으로 수렴하는 사례

## 한 달 뒤 회고

*(2027-01-12 즈음 — OpenAI 공식 발표 전문으로 GPT-6.3 버전명·지속 모드 세부 스펙을 재확인.)*

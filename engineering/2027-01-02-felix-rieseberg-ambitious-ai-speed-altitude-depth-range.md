---
title: "AI를 더 야심 차게 활용하는 법 - 속도가 아니라 고도·깊이·범위를 바꿔라(Felix Rieseberg, WebSearch 교차확인)"
source_title: "Be More Ambitious With AI"
source_url: "https://felixrieseberg.com/ (정확한 포스트 URL 미특정)"
source_name: "felixrieseberg.com (Felix Rieseberg), WebSearch 교차확인(besthub.dev, fourweekmba.com 등 2차 요약)"
referrer_url: "https://news.hada.io/topic?id=40134"
published_at: "2026-10-13 (WebSearch로 확인한 2차 보도 기준 추정)"
summarized_at: "2027-01-02"
category: "engineering"
tags: ["anthropic", "agentic-coding", "prompting", "felix-rieseberg", "altitude", "claude-code"]
---

# AI를 더 야심 차게 활용하는 법 - 속도가 아니라 고도·깊이·범위를 바꿔라

> 출처: [Be More Ambitious With AI](https://felixrieseberg.com/) (felixrieseberg.com, Felix Rieseberg) · GeekNews(id=40134) 경유 · 정리일 2027-01-02
>
> **출처 한계**: `news.hada.io`와 `felixrieseberg.com` 모두 이 세션 egress 정책상 접속 불가해 원문 전문은 확인하지 못했다. WebSearch로 besthub.dev, fourweekmba.com 등 복수의 2차 요약을 교차확인했고, 핵심 프레임(Speed/Altitude/Depth/Range)과 "충돌 수정 → 충돌 없이 유지"라는 예시는 여러 2차 매체가 일치해서 인용하므로 신뢰도가 비교적 높다. 다만 정확한 발행일(2026-10-13로 추정)과 "전문가처럼 행동하라"는 Depth 항목 뒷부분(Slack 발췌가 끊긴 부분)의 정확한 문구는 확인하지 못했다.

## 한 줄 요약

**Anthropic에서 Claude.ai·Cowork·Claude Code Desktop 엔지니어링을 이끈 Felix Rieseberg는 AI를 더 잘 쓰는 길이 "같은 일을 더 빨리 끝내는 속도(Speed)"에서 멈추지 않는다고 말한다 — 목표의 고도(Altitude)를 높이고, 분석의 깊이(Depth)를 더하고, 적용하는 범위(Range)를 넓히는 세 가지 축을 더하라는 제안.**

## 핵심 포인트

- 저자는 AI 활용의 네 가지 축으로 ***속도(Speed), 고도(Altitude), 깊이(Depth), 범위(Range)***를 제시하는데, 속도는 이미 익숙한 축이라 설명을 짧게 하고 나머지 셋에 집중한다.
- ***고도(Altitude)***는 개별 작업이 아니라 결과(outcome)를 겨냥하라는 것 — "앱에서 발생한 이 충돌을 고쳐 줘"라는 개별 요청 대신 ***"앱이 충돌 없이 돌아가도록 유지해 줘"*** 로 요청의 층위 자체를 높이고, AI가 스스로 문제를 재현하고 수정 결과를 검증할 환경까지 마련해주는 식이다.
- ***깊이(Depth)***는 그 분야 최고 전문가라면 요청받지 않아도 당연히 했을 일까지 하도록 만드는 것 — 단순히 "전문가처럼 행동하라"는 지시보다, 전문가가 "시키지 않아도 추가로 하는 일"이 무엇인지를 구체적으로 짚어주는 접근.
- ***범위(Range)***는 한 분야의 방법론에 갇히지 않고 다른 분야의 기법을 끌어오는 것 — 표면적으로 필요한 한 가지 기술만 쓰는 대신 여러 분야를 넘나들며 조합하라는 제안.
- 2차 보도들 사이에서 축의 이름·번역이 조금씩 갈린다(한국어 2차 글·중국어 매체는 "높이·너비" 등으로 변형 인용) — 원문 고유의 네 단어(Speed/Altitude/Depth/Range)가 핵심이라는 점은 공통적으로 확인된다.

## 인상 깊은 문장

> "Altitude... going up in abstraction and considering the outcome rather than the individual task." (WebSearch 2차 요약, besthub.dev 계열)
> "같은 일을 더 빨리 끝내는 속도(Speed) 외에도 목표의 고도(Altitude), 분석의 깊이(Depth), 활용하는 분야의 범위(Range)를 바꿔볼 수 있음." (Slack GN⁺ 발췌)

## 댓글

`news.hada.io` 차단으로 hada 댓글 확인 불가. **정직하게 밝혀야 할 한계**: 저자 본인의 원문을 직접 읽지 못했고, 2차 매체들이 요약하면서 프레임의 세부 표현(축 이름, 예시 순서)에 약간씩 편차가 있다. 저자가 Anthropic 소속으로 Claude 관련 업무를 해왔다는 점에서, 이 글이 Claude Code 같은 자사 제품 사용을 전제로 한 프레이밍일 가능성도 감안해야 한다(완전히 도구 중립적인 조언은 아닐 수 있음).

## 내 생각 · 적용점

"Altitude" 개념("충돌 수정" → "충돌 없이 유지되도록")은 이 가든에 쌓인 에이전틱 코딩 철학 계열 노트들과 바로 연결된다. [[2026-10-26-dan-luu-more-ambitious-software]]가 "구현 비용은 떨어졌지만 검증 비용(누가 얼마나 테스트했는가)은 그대로"라고 못 박은 것과, 이 글의 "AI가 직접 문제를 재현하고 수정 결과를 검증할 환경을 마련한다"는 처방은 같은 문제의식에 대한 서로 다른 해법으로 읽힌다 — Dan Luu는 "검증은 결국 사람의 몫"이라는 현실을 인정했고, Rieseberg는 "그 검증 루프 자체를 AI 워크플로우 안에 구조적으로 넣으라"고 한 발 더 나아간다. 같은 배치에서 정리한 [[2027-01-01-brendan-gregg-two-prompts-performance-pr]](프롬프트 두 번으로 성능 분석~PR까지)도 결국 "Depth"(전문가가 당연히 하는 일까지 요청 없이 하게 만들기)의 구체적 사례로 볼 수 있다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). CRS 개발에 AI 코딩 에이전트를 쓸 때 "이 버그 고쳐줘" 수준(Speed)에 머물지 않고, "객실 요금 동기화가 끊기지 않도록 유지해 줘"처럼 ***Altitude를 높인 요청***으로 바꾸고 AI가 스스로 재현·검증 환경(예: 멀티 PMS 연동 테스트 시나리오)을 구축하게 만드는 방향은 바로 참고할 수 있다. 다만 "Depth"(업계 전문가 수준의 암묵지)와 "Range"(타 분야 기법 차용)는 호스피탈리티 도메인 특유의 규제·관행 지식이 전제돼야 하므로, 프롬프트만으로는 한계가 있고 결국 사람의 도메인 지식이 받쳐줘야 한다.

## 연관 자료

- [[2026-10-26-dan-luu-more-ambitious-software]] — "구현은 싸졌지만 검증은 그대로"라는 같은 문제의식의 다른 결론(검증은 결국 사람 몫 vs 검증 루프를 AI에 구조화).
- [[2027-01-01-brendan-gregg-two-prompts-performance-pr]] — "Depth" 개념의 구체적 실행 사례로 읽을 수 있는 선행 노트.
- [[2026-11-04-critical-thinking-when-agents-do-work]] — 에이전트에게 일을 맡길 때 사람이 유지해야 할 비판적 사고, Altitude/Depth 요청이 검증 없이는 위험할 수 있다는 반대쪽 경고.

## 한 달 뒤 회고

2027-02-02 즈음: felixrieseberg.com 접속이 가능해지면 원문 전문과 정확한 발행일, Depth 항목의 끊긴 뒷부분("전문가처럼 행동하라고 하면 모델은 종종...")을 확인해 보강한다.

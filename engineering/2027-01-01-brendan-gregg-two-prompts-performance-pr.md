---
title: "브렌던 그레그 - 프롬프트 두 번으로 성능 분석부터 최적화 PR까지"
source_title: "Performance Prompts"
source_url: "https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg"
source_name: "SREcon26 EMEA 발표 (USENIX), Brendan Gregg / OpenAI"
referrer_url: "Slack #개발-뉴스-dev-news (GeekNews 봇), news.hada.io/topic?id=40086"
published_at: "2026년 (SREcon26 EMEA, 정확한 날짜 미확인)"
summarized_at: "2027-01-01"
category: "engineering"
tags: ["brendan-gregg", "성능엔지니어링", "프롬프트엔지니어링", "flame-graph", "openai", "ai-에이전트-pr"]
---

# 브렌던 그레그 - 프롬프트 두 번으로 성능 분석부터 최적화 PR까지

> 출처: [Performance Prompts](https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg) (SREcon26 EMEA, USENIX) · 정리일 2027-01-01
>
> **출처 한계**: news.hada.io 접속 불가(ENOTFOUND)로 Slack GeekNews 봇 요약이 1차 소스였으나, WebSearch로 **원 발표를 찾아 교차확인**했다 — 브렌던 그레그는 실제로 SREcon26 EMEA에서 "Performance Prompts"라는 제목으로 발표했고, 현재 OpenAI에서 ChatGPT 성능 엔지니어링을 맡고 있다(flamegraph 창시자가 OpenAI로 이직한 사실도 확인). 다만 발표 슬라이드 원문 전체는 확인하지 못했고, 3rd party 트랜스크립트 요약(sozai.app)과 슬라이드 조각만 참고했다 — "2, 3, 7번을 고쳐 줘"라는 구체적 인용구 자체는 원문에서 직접 확인하지 못했다.

## 한 줄 요약

**Flame Graph를 만든 성능 엔지니어 브렌던 그레그는 성능 엔지니어링이 수학·분석 도구의 시대를 거쳐 AI 프롬프트와 에이전트의 시대로 접어들었다고 말하며, 실제 프로덕션 CPU 프로파일 분석 프롬프트와 "골라서 고쳐 달라"는 지시 두 번만으로 최적화 후보 탐색부터 PR 작성까지 에이전트가 끝낸다고 소개한다.**

## 핵심 포인트

- Flame Graph를 만든 성능 엔지니어 브렌던 그레그(현재 ***OpenAI에서 ChatGPT 성능 최적화 담당***, WebSearch로 확인), ***성능 엔지니어링은 수학의 시대와 분석 도구의 시대를 거쳐 이제 AI 프롬프트와 에이전트의 시대***에 접어들었다고 주장.
- 실제 프로덕션에서 쓰는 첫 번째 프롬프트로 지난 1시간의 CPU 프로파일을 분석해 ***최적화 후보 10개를 찾고, 예상 속도 향상 폭과 단점을 비교***함.
- 결과를 보고 ***"2, 3, 7번을 평소대로 고쳐 줘"*** 라고 하면 에이전트가 코드를 수정하고 테스트·통계 검정을 거쳐 ***PR까지 작성***함.
- 예전에는 분석과 검증에 일주일을 쓰고 담당 개발자가 다음 분기에야 반영했다면, 이제는 그 주기가 프롬프트 두 번으로 압축됨(봇 요약이 여기서 끊김).
- **(WebSearch로 보강)** 슬라이드에는 모니터링 소스(traces, /proc, perf, eBPF, Flame Graph)를 입력으로 받아 분석·조치를 구조화하는 "최적화 프롬프트" 템플릿이 포함돼 있고, 트레이드오프·프로덕션 안전성 검토는 여전히 사람이 맡는다는 점이 강조된다.

## 인상 깊은 문장

> "Startups are doing in a weekend or an afternoon what used to take years." — 이 문장은 오늘 배치의 다른 글([[2027-01-01-sam-altman-2027-predictions]])에서 나온 것이고, 그레그의 발표 취지는 "예전엔 일주일 걸리던 성능 분석·검증이 프롬프트 두 번으로 줄었다"는 것으로(Slack GeekNews 봇 재요약), 같은 "압축된 시간"의 수사가 서로 다른 업계 인물들 입에서 반복되고 있다는 점이 흥미롭다.

## 댓글

hada 댓글 수는 원문 비접속으로 확인 불가. 이 요약에서 짚어야 할 점: 그레그 본인이 OpenAI 소속이라 "AI 에이전트가 성능 엔지니어링을 바꾼다"는 주장에 상업적 이해관계가 있다. 또한 WebSearch로 찾은 유사 사례(AI Engineer World's Fair 2026, May Walter의 발표)는 "에이전트가 반복해서 올바른 쿼리를 구성하도록 유도하는 과정 자체가 평가 결과에 변동성을 더한다"고 지적해, 그레그의 사례만큼 매끄럽지 않을 수 있다는 균형추 역할을 한다.

## 내 생각 · 적용점

"분석·검증을 일주일씩 들이던 성능 엔지니어링이 프롬프트 두 번으로 줄었다"는 주장은, 이 가든의 [[2026-12-16-loop-engineering-nine-principles-pr-review.md]](PR 리뷰 원칙), [[2026-08-20-code-outruns-review.md]](코드가 리뷰를 추월한다)와 정확히 같은 긴장을 공유한다 — 생성은 빨라지는데 검증·트레이드오프 판단만은 여전히 사람의 몫으로 남는다는 것. 같은 날 정리한 [[2027-01-01-matt-mcdonagh-2027-software-engineering-end-of-pr]](PR 방식 자체의 종말을 예견하는 글)과 나란히 읽으면, 그레그의 사례는 "PR이 사라지는 게 아니라, PR에 이르는 과정(분석→후보 탐색→수정)이 극단적으로 압축된다"는 더 보수적인 버전의 미래로 읽을 수 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** CRS 운영 환경의 성능 저하(피크 시간대 예약 API 지연 등)를 에이전트에게 "지난 N시간 로그/트레이스를 분석해 최적화 후보를 찾아 달라"는 식으로 위임하는 워크플로우는 직접 참고할 수 있다. 다만 "트레이드오프 검토와 프로덕션 안전성 판단은 사람이 한다"는 전제를 그대로 가져와야 한다 — 특히 예약·결제 경로처럼 실패 비용이 큰 시스템에서는 에이전트의 제안을 자동 반영하지 않고 반드시 사람이 최종 승인하는 단계를 두는 게 이 사례의 핵심 원칙이다.

## 연관 자료

- [[2026-12-16-loop-engineering-nine-principles-pr-review.md]] — AI 시대 PR 리뷰 원칙, 같은 긴장(생성 속도 vs 검증 속도)을 다룸.
- [[2026-08-20-code-outruns-review.md]] — "코드가 리뷰를 추월한다"는 같은 계열의 기존 노트.
- [[2027-01-01-matt-mcdonagh-2027-software-engineering-end-of-pr]] — 같은 날 정리한, PR 방식 자체의 종말을 예견하는 더 급진적인 버전.

## 한 달 뒤 회고

2027-01-31 즈음: 이 워크플로우(분석 프롬프트 → "골라서 고쳐줘" → 자동 PR)를 실제로 CRS 운영 로그에 적용해볼 수 있는지, eBPF/Flame Graph 기반 트레이싱이 현재 환경에 이미 갖춰져 있는지 점검.

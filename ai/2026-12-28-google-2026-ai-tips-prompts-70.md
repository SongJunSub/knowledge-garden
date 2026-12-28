---
title: "구글이 꼽은 2026년 AI 활용 팁과 프롬프트 70가지(구글 공식 블로그, 원문 접속 전면 차단·WebSearch 스니펫 교차확인)"
source_title: "70 of our most helpful tips and prompts of 2026"
source_url: "https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/"
source_name: "Google 공식 블로그, 원문 접속 전면 차단·WebSearch 스니펫 교차확인"
referrer_url: "https://news.hada.io/topic?id=39829"
published_at: "2026-12 (연례 시리즈)"
summarized_at: "2026-12-28"
category: "ai"
tags: ["google", "gemini", "antigravity", "prompt-tips", "swarm", "출처한계"]
---

# 구글이 꼽은 2026년 AI 활용 팁과 프롬프트 70가지

> 출처: [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/) (Google 공식 블로그, 원문 접속 전면 차단·WebSearch 스니펫 교차확인) · GeekNews 경유(news.hada.io/topic?id=39829) · 정리일 2026-12-28

## 한 줄 요약

**구글이 매년 발행하는 연례 AI 팁 모음이 올해는 70개로 늘었다(2025년 40개, 2024년 24개) — 개수 자체가 "AI를 일상 업무에 밀어넣는 속도"를 보여주는 지표다. 가장 눈에 띄는 신규 항목은 Antigravity의 `/swarm`, 여러 에이전트가 공유 메시지보드에서 병렬 작업하는 "팀" 기능이다.**

## 핵심 포인트

- 구글이 2026년 한 해 소개한 AI 활용 팁과 프롬프트 ***70가지***를 문서 작성·회의·코딩·학습·여행·사진 편집 등 여러 주제로 정리한 연례 시리즈다 — 전년도는 40개, 전전년도는 24개로 해마다 개수가 늘고 있다(연례 시리즈 패턴 자체는 교차확인됨, "9개 주제" 구분은 원문 직접 확인 실패).
- Sheets의 "Fill with Gemini" 기능과 `=AI` 함수는 요청당 ***최대 3,000개 셀***을 한 번에 채우거나 분류·조사할 수 있고, 셀 단위로 웹 인용 출처를 확인할 수 있다(구글 공식 페이지 스니펫으로 직접 확인됨).
- Chrome에는 자주 쓰는 프롬프트를 저장해 원클릭 재실행하는 ***"Skills"*** 기능과, 여러 단계 브라우저 작업을 맡기는 "auto browse" 기능이 있다(일본어 2차 매체 인용, 구글 원문 직접 확인은 못함).
- Antigravity `/swarm`: 구글 공식 문서(`antigravity.google/docs/swarm.md`)에 따르면 여러 에이전트가 공유 메시지보드에서 병렬 작업하는 "팀" 기능이다. Antigravity App·CLI에서 Google AI Pro/Ultra 플랜이 필요하며 아직 preview 단계다. 사용법은 `/swarm` 입력 → Tab → 작업 설명(완료 검증용 커맨드, 예: `npm test` 포함 권장)이다 — coordinator·named workers·verifier 역할 구성은 3차 매체 보도이며 공식 문서로 전부 확증되지는 않았다. 별개로 `/teamwork-preview`라는 유사 명령도 존재해 혼동 주의가 필요하다.
- Gemini 앱의 노트북(대화·파일·프로젝트별 지침 모음)과 Agent(일정 정리·메일 초안)는 Slack 발췌에만 있고 원문에서 직접 재확인하지 못했다.

## 인상 깊은 문장

(구글 원문 전체 직접 인용 불가 — WebSearch 스니펫 종합으로 대체)

> "Fill with Gemini" / `=AI` 함수로 "최대 3,000개 셀을 한 번에 채우거나 분류·조사" 가능 (구글 공식 페이지 스니펫 직접 확인)

## 댓글

이 세션에서 `blog.google`을 포함한 모든 외부 도메인(`news.hada.io`, `www.google.com` 등)이 WebFetch 단계에서 DNS 차단됐다 — 원문 전체를 직접 읽지 못하고 WebSearch 결과만으로 조사했다. "9개 주제로 정리", "70가지 팁" 전체 목록, Gemini 앱의 노트북/Agent 기능 세부, 정확한 발행일(한 검색 결과는 2026-12-21로 언급했으나 교차검증 못함)은 전부 미확인이다. Antigravity `/swarm`의 역할 구성(coordinator/worker/verifier)도 3차 매체 보도 수준이라 신뢰도를 낮게 봐야 한다.

## 내 생각 · 적용점

Antigravity `/swarm`이 가장 중요한 항목이다. 이 가든에는 이미 Antigravity의 모델 라우팅 진화 과정이 꼼꼼히 기록돼 있다 — [[2026-11-13-google-antigravity-orchestrator-carbon-hydrogen]]이 다룬 Orchestrator(작업 단계별 모델 자동 전환)에 이어, 이번 `/swarm`은 ***여러 에이전트를 병렬로 돌리는*** 다음 단계의 기능이다. Orchestrator가 "한 세션 안에서 어떤 모델을 쓸지"를 자동화했다면, `/swarm`은 "여러 에이전트가 동시에 뭘 할지"를 조율한다 — 단일 에이전트 최적화에서 멀티 에이전트 오케스트레이션으로 넘어가는 흐름이 Antigravity 제품 로드맵에 그대로 드러난다.

"연례 팁 개수가 24→40→70으로 늘어난다"는 패턴 자체도 흥미로운 데이터다 — 이는 "AI가 할 수 있는 일의 가짓수"가 아니라 "구글이 사용자에게 보여주고 싶어하는 활용 사례의 가짓수"가 매년 거의 두 배씩 늘고 있다는 뜻이고, 이는 AI 제품의 홍보 전략 자체가 "기능 나열"에서 "압도적 물량"으로 옮겨가고 있다는 신호로도 읽을 수 있다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성은 제한적이다. 구글 소비자 생산성 팁 모음이라 CRS 직접 적용점은 희박하다. 다만 Sheets의 "최대 3,000셀 일괄 채우기+출처 확인"은 온다가 다량의 호텔 요금·재고 데이터를 Sheets로 다룰 때 참고할 만한 구체적 기능이고, Antigravity `/swarm`의 "병렬 에이전트+공유 메시지보드" 설계는 다수 PMS/CRS 화면을 동시에 점검하는 QA 자동화에 아이디어로 참고할 수 있다 — 단 둘 다 preview 단계 기능이라 직접 도입은 이르다.

## 연관 자료

- [[2026-11-13-google-antigravity-orchestrator-carbon-hydrogen]] — Antigravity의 모델 자동 전환(Orchestrator)이라는 선행 기능, `/swarm`은 그 다음 단계(멀티 에이전트 병렬화).
- [[2026-12-22-google-antigravity-mobile-remote-agent]] — Antigravity의 플랫폼 확장(모바일/원격) 흐름과 같은 제품 로드맵 축.

## 한 달 뒤 회고

2027-01-28 즈음: `blog.google` 접속이 풀렸다면 70가지 팁 전체 목록과 9개 주제 구분을 1차 소스로 재확인하고, Antigravity `/swarm`이 preview를 벗어나 정식 출시됐는지 점검한다.

---
title: "Radius Inference 정식 출시(Earendil, Pi 코딩 에이전트) — 코딩 에이전트에도 LLM 게이트웨이가 당연해지는 단계"
source_title: "Pi용 유료 모델 게이트웨이 Radius 정식 출시"
source_url: "확인 불가"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=38830"
published_at: "확인 불가"
summarized_at: "2026-12-12"
category: "ai"
tags: ["llm-gateway", "pi-coding-agent", "model-routing", "billing", "earendil"]
---
# Radius Inference 정식 출시(Earendil, Pi 코딩 에이전트)

> 출처: [Pi용 유료 모델 게이트웨이 Radius 정식 출시](https://news.hada.io/topic?id=38830) (GeekNews 경유, 원문 접속 불가) · 정리일 2026-12-12

## 한 줄 요약

**오픈소스 코딩 에이전트 Pi를 만든 Earendil이 여러 공급자의 언어·이미지·의사결정 모델을 한 곳에서 쓸 수 있는 Radius Inference를 정식 출시했다. Pi 네이티브 추론 계층으로 가상 모델·라우팅 규칙·예산을 직접 설정할 수 있고, 월 15~195달러 멤버십(15달러 결제 시 18달러어치 사용)과 조직별 예산 통제를 더했다.**

## 핵심 포인트

- **기존 공급자와 공존** — Radius를 추론 공급자로 새로 선택해 쓸 수 있지만, 기존에 쓰던 다른 공급자도 그대로 지원한다. 양자택일이 아니라 추가 옵션이다.
- **Pi 네이티브 추론 계층** — Pi 인터페이스에서 가상 모델, 라우팅 규칙, 사용 분석, 예산을 직접 설정할 수 있다. WebSearch 교차확인(Pi 공식 provider 문서)에 따르면 `/login radius`로 OAuth 토큰을 저장하고, `models.json`에 커스텀 게이트웨이를 Radius OAuth 타입으로 선언하는 구조다.
- **월 15~195달러 멤버십** — 월 15달러를 내면 3달러가 더해져 매월 18달러어치를 쓸 수 있고, 다 쓰면 종량제로 충전 가능하다.
- **조직별 예산·가상 모델** — Slack 발췌가 "조직별 예산과 가상 모델…"에서 끊겨 세부는 확인하지 못했으나, 멤버십·라우팅 규칙과 함께 조직 단위 지출 통제 기능으로 추정된다.

## 인상 깊은 문장

> "월 15달러를 내면 3달러가 더해져 매월 18달러어치를 쓸 수 있고, 사용액을 다 쓰면 종량제로 충전 가능" — Slack 발췌(GeekNews 요약)

## 댓글

**원문 접속 실패.** news.hada.io는 WebFetch로 ENOTFOUND. WebSearch로 Pi 공식 provider 문서(`app.unpkg.com`의 `@earendil-works/pi-coding-agent` 패키지 docs)와 OpenClaw의 Radius 플러그인 문서를 교차확인해 "Radius는 Pi용 동적 게이트웨이이고 `radius.pi.dev/v1`의 자체 Pi 메시지 프로토콜을 쓴다(OpenAI 호환 chat completions 엔드포인트가 아니다)"는 기술적 세부를 확인했다. 다만 이번 "정식 출시" 발표 자체(가격, 멤버십 조건)의 1차 공식 발표문은 열람하지 못했다. hada 댓글 수·HN 큐레이션 여부도 미확인.

## 내 생각 · 적용점

### 핵심 전이 1 — LLM 게이트웨이가 "엔터프라이즈 인프라"에서 "개인 코딩 에이전트 도구"로 내려왔다

이 가든은 LLM 게이트웨이를 주로 기업 인프라 맥락에서 다뤄왔다 — [[2026-11-02-cj-olivenetworks-llm-gateway]](인증·예산·모델전환 중앙 통제), [[2026-09-15-samsung-llm-gateway-subscription-to-server]]. Radius Inference는 같은 패턴(라우팅 규칙·예산·가상 모델)을 ***개인 개발자가 쓰는 오픈소스 코딩 에이전트의 네이티브 기능***으로 가져왔다 — 게이트웨이가 "회사가 도입하는 인프라"에서 "도구에 기본 내장된 기능"으로 내려오는 단계로 읽힌다.

### 핵심 전이 2 — 멤버십 구조는 OpenRouter류 사용량 과금과 다른 축

[[2026-12-09-openrouter-2026-usage-report]]가 순수 사용량 기반 과금 생태계를 다뤘다면, Radius의 "15달러→18달러어치, 초과분 종량제"는 구독+오버에이지 하이브리드다. 코딩 에이전트 게이트웨이 시장에서도 구독 모델이 사용량 모델과 경쟁하기 시작했다는 신호.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — [[2026-11-02-cj-olivenetworks-llm-gateway]] 노트에서 이미 짚었듯, 다양한 LLM 공급자를 쓰는 CRS 내부 AI 기능에 "가상 모델 + 라우팅 규칙 + 조직별 예산"을 코딩 에이전트 레벨에서 직접 설정할 수 있다는 건, 벤더 전환이나 예산 통제를 플랫폼 레벨 인프라 구축 없이도 가볍게 실험할 수 있다는 뜻이다. 다만 이 사용자 기준 핵심 도구는 Claude Code이므로, Pi 생태계 전용 기능이라는 점에서 직접 적용은 제한적이다.

## 연관 자료

- [[2026-11-02-cj-olivenetworks-llm-gateway]] — 계열, 같은 "게이트웨이로 인증·예산·모델전환 통제" 패턴의 엔터프라이즈 버전
- [[2026-12-09-openrouter-2026-usage-report]] — 대조, 순수 사용량 과금 생태계와 Radius의 구독+오버에이지 하이브리드 비교

## 한 달 뒤 회고

*(2027-01-12 즈음 — news.hada.io 접속이 가능해지면 1차 발표문으로 조직별 예산 기능 세부와 실제 가격 경쟁력을 재확인.)*

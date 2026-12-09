---
title: "Anthropic, Claude로 암호 공격법 개발하는 것을 정책으로 금지하다(The Hacker News 경유) — 모델이 아니라 ***사용 정책***이 선을 긋는다"
source_title: "Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography"
source_url: "https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html"
source_name: "The Hacker News"
referrer_url: "https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html"
published_at: "2026-12-09"
summarized_at: "2026-12-09"
category: "ai"
tags: ["anthropic", "claude", "usage-policy", "cryptography", "ai-safety"]
---
# Anthropic, Claude로 암호 공격법 개발하는 것을 정책으로 금지하다(The Hacker News 경유) — 모델이 아니라 ***사용 정책***이 선을 긋는다

> 출처: [Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html) (The Hacker News) · 정리일 2026-12-09

## 한 줄 요약

**Anthropic은 화요일 새로운 안전장치를 발표하고 사용 정책을 개정해, Claude로 널리 쓰이는 암호를 깨는 새로운 방법이나 개선된 방법을 개발하는 것, 그리고 그 암호의 보안이 의존하는 수학 문제를 푸는 데 쓰는 것을 금지했다. 모델 능력 자체를 제한하는 게 아니라 사용 정책으로 선을 그었다는 점이 핵심이다.**

## 핵심 포인트

- **금지 범위는 두 축** — ① 널리 쓰이는 암호를 깨는 새로운/개선된 공격법 개발에 Claude를 쓰는 것, ② 그 암호의 보안이 의존하는 수학 문제(예: 소인수분해, 이산로그 등)를 푸는 데 Claude를 쓰는 것. 둘 다 금지 대상이다.
- **모델이 아니라 정책이 경계** — 모델의 지식이나 능력을 깎아내는 게 아니라, ***사용 정책 개정***으로 "무엇을 위해 쓸 수 있는가"를 제한하는 접근이다.
- **발표 시점이 민감하다** — 이 발표는 Anthropic 자체 모델이 암호학적 약점을 발견했다는 연구 결과를 둘러싼 논란(이른바 "RSA 공포") 직후에 나왔다는 점에서, 선제적 신뢰 관리의 성격이 짙다.

## 인상 깊은 문장

> "정책은 널리 쓰이는 암호를 깨는 새로운 방법이나 개선된 방법을 개발하는 데 Claude를 쓰는 것과, 그 암호의 보안이 의존하는 수학 문제를 푸는 데 쓰는 것을 금지합니다." — Slack 발췌(The Hacker News 요약)

## 댓글

**원문 직접 접속 실패, 간접 교차확인함.** thehackernews.com은 WebFetch로 ENOTFOUND(이 세션의 네트워크 허용 목록 밖)였다. 다만 WebSearch로 같은 시기의 맥락을 확인했다 — 2026년 12월 초 NSA가 AI 기반 암호학 연구에 대한 제한(연구자 보안 인가 요구 포함)을 검토 중이라는 로이터 보도가 있었고, Google·OpenAI·Anthropic이 NSA 요청으로 일부 암호학 연구를 중단했다는 보도(forklog.com), Anthropic 자체 모델이 미공개 모델로 일부 암호화 방식의 약점을 독립적으로 발견했다는 보도가 함께 확인됐다. 이 글(Karl이 직접 공유)은 그 흐름 속에서 나온 Anthropic의 자체 사용 정책 개정으로 보이나, The Hacker News 원문의 전체 맥락(발표 전문, 업계 반응)은 확인하지 못했다. Slack 발췌는 2줄로 비교적 온전했다(마지막 줄이 "…"으로 끊기지 않음).

## 내 생각 · 적용점

### 핵심 전이 1 — 이 가든의 PQC/암호학 뉴스 시리즈에 합류하는 또 하나의 조각

이 가든은 이미 [[2026-12-01-anthropic-cirg-lattice-cryptography-assessment]], [[2026-12-02-rsa-ai-broke-encryption-rumor-cirg]], [[2026-12-03-nsa-immediate-pqc-transition-recommendation]], [[2026-12-04-pqc-transition-joint-statement-8-companies]], [[2026-12-06-anthropic-openai-joint-statement-cryptography-advances]]로 이어지는 "AI가 암호학을 흔든다" 시리즈를 쌓아왔다. 이 글은 그 시리즈의 최신 분기점이다 — **연구 결과를 공개하는 벤더가 동시에 그 결과의 오용을 막는 사용 정책을 발표하는 패턴**이 반복된다.

### 핵심 전이 2 — "암호학계의 절박한 호소"(같은 배치)와 정반대 방향의 긴장

같은 날 정리한 [[2026-12-09-cryptography-community-plea-against-llm-restriction]]은 "LLM 암호 연구 제한이 정상적인 암호 설계·학계 연구까지 위축시킨다"고 경고한다. 이 글(Anthropic의 자체 금지)과 그 글(제한에 대한 학계의 반발)은 **같은 긴장의 양쪽 끝**이다 — 벤더의 자체 규제와 그 규제의 부수 피해에 대한 우려가 같은 주에 동시에 올라왔다.

## 호스피탈리티 / CRS 적용 포인트

멀다 — 암호 연구용 LLM 사용 정책은 CRS/PMS 운영과 직접 접점이 없다. 다만 "벤더가 자사 모델의 특정 용도를 사용 정책으로 금지할 수 있다"는 사실 자체는, CRS가 외부 LLM API에 의존할 때 약관 변경 리스크를 모니터링해야 한다는 원칙으로만 참고.

## 연관 자료

- [[2026-12-01-anthropic-cirg-lattice-cryptography-assessment]] — 같은 시리즈, Anthropic CIRG의 격자 암호 평가
- [[2026-12-02-rsa-ai-broke-encryption-rumor-cirg]] — 같은 시리즈, "AI가 RSA를 깼다" 소문의 진원
- [[2026-12-03-nsa-immediate-pqc-transition-recommendation]] — 같은 시리즈, NSA의 PQC 전환 권고
- [[2026-12-04-pqc-transition-joint-statement-8-companies]] — 같은 시리즈, 8개 기업 공동 성명
- [[2026-12-06-anthropic-openai-joint-statement-cryptography-advances]] — 같은 시리즈, Anthropic·OpenAI 공동 성명
- [[2026-12-09-cryptography-community-plea-against-llm-restriction]] — 같은 날 정리, 정반대 방향의 긴장(제한에 대한 학계 반발)

## 한 달 뒤 회고

*(2027-01-09 즈음 — thehackernews.com 접속이 가능해지면 정책 전문과 업계 반응을 재확인하고, NSA의 AI 암호학 제한 논의가 어떻게 귀결됐는지 추적.)*

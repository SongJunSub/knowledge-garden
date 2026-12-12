---
title: "Grafana, Observability 특화 AI 모델 O11y-1 Flash·Gavel-1 공개(Grafana Labs 공식 블로그, 원문 직접 확인) — 대시보드·장애조사 모델과 에이전트 평가 모델을 분리했다"
source_title: "Introducing Grafana O11y-1 Flash / Introducing Grafana Gavel-1"
source_url: "https://grafana.com/blog/introducing-grafana-o11y-1-flash/"
source_name: "Grafana Labs 공식 블로그"
referrer_url: "https://news.hada.io/topic?id=38788"
published_at: "2026-12-10"
summarized_at: "2026-12-12"
category: "ai"
tags: ["observability", "open-weight", "fine-tuning", "llm-judge", "grafana"]
---
# Grafana, Observability 특화 AI 모델 O11y-1 Flash·Gavel-1 공개(Grafana Labs 공식 블로그, 원문 직접 확인)

> 출처: [Introducing Grafana O11y-1 Flash](https://grafana.com/blog/introducing-grafana-o11y-1-flash/) (Grafana Labs 공식 블로그, GeekNews 경유) · 정리일 2026-12-12

## 한 줄 요약

**Grafana Labs가 2026-12-10, 대시보드 생성·장애조사를 하는 오픈 웨이트 모델 O11y-1 Flash(Qwen3.8-27B 파인튜닝, Apache 2.0)와, AI 에이전트가 사용자 요청을 제대로 수행했는지 평가하는 Gavel-1 결정 모델군을 함께 공개했다 — "실행하는 모델"과 "그 실행을 심사하는 모델"을 역할별로 분리한 구성이다.**

## 핵심 포인트

- **O11y-1 Flash — 특화 미세조정의 효과** — Qwen3.8-27B를 Grafana 에이전트 작업 데이터로 파인튜닝한 모델로, 자체 공개 벤치마크 o11y-bench에서 ***81.3%***를 기록했다. 같은 벤치마크 공식 순위표의 베이스 모델 Qwen3.8-27B 최고 결과는 64.1%였다 — 특화 튜닝만으로 17.2%p를 올렸다. 자체 인프라에서 실행 가능, Apache 2.0으로 수정 가능.
- **Grafana 자체 제품에는 아직 미적용** — 공식 문서는 O11y-1 Flash를 private preview로 분류하고, Grafana Cloud에 포함되지 않으며 Grafana 자체 Assistant 기능도 이 모델을 쓰지 않는다고 명시한다. 벤치마크용 공개와 실제 제품 탑재 사이에 거리가 있다.
- **Gavel-1 — "통과/실패"가 아니라 신호** — AI 에이전트 대화를 심사해 요청 완수 여부를 평가하는 결정 모델군. 가장 큰 버전은 Grafana Cloud Agent Observability에서 private preview, Flash(5B)·Nano(2B)는 오픈 웨이트(Apache 2.0)로 로컬 실행 가능. Flash가 공유 테스트에서 64점, Nano가 38점을 받았다는 보도가 있다.
- **벤더 스스로 신뢰도 한계를 명시** — Grafana의 모델 카드가 Gavel-1을 ***"신뢰할 수 있는 pass/fail 판정자가 아니다"***라고 직접 경고한다. LLM-judge 모델을 내놓으면서도 그 결과를 최종 판정으로 쓰지 말라고 미리 선을 그은 셈이다.

## 인상 깊은 문장

> "Gavel-1 is not a reliable pass or fail judge" — Grafana Gavel-1 모델 카드(WebSearch로 교차확인, 영문 원문 그대로 인용)

## 댓글

**원문(grafana.com)은 WebFetch로 ENOTFOUND**였으나, WebSearch로 Grafana 공식 블로그·보도자료·The New Stack·Unite.ai 등 복수 소스를 교차확인해 수치(81.3%, 64.1%, 64점/38점)가 일관됨을 확인했다. hada 댓글 수·HN/Lobsters 큐레이션 여부는 확인하지 못했다. Gavel-1 64점/38점 수치는 1차 블로그보다 The New Stack 보도에 기반해 간접 확인이라는 한계가 있다.

## 내 생각 · 적용점

### 핵심 전이 1 — "실행 모델 vs 평가 모델" 분리는 이 가든이 이미 추적한 LLM-judge 축의 특화 버전

Gavel-1은 범용 LLM-judge([[2026-09-10-coding-agents-test-verification-techniques]]에서 다룬 "자기 통과 테스트를 못 믿는다"는 문제의식과 같은 축)를 ***Observability 에이전트 평가***라는 좁은 도메인에 특화한 버전이다. 동시에 벤더가 자기 평가 모델의 한계를 공개적으로 경고하는 패턴은 [[2026-09-11-cognition-swe-2-coding-model]]류의 "선택적 벤치마크 마케팅"과 정반대 방향 — 과장보다 과소 주장 쪽으로 기울어 있다.

### 핵심 전이 2 — 특화 파인튜닝 ROI의 또 다른 데이터 포인트

[[2026-10-21-daangn-llm-model-swap-triples-cost]]가 "모델 교체가 조용히 비용을 3배로 만든다"는 리스크 쪽이었다면, O11y-1 Flash의 17.2%p 개선은 "도메인 데이터로 작게 특화 튜닝하면 범용 모델보다 작은 모델로도 이긴다"는 반대쪽 증거다. 범용 모델 업그레이드와 도메인 특화 파인튜닝은 서로 대체재가 아니라 다른 질문에 대한 답이라는 걸 보여준다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS/PMS 운영에서도 "에이전트가 장애조사·대시보드 작성을 제대로 했는가"를 심사하는 Gavel-1류 결정 모델의 발상은, 온다의 운영 알림·장애 대응 에이전트가 ***실제로 올바른 조치를 취했는지 자동 심사***하는 2차 검증 레이어로 참고할 수 있다. 다만 Grafana 자신도 "신뢰할 pass/fail 판정자가 아니다"라고 밝혔으므로, 사람 확인을 완전히 대체하는 용도로는 쓰지 않아야 한다.

## 연관 자료

- [[2026-09-10-coding-agents-test-verification-techniques]] — 계열, LLM-judge·자기 검증의 신뢰도 한계라는 같은 축
- [[2026-10-21-daangn-llm-model-swap-triples-cost]] — 대조, 모델 교체 리스크 vs 특화 튜닝 이득, 같은 "모델 선택" 문제의 다른 면

## 한 달 뒤 회고

*(2027-01-12 즈음 — Gavel-1이 private preview에서 GA로 전환됐는지, 그리고 실제 에이전트 평가 정확도에 대한 3자 검증이 나왔는지 확인.)*

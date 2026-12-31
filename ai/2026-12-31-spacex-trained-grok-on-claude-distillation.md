---
title: "SpaceX가 Claude로 Grok을 몰래 훈련하다 들킨 경위 (뉴욕타임스 보도 추정, The Information 원보도로 교차확인)"
source_title: "xAI reportedly trained its coding models on Claude outputs for months before getting cut off (추정 동일 사건)"
source_url: "확인 불가 (NYT 원문 접속 불가, the-decoder.com 등 2차 보도로 핵심 사실 교차확인)"
source_name: "뉴욕타임스 추정 (GeekNews 경유)"
referrer_url: "https://news.hada.io/topic?id=40026"
published_at: "확인 불가"
summarized_at: "2026-12-31"
category: "ai"
tags: ["xai", "grok", "distillation", "anthropic-vendor-trust", "spacex", "교차확인"]
---

# SpaceX가 Claude로 Grok을 몰래 훈련하다 들킨 경위

> 출처: 뉴욕타임스 보도로 추정(원문 접속 불가), the-decoder.com 등 2차 보도로 핵심 사실 교차확인 · 정리일 2026-12-31
>
> **출처 한계**: `news.hada.io` egress 차단으로 Slack 발췌의 원 기사(뉴욕타임스로 추정)를 직접 확인하지 못했다. WebSearch 결과 이 사건의 1차 보도는 **The Information**으로 보이며, NYT는 이 사건이 아닌 다른 SpaceX 관련 보도(엔비디아 칩 구매, Musk의 OpenAI 소송 증언)에서 주로 인용됐다 — Slack 발췌가 "뉴욕타임스가 취재했다"고 적었다면, 그 출처 귀속 자체가 부정확할 가능성이 있다.

## 한 줄 요약

**SpaceX 전현직 직원 13명 이상의 증언을 바탕으로, SpaceX 엔지니어들이 1년 넘게 Claude의 답변으로 Grok을 몰래 훈련(증류)했고 접근이 차단될 때마다 개인 계정이나 제3자 서비스로 우회했다는 보도 — 핵심 사실관계는 WebSearch로 교차확인됐다.**

## 핵심 포인트

- SpaceX(xAI) 엔지니어들이 ***Claude의 코딩 과제 단계별 해결 사례 100만 건 수집***을 목표로 삼아 실제로는 ***약 10만 건을 확보***했다는 수치(Slack 발췌) — WebSearch로는 정확히 같은 숫자를 재확인하지 못했으나, "수개월에 걸친 증류 시도"라는 큰 틀은 the-decoder.com 등이 일치해 보도.
- ***접근이 차단될 때마다 개인 계정이나 블랙박스 AI 같은 제3자 서비스로 우회***했다는 서술 — WebSearch 결과도 "Anthropic이 공식 접근을 끊자 Blackbox AI 같은 제3자 서비스에 의존했다"는 보도로 부합.
- ***Anthropic 경영진의 항의 이후 수백 명이 참여한 훈련 프로젝트가 중단***됐다는 결말(Slack 발췌, 세부 확인 불가).
- WebSearch로 추가 확인된 맥락: xAI의 사전학습팀이 5명 미만으로 줄었고, 코드 리드 다수가 퇴사했으며, 학습 데이터 실수 삭제로 2~3주 작업 손실이 있었다는 보도도 있다 — 단순 "증류 성공담"이 아니라 xAI 내부의 더 큰 혼란의 일부로 읽힌다.
- Elon Musk는 법정에서 ***"증류는 AI 업계의 일반적 관행"***이라고 일반론으로 인정했다는 WebSearch 교차확인 — 다만 이는 OpenAI 모델 증류 관련 증언으로, 이번 Claude/Grok 건과 같은 사안인지는 확인되지 않는다.

## 인상 깊은 문장

> "1년 넘게 Anthropic 모델로 Grok을 개선하면서 접근이 차단될 때마다 개인 계정이나 제3자 서비스를 이용해 우회함." (Slack GN⁺ 발췌, WebSearch로 큰 틀 교차확인)

## 댓글

`news.hada.io` 전면 차단으로 hada 댓글 확인 불가(Slack 반응은 "scream" 이모지 1개). **출처 귀속의 정직성 문제**: Slack 발췌가 "뉴욕타임스"로 적시했다면, WebSearch 결과 1차 보도자는 The Information일 가능성이 더 높다 — 매체명 자체가 Slack 요약 단계에서 틀렸을 수 있다는 점을 숨기지 않는다.

## 내 생각 · 적용점

이 사건은 [[2026-12-30-why-anthropic-is-a-bad-company]]가 다룬 "벤더가 자동화 흐름에서 조용히 결과물을 바꿔도 알아차리기 어렵다"는 우려와 정확히 반대 방향의 벤더 리스크를 보여준다 — 그 글이 "Claude 제공자(Anthropic)가 사용자를 신뢰할 수 없게 만들 위험"이었다면, 이 사건은 "Claude를 쓰는 쪽(xAI)이 제공자의 약관을 어기고 경쟁 모델 훈련에 유용한다"는 ***반대편의 신뢰 위반***이다. 또한 [[2026-06-01-burry-spacex-anthropic-not-worth-trillion]](SpaceX·Anthropic 밸류에이션 회의론)과 연결지어 보면, SpaceX 생태계(Musk의 xAI 포함)와 Anthropic의 관계가 투자 밸류에이션 논쟁을 넘어 실제 기술 탈취 의혹으로까지 번진 사건이라는 맥락이 더해진다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 빅테크 간 AI 모델 경쟁·증류 분쟁이라 CRS에 직접 적용할 지점은 없다. 다만 "LLM API 약관에 경쟁 모델 훈련 금지 조항이 있고, 대기업도 이를 우회하려는 유인이 있다"는 사실은, 벤더 약관을 검토할 때 경쟁 금지 조항의 실효성 자체를 과신하지 않아야 한다는 원칙 정도로만 참고.

## 연관 자료

- [[2026-12-30-why-anthropic-is-a-bad-company]] — 벤더 신뢰 리스크의 반대 방향(제공자가 사용자를 배신 vs 사용자가 제공자를 배신).
- [[2026-06-01-burry-spacex-anthropic-not-worth-trillion]] — SpaceX·Anthropic 관련 선행 노트, 밸류에이션 회의론에서 기술 탈취 의혹으로 맥락 확장.

## 한 달 뒤 회고

2027-01-31 즈음: 1차 보도 매체(The Information vs NYT)를 확정하고, Anthropic·xAI의 공식 대응이 나왔는지 확인.

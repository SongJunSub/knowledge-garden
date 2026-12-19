---
title: "Dive Makeup, Go로 만든 OpenAI Skydive 오픈소스 대안 (web-casa, GitHub 정황 확인) — 기본값은 읽기 전용, 제어는 opt-in"
source_title: "Dive Makeup - Go로 만든 OpenAI Skydive 오픈소스 대안, 메모리 약 30MB"
source_url: "https://news.hada.io/topic?id=39246"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39246"
published_at: "확인 불가"
summarized_at: "2026-12-19"
category: "ai"
tags: ["computer-use", "open-source", "go", "openai-skydive-alternative", "agent-safety"]
---

# Dive Makeup, Go로 만든 OpenAI Skydive 오픈소스 대안 (web-casa, GitHub 정황 확인)

> 출처: [Dive Makeup - Go로 만든 OpenAI Skydive 오픈소스 대안, 메모리 약 30MB](https://news.hada.io/topic?id=39246) (GeekNews 경유) · 정리일 2026-12-19
>
> **출처 한계**: `news.hada.io` WebFetch ENOTFOUND로 원문 미확인. WebSearch로 프로젝트 실재는 교차확인했다 — Go 작성, Apache 2.0, OpenAI Skydive의 clean-room 대안이며 Windows 지원·BYO 모델이 차별점이라는 설명과 Slack 발췌가 대체로 일치한다. 다만 "메모리 약 30MB"라는 구체 수치와 macOS 14+/Linux 프리뷰라는 세부는 1차 소스(GitHub README)를 직접 열람하지 못해 교차확인 수준이 2차 매체에 머문다. 스타 수도 소스마다 124~170개로 엇갈려 신뢰도 낮은 지표다.

## 한 줄 요약

**Dive Makeup은 OpenAI Skydive를 Go로 클린룸 재구현한 오픈소스 컴퓨터유즈 에이전트로, 기본은 읽기 전용(화면 분석·안내)이고 사용자가 명시적으로 켜야만 마우스·키보드를 직접 조작하는 "제어 모드"가 열린다 — Windows 지원과 사용자 자체 API 키라는 두 가지가 원조 Skydive와의 핵심 차이다.**

## 핵심 포인트

- **동작 방식**: 화면을 보고 클릭할 위치를 표시하며 음성으로 사용법을 안내, 기본은 ***읽기 전용***이고 제어 모드를 따로 켜야 직접 조작이 가능.
- **구현**: Go와 MyGo로 네이티브 UI를 구현해 ***Electron·WebView를 쓰지 않음*** — 프로젝트 측이 밝힌 상주 메모리(RSS)는 약 30MB(원문 미확인, 2차 교차확인만).
- **모델 유연성**: 사용자 보유 API 키로 실시간 대화·화면 요소 식별·작업 계획에 서로 다른 모델을 연결 가능, 내장 연습 공간에서는 API 키 없이 화면 안내만 체험 가능.
- **플랫폼**: macOS는 비교적 성숙, Windows 지원이 원조 Skydive(Mac 전용) 대비 차별점, Linux는 프리뷰 단계로 추정.
- **라이선스**: Apache 2.0, clean-room 재구현을 표방.

## 인상 깊은 문장

> "사용자가 제어 모드를 따로 켜면 AI가 마우스와 키보드로 직접 작업할 수 있음" (Slack 봇 발췌)

## 댓글

GeekNews 댓글 수는 news.hada.io 차단으로 확인하지 못했다. **출처 한계**: GitHub 저장소 README를 직접 열람하지 못해 메모리 수치·스타 수는 2차 매체(aggregator 블로그)에만 의존했다 — 이번 배치 중 신뢰도가 중간 수준이다.

## 내 생각 · 적용점

### 핵심 전이 1 — Skydive 대안 군집에 참여, 하지만 차별점은 "기본값이 안전하다"는 것

[[2026-12-17-opensky-openai-skydive-alternative]](Opensky)는 "모델 호출 전 로컬 화면 검색이 먼저"라는 비용 절감 축으로 차별화했다. Dive Makeup은 ***"기본값은 읽기 전용, 제어는 opt-in"***이라는 안전 축으로 차별화한다 — 같은 원조를 재구현하는 프로젝트들이 서로 다른 축에서 경쟁하는 양상이 뚜렷해지고 있다.

### 핵심 전이 2 — 원조 Skydive 노트와의 직접 대조

[[2026-12-15-openai-skydive-chatgpt-mac-computer-use]]에서 다룬 원조 Skydive는 실시간 화면 스트리밍으로 클릭·입력을 대신한다고 소개했다. Dive Makeup이 "기본은 읽기 전용"을 강조하는 건, 원조가 처음부터 전면 자동 제어를 전제한 것과 달리 ***오픈소스 재구현 쪽이 오히려 안전장치를 설계 철학으로 내세운다***는 역전을 보여준다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**: API 없는 레거시 PMS 화면을 자동화해야 할 때, "기본은 읽기 전용, 제어는 명시적 opt-in"이라는 설계는 운영 사고를 줄이는 안전한 출발점이 된다. 다만 이 프로젝트 자체의 안정성·보안 검증 수준(스타 100여 개의 초기 단계)을 고려하면 실제 도입보다는 설계 원칙 참고 수준에 머문다.

## 연관 자료

- [[2026-12-17-opensky-openai-skydive-alternative]] — 같은 Skydive 대안 계열, 비용 절감 축으로 차별화
- [[2026-12-15-openai-skydive-chatgpt-mac-computer-use]] — 재구현 대상인 원조 Skydive

## 한 달 뒤 회고

*(2027-01-19 즈음 — Dive Makeup GitHub 저장소를 직접 열람할 수 있었는지, 메모리·스타 수치가 실제로 확인됐는지 점검.)*

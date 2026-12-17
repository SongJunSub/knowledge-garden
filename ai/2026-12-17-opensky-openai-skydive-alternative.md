---
title: "Opensky - OpenAI Skydive의 오픈소스 대안(saadkamal/opensky, GitHub 직접 확인) — 로컬 검색으로 화면을 먼저 보고, 스크린샷은 모델이 꼭 필요할 때만 보낸다"
source_title: "saadkamal/opensky"
source_url: "https://github.com/saadkamal/opensky"
source_name: "GitHub"
referrer_url: "https://news.hada.io/topic?id=39128"
published_at: "확인 불가"
summarized_at: "2026-12-17"
category: "ai"
tags: ["computer-use", "open-source", "desktop-agent", "voice-interface", "ollama", "whisper", "mit-license"]
---

# Opensky - OpenAI Skydive의 오픈소스 대안

> 출처: [saadkamal/opensky](https://github.com/saadkamal/opensky) (GitHub, MIT 라이선스) · 정리일 2026-12-17
>
> **출처 한계**: `news.hada.io`는 egress 차단으로 직접 열람하지 못했지만, 이 세션은 `github.com`만 예외적으로 WebFetch가 열려 있어 저장소 README는 직접 1차 확인했다. hada 댓글 수·논조는 확인하지 못했다.

## 한 줄 요약

**Opensky는 macOS·Windows·Linux에서 음성/텍스트로 여러 앱을 조작하는 MIT 라이선스 오픈소스 데스크톱 에이전트로, "검색 버튼 가리켜 줘" 같은 요청을 먼저 로컬에서 화면을 검색해 처리하고, 모델에 새 스크린샷을 보내는 건 정말 필요할 때로 최소화한다 — ChatGPT, 자체 API 키, 로컬 모델(Ollama/Whisper)까지 다 지원해 OpenAI Skydive의 "오픈소스·로컬 우선" 대안을 자처한다.**

## 핵심 포인트

- **로컬 우선 화면 이해** — "검색 버튼을 가리켜 줘" 같은 지시는 ***먼저 현재 창을 로컬에서 검색***하고, 버튼을 찾으면 새 스크린샷을 모델에 보내지 않고 위치만 표시한다. 매 동작마다 모델 호출·스크린샷 전송이 필요한 전형적 컴퓨터 사용 에이전트보다 지연·비용·프라이버시 노출을 줄이는 설계다.
- **실행 전 위험 동작은 꼭 확인** — README에 따르면 전송·결제·삭제처럼 되돌리기 어려운 작업은 실행 전 사용자 확인을 요구한다. `scroll down`, `open downloads`, `screenshot` 같은 저위험 명령은 모델 없이 로컬에서 즉시 처리된다.
- **다양한 모델 백엔드 지원** — ChatGPT 구독 연결(Codex 경유), 자체 OpenAI 호환 API 서버, Gemini Live 화면 공유, **Ollama + Whisper 조합이면 인터넷 연결 없이 화면 분석부터 음성 명령까지 전부 로컬 처리** 가능.
- **한국어 포함 74개 언어 UI** — 온보딩·설정·주요 조작 화면이 OS 언어를 따라가며 한국어를 포함한 74개 언어를 지원한다(영어·한국어·간체/번체 중국어는 README에 명시).
- **완성도 격차는 인정됨** — 외부 리뷰(cybernews 등)는 Skydive가 더 매끄럽고 설정이 쉬운 반면, Opensky류 오픈소스 대안은 권한 설정과 프로바이더 키 발급이 필요하다고 지적한다. 최신 버전은 v0.9.0.

## 인상 깊은 문장

> (README 요약, 직접 인용 아님) "The best open-source alternative to OpenAI Skydive." — 모델 호출 전 로컬에서 먼저 화면을 검색해 처리한다는 설계 원칙이 README 전반에 반복된다.

## 댓글

**댓글 수 미확인**(news.hada.io 접속 차단). GitHub 저장소 자체의 Star·Issue 트렌드는 이번 세션에서 별도 조회하지 않았다. Skydive 발표 직후 유사 오픈소스 대안(Opendive, Freefall 등)이 단기간에 여러 개 등장한 정황이 WebSearch로 확인되는데, 이는 "완성형 제품이 나오면 하루 이틀 안에 오픈소스 역설계 대안이 따라붙는" 최근 패턴을 재확인해준다.

## 내 생각 · 적용점

### 핵심 전이 1 — "모델 호출을 최소화하는 설계"는 모든 에이전트 비용 구조의 핵심 레버

Opensky의 "로컬 검색 우선, 스크린샷은 최후 수단" 설계는 [[2026-12-15-openai-skydive-chatgpt-mac-computer-use]]에서 다룬 Skydive 자체의 모델 호출 빈도 문제, 그리고 이 가든에서 반복 등장한 "토큰·추론 비용을 작업 흐름 설계로 줄인다"는 주제의 구체적 구현 사례다. 매 스텝 모델을 부르는 게 아니라 **로컬 추론(화면 검색)으로 대부분을 처리하고 모델은 판단이 꼭 필요한 순간에만 부른다**는 패턴은 CRS처럼 반복적·규칙적 UI 조작이 많은 도메인에 그대로 전이 가능하다.

### 핵심 전이 2 — "되돌리기 어려운 동작만 확인받는다"는 자동화 신뢰 설계의 일반 원칙

전송·결제·삭제만 확인받고 나머지는 자동 실행한다는 원칙은 자동화 수준을 "위험도별로 차등화"하는 표준 패턴이다. 모든 동작을 확인받으면 자동화 가치가 사라지고, 전부 자동 실행하면 사고 위험이 커진다 — **가역성(reversibility)을 자동화 경계의 기준으로 삼는다**는 점에서 이 가든의 "리스크의 되돌리기 어려움에 따라 확인을 요구한다"는 운영 원칙과 정확히 같은 결이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**: CRS 운영 화면(요금 변경, 예약 수정, 재고 할당)에 음성/텍스트 기반 에이전트를 붙인다면, Opensky의 "위험도별 확인 분기" 원칙을 그대로 가져올 수 있다 — 객실 상태 조회·리포트 생성 같은 저위험 조작은 바로 실행하고, 요금 일괄 변경·예약 취소처럼 되돌리기 어려운 조작만 담당자 확인을 거치게 하는 식이다. 다만 "로컬 화면 검색" 자체는 범용 데스크톱 OS를 전제로 한 기술이라 웹 기반 CRS에는 직접 이식되지 않는다 — 웹 환경에서는 DOM 쿼리로 같은 효과를 낼 수 있다는 정도로 원칙만 가져온다.

## 연관 자료

- [[2026-12-15-openai-skydive-chatgpt-mac-computer-use]] — *이 글이 대체하려는 원조 제품, 같은 "컴퓨터 사용 에이전트" 계열*

## 한 달 뒤 회고

*(2027-01-17 즈음 — Opensky·Opendive·Freefall 같은 Skydive 오픈소스 대안들의 생존 여부(Star·유지보수 활성도)를 확인했는지, CRS 운영 화면에 "위험도별 확인 분기" 패턴을 실제로 검토했는지 기록.)*

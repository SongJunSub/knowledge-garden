---
title: "Freefall, Skydive를 하루 만에 리버스엔지니어링한 오픈소스 대안 (walidboulanouar, GitHub 직접 확인) — '계획은 대형·판단은 소형'이라는 에이전트 분업 패턴이 또 반복된다"
source_title: "freefall"
source_url: "https://github.com/walidboulanouar/freefall"
source_name: "GitHub(walidboulanouar/freefall) 직접 확인 + 2차 보도(cybernews.com, alphasignal.ai 등, WebSearch 경유) 교차확인"
referrer_url: "https://news.hada.io/topic?id=39647"
published_at: "확인 불가"
summarized_at: "2026-12-25"
category: "ai"
tags: ["computer-use", "open-source", "openai-skydive-alternative", "voice-interface", "agent-safety", "macos"]
---

# Freefall, Skydive를 하루 만에 리버스엔지니어링한 오픈소스 대안 (walidboulanouar)

> 출처: [freefall](https://github.com/walidboulanouar/freefall) (GitHub) 외 cybernews.com·alphasignal.ai 등 2차 보도 · GeekNews 경유(news.hada.io/topic?id=39647) · 정리일 2026-12-25
>
> **출처 한계.** `news.hada.io`는 이 세션에서 egress 차단으로 직접 열람하지 못했다. `github.com/walidboulanouar/freefall`은 직접 WebFetch로 README를 확인했지만, "제작자가 Skydive를 리버스엔지니어링해 하루 만에 공개했다"는 서사와 **Star 수**는 2차 보도에만 의존한다 — 이번 세션이 직접 읽은 README 상단 수치는 ***Star 43.2k·Fork 7.2k***였는데, 다른 2차 보도는 11.1k~35k 등 서로 다른 수치를 전하고 있어(오픈소스 저장소가 급성장하는 단계의 스냅샷 차이로 추정) 그대로 믿지 말 것.

## 한 줄 요약

**Freefall은 OpenAI의 유료 전용 Skydive를 MIT 라이선스로 리버스엔지니어링한 오픈소스 음성·화면 조작 에이전트로, 말이 끝나기 전 중간 인식 결과만으로 작업을 시작하고 "계획은 대형 모델, 짧은 판단은 소형 모델"로 분업한다 — Skydive 발표 직후 쏟아진 오픈소스 대안 중 세 번째로 이 가든에 기록되는 사례다.**

## 핵심 포인트

- **벤더 락인 축의 차별화** — Skydive는 OpenAI 모델 전용에 ChatGPT Pro(월 100달러~)가 필요한 반면, Freefall은 OpenAI·Anthropic·Gemini·OpenRouter·로컬 모델까지 사용자가 고른 모델에 자기 API 키로 연결한다. 플랫폼도 Skydive는 macOS 전용, Freefall은 macOS(정식)·Windows·Linux(둘 다 프리뷰)를 지원한다.
- **말이 끝나기 전에 작업 시작** — 음성 인식의 ***중간(partial) 전사 결과***를 실시간으로 분석해, 요청이 끝나는 시점에 바로 명령 실행에 들어간다.
- **대형/소형 모델 분업** — 계획 수립과 한 줄씩의 명령 생성은 ***대형(계획) 모델***이, "이게 내 요청이 맞나/단계가 끝났나/위험한 동작인가" 같은 짧고 빠른 판단은 ***소형(결정) 모델***이 맡는다.
- **조작 모드 4가지** — Dry-run(계획·대상 위치만 표시, 실제 입력 없음) / Background(기본값, 포인터를 움직이지 않고 백그라운드로 조작) / Drive(실제 마우스·키보드 전체 제어, 설정에서 별도 허용 필요) / Guide(설명·위치 표시만, 클릭·입력 없음). Esc 두 번으로 즉시 전체 중단.
- **보안 위생** — README 자체가 설치 스크립트의 SHA-256 체크섬 검증을 안내하고, 공식 배포처를 GitHub 릴리스·freefall.run·설치 스크립트 URL로 한정하며 `freefall.site`·`freefall.sh` 같은 유사 도메인을 ***신뢰하지 말라***고 명시한다 — 인기 오픈소스 프로젝트에 붙는 피싱 도메인을 미리 경계한 흔적이다.
- **origin(2차 보도, 미확인)** — 제작자 Walid Boulanouar가 Skydive를 직접 써보며 역설계해 발표 하루 만에 공개했다는 서사가 여러 매체에서 반복되지만, 1차 확인은 못 했다.

## 인상 깊은 문장

GitHub README는 표·목록 위주라 그대로 옮길 단일 인용문은 없었다(WebFetch 도구의 패러프레이즈를 거쳤다). 다만 README가 유사 도메인을 콕 집어 "신뢰하지 말라"고 못박은 보안 경고 문구는 이 저장소의 태도를 가장 잘 보여준다.

## 댓글

**hada 댓글 수 확인 불가**(news.hada.io 차단). WebSearch로 걸린 2차 보도는 cybernews.com·alphasignal.ai·mezha.ua·fosspost.org 등 다수지만, 그중 상당수가 SEO성 "오픈소스 대안 모음" 디렉터리형 사이트였다 — 검증된 저널리즘보다 애그리게이터 재생산이 많은 주제라는 점을 정직하게 남긴다.

## 내 생각 · 적용점

### 핵심 전이 1 — 이미 예견됐던 "세 번째 Skydive 대안"

[[2026-12-17-opensky-openai-skydive-alternative]] 노트를 쓸 때 이미 WebSearch로 "Skydive 발표 직후 유사 오픈소스 대안(Opendive, ***Freefall*** 등)이 단기간에 여러 개 등장"한다는 정황을 확인해뒀었다 — 당시엔 이름만 스쳐 지나간 프로젝트가 이번에 실제 GeekNews 토픽으로 떠서 노트가 됐다. 완성형 제품이 나오면 하루 이틀 안에 오픈소스 역설계 대안이 따라붙는다는 패턴이, 이번엔 ***예견 → 실제 확인***까지 완결됐다.

### 핵심 전이 2 — 안전 설계 철학이 프로젝트마다 다르게 수렴한다

[[2026-12-19-dive-makeup-go-skydive-alternative]](Dive Makeup)는 "기본값은 읽기 전용, 제어는 opt-in"을 안전 축으로 내세웠다. Freefall의 기본 모드는 ***Background***(포인터는 안 움직이지만 백그라운드 조작 자체는 가능)로, Dive Makeup보다 기본값이 한 단계 더 적극적이다. 같은 원조를 재구현하는 여러 프로젝트가 "기본값을 얼마나 보수적으로 둘 것인가"라는 같은 질문에 서로 다른 답을 내놓고 있다는 게 흥미롭다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** 여러 모델 벤더에 자유롭게 연결할 수 있다는 점은 CRS 쪽의 벤더 락인 회피 전략과 잘 맞는다. 다만 Drive 모드(실제 마우스·키보드 전체 제어)를 요금 변경·예약 취소처럼 되돌리기 어려운 작업에 바로 붙이는 건 위험하다 — Dry-run이나 Guide 모드로 먼저 동작을 검증한 뒤에만 Drive로 승격하는 단계적 승인 설계가 필요하다는 점에서, 앞서 [[2026-12-17-opensky-openai-skydive-alternative]]에서 짚은 "가역성 기준 자동화 경계" 원칙이 그대로 적용된다.

## 연관 자료

- [[2026-12-17-opensky-openai-skydive-alternative]] — Freefall의 등장을 미리 언급했던 노트, "가역성 기준 자동화 경계" 원칙의 출처.
- [[2026-12-19-dive-makeup-go-skydive-alternative]] — 같은 Skydive 대안 계열, 기본값을 더 보수적으로 둔 대조 사례.
- [[2026-12-15-openai-skydive-chatgpt-mac-computer-use]] — 이 모든 대안이 재구현하려는 원조 Skydive.

## 한 달 뒤 회고

- 2027-01-25 즈음: Freefall의 Windows/Linux 지원이 정식으로 전환됐는지, Star 수 추이가 2차 보도 간 수치 혼선을 해소할 만큼 안정됐는지, OpenAI가 Skydive 쪽에서 API 변경·차단 같은 대응을 했는지 확인.

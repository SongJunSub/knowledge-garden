---
title: "게임 개발 경험 없이 AI로 3주 만에 고향을 144제곱킬로미터 오픈 월드로 만들었다(quesma.com, WebSearch 교차확인) — 구독료 100달러가 표준 API 요금 환산 2,791달러를 흡수했다"
source_title: "I talked my hometown into a 3D game with an old Echo Dot (and locals love it)"
source_url: "https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/"
source_name: "quesma.com 블로그 (WebFetch 차단, WebSearch 교차확인)"
referrer_url: "https://news.hada.io/topic?id=38919"
published_at: "미확인(2026-12 초 추정)"
summarized_at: "2026-12-14"
category: "ai"
tags: ["ai-game-development", "voice-agent", "codex", "openstreetmap", "digital-twin", "solo-developer"]
---

# 게임 개발 경험 없이 AI로 3주 만에 고향을 144제곱킬로미터 오픈 월드로 만들었다(quesma.com, WebSearch 교차확인)

> 출처: [I talked my hometown into a 3D game with an old Echo Dot (and locals love it)](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) (quesma.com) · [GeekNews](https://news.hada.io/topic?id=38919) 경유 · 정리일 2026-12-14
>
> **출처 한계**: `news.hada.io`와 `quesma.com` 둘 다 이 세션에서 WebFetch ENOTFOUND로 열지 못했다. WebSearch 스니펫으로 원문 존재와 핵심 줄거리는 교차확인했지만, 저자명·정확한 마을명·발행일은 스니펫만으로 확인하지 못했다. **Slack 발췌와 WebSearch로 확인된 내용 사이에 괴리가 있다** — Slack은 "OpenClaw가 대화 관리, Codex가 구현을 맡았다"고 했지만, WebSearch로 확인된 스니펫에는 Codex 사용과 비용만 나오고 OpenClaw의 역할은 확인되지 않았다. 이 괴리를 아래에 그대로 남긴다.

## 한 줄 요약

**게임·3D 제작 경험이 전혀 없는 개발자가, 10년 된 Echo Dot을 음성 인터페이스로 되살려 자신의 폴란드 고향 마을을 3주 만에 144km² 규모의 3D 오픈 월드 게임으로 만들었다 — Codex 구독료로 월 100달러 미만을 썼지만, 표준 API 요금으로 환산하면 2주간 약 2,791달러에 해당하는 사용량을 구독제가 흡수했다.**

## 핵심 포인트

- 게임이나 3D 모델을 만들어 본 적 없는 개발자가 폴란드의 고향 마을을 ***3주 만에 144km² 규모의 오픈 월드 게임***으로 구현(Slack 발췌).
- 처음엔 관광 안내용 가상 지도였으나, 딸들이 "할아버지 할머니 댁까지 걸어갈 수 있느냐"고 묻자 체코 국경 너머까지 탐험 가능하게 확장(Slack 발췌).
- WebSearch로 확인된 원문 스니펫: 저자는 ***10년 된 Echo Dot을 되살려*** 음성 인터페이스로 썼고, Codex에 ***월 100달러 미만***을 지출했다고 밝힘.
- 같은 스니펫은 사용량 export를 표준 단기 컨텍스트 API 요금으로 환산하면 ***2주간 약 2,791달러***에 해당한다고 저자 스스로 추정했다고 전한다 — 구독료와 실사용량 환산액 사이의 격차를 저자가 직접 공개한 셈이다.
- 지도 아이디어의 출처는 ***Piotr Migdał의 바르샤바 복셀맵***(WebSearch 교차확인).
- Slack 발췌는 OpenStreetMap과 라이다 데이터를 결합해 Blender·Three.js로 3D 구현했다고 전하나, 이 부분은 WebSearch 스니펫으로 재확인하지 못했다.

## 인상 깊은 문장

> "I spent $100 on Codex making one for my hometown from my couch." — quesma.com (WebSearch 스니펫 재인용, 영문 원문)

## 댓글

`news.hada.io`는 WebFetch ENOTFOUND로 hada 댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. 원문(`quesma.com`)도 WebFetch ENOTFOUND로 직접 열람하지 못해 WebSearch 스니펫만으로 재구성했다. 저자명과 정확한 마을명은 스니펫에 없었다 — 지형 단서(스톨로베 산맥 전설의 산신 Liczyrzepa 언급)로 폴란드 남서부(실롱스크 지역) 어딘가로 추정할 뿐, 확정하지 않는다. **Slack 발췌(OpenClaw+Codex 역할 분담)와 WebSearch 확인 내용(Codex 단독 언급) 사이의 불일치는 해소하지 못한 채 남겨둔다.**

## 내 생각 · 적용점

### 핵심 전이 1 — "비전문가가 AI로 게임을 만든다"는 주제의 극단적 개인화 버전

이 가든은 이 주제를 이미 [[2026-11-16-ai-era-how-new-game-developers-are-born]]에서 다뤘다. 이번 사례는 "상업적으로 팔릴 게임"이 아니라 ***"내 고향 하나"***를 만들었다는 점에서 그 주제의 극단적 개인화 버전이다 — 동시에 음성 인터페이스(되살린 Echo Dot)로 작업했다는 점은, 프롬프팅이 "텍스트로 요청하기"에서 "말로 세계를 만들기"로 한 단계 더 나아갈 수 있음을 보여준다.

### 핵심 전이 2 — 구독제가 흡수하는 "표준 요금 환산 격차"는 기업 단위 경제 질문이 개인 스케일에서도 반복된다는 증거

구독료($100 미만)와 표준 API 요금 환산액($2,791 추정) 사이의 격차는, 이 가든이 기업 단위에서 반복해서 짚어온 질문([[2026-12-09-openrouter-2026-usage-report]] 류의 "에이전트 키가 토큰의 대부분을 흡수한다"는 관찰)과 같은 결이다 — 다만 이번엔 기업이 아니라 ***개인 1인 사용자 스케일에서도 같은 패턴***이 확인된다는 점이 다르다.

### 핵심 전이 3 — 공공 지리 데이터를 스캔해 모델의 입력으로 삼는 패턴

OpenStreetMap과 라이다 데이터를 결합해 3D 세계를 만들었다는 Slack 발췌(원문 미재확인)는, [[2026-12-09-niantic-spatial-vega-physical-ai]]가 보여준 "현실을 스캔해 물리 AI의 지도로 삼는다"는 패턴과 같은 축이다 — 다만 이쪽은 로봇이 아니라 게임이라는 엔터테인먼트 목적이다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)**. 호텔·리조트 주변 지역을 OpenStreetMap·라이다 같은 공개 지리 데이터로 재구성해 투숙객용 3D 지역 탐색 콘텐츠나 가상 투어를 저비용으로 만드는 아이디어로 참고할 수 있다. 다만 이번 사례는 원문 자체를 직접 확인하지 못했고 게임이라는 엔터테인먼트 목적이라, CRS 운영에 직접 적용되는 사례는 아니다.

## 연관 자료

- [[2026-11-16-ai-era-how-new-game-developers-are-born]] — 같은 "비전문가가 AI로 게임을 만든다" 주제의 선행 노트
- [[2026-09-01-openclaw-2-0-release]] — Slack 발췌가 언급한 OpenClaw(단, 이번 사례에서의 실제 역할은 원문 미재확인)
- [[2026-12-09-niantic-spatial-vega-physical-ai]] — 현실을 스캔한 데이터를 3D·물리 AI 입력으로 쓰는 같은 패턴
- [[2026-12-09-openrouter-2026-usage-report]] — 구독료가 표준 요금 환산 사용량을 흡수하는 같은 단위경제 질문(기업 스케일)

## 한 달 뒤 회고

*(2027-01-14 즈음 — `quesma.com` 접속이 허용되면 저자명·마을명·OpenClaw 역할을 원문에서 직접 재확인하고, Slack 발췌와의 불일치가 해소되는지 점검한다.)*

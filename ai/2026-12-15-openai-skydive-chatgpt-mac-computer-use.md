---
title: "Skydive - 음성이나 텍스트로 Mac을 조작하는 ChatGPT 인터페이스 (OpenAI, GeekNews 경유, 'Skydive' 명칭·OSWorld 수치 미확인)"
source_title: "Skydive - 음성이나 텍스트로 Mac을 조작하는 ChatGPT 인터페이스"
source_url: "https://news.hada.io/topic?id=39001"
source_name: "GeekNews(news.hada.io) 경유 Slack 발췌, OpenAI ChatGPT 데스크톱 앱"
referrer_url: "https://ondainc.slack.com/archives/C0AJL0096H4"
published_at: "확인 불가"
summarized_at: "2026-12-15"
category: "ai"
tags: ["openai", "chatgpt", "computer-use", "macos", "voice-interface", "agent", "sky-acquisition"]
---

# Skydive - 음성이나 텍스트로 Mac을 조작하는 ChatGPT 인터페이스

> 출처: [Skydive](https://news.hada.io/topic?id=39001) (GeekNews, id=39001) · Slack `#개발-뉴스-dev-news` 경유 · 정리일 2026-12-15
>
> **출처 한계**: `news.hada.io`가 WebFetch ENOTFOUND로 막혀 원문을 직접 열람하지 못했다. WebSearch로는 "Skydive"라는 기능명과 "OSWorld 2.1" 벤치마크, "11분→2분, 5배" 수치를 독립 확인하지 못했다. 다만 OpenAI가 2025년 10월 macOS AI 인터페이스 스타트업 **Sky**를 인수했고, 이후 ChatGPT 데스크톱 앱에 음성 기반 작업 지시와 Computer Use 기능을 통합해 온 흐름은 여러 매체로 교차확인된다. "Skydive"는 Sky 인수 이후 해당 기능군에 붙은 코드명/제품명으로 추정되나, 이 세션에서는 그 명칭 자체를 1차 출처로 확정하지 못했다.

## 한 줄 요약

**OpenAI가 Sky 인수로 확보한 macOS 제어 기술을 ChatGPT 데스크톱 앱에 "Skydive"라는 이름으로 통합해, 스크린샷 요청 대신 데스크톱 화면을 실시간 스트리밍으로 보며 음성·텍스트 지시만으로 클릭·입력을 대신하는 수준까지 끌어올렸다고 주장한다.**

## 핵심 포인트

- **스크린샷 → 실시간 영상 스트리밍** — 기존 Computer Use가 화면을 캡처해 요청하는 방식이었다면, Skydive는 데스크톱 전체를 실시간 영상으로 스트리밍해 AI가 보면서 바로 클릭·입력한다고 설명한다.
- **음성을 직접 모델에 전달** — 음성을 텍스트로 변환한 뒤 처리하는 것이 아니라 음성 자체를 모델에 전달해, 사용자가 말을 마치기 전부터 작업을 시작할 수 있다고 주장한다.
- **속도 개선 주장(미확인)** — OpenAI 자체 OSWorld 2.1 평가에서 기존 ChatGPT Computer Use와 비슷한 정확도를 유지하면서 작업당 소요 시간을 11분에서 약 2분으로, 5배 이상 단축했다고 전해지나 1차 출처로 확인하지 못했다.
- **배경(교차확인)** — ***(WebSearch)*** OpenAI는 2025년 10월 전 Apple 엔지니어들이 만든 macOS AI 인터페이스 Sky를 인수했고, 이후 ChatGPT 데스크톱 앱에 음성·Computer Use 기능을 단계적으로 통합해 왔다.

## 인상 깊은 문장

> (원문·OpenAI 공식 발표문 직접 열람 실패로 인용 생략. Slack 발췌 요약과 WebSearch 2차 자료에만 의존했다.)

## 댓글

GeekNews 댓글 수·HN/Lobsters 큐레이션 여부를 확인하지 못했다. "Skydive"라는 명칭과 구체적 벤치마크 수치는 OpenAI 공식 채널에서 직접 확인하지 못한 채 Slack 발췌를 그대로 옮긴 것이라는 한계를 분명히 남긴다. Computer Use 류 기능은 매 출시마다 "N배 빨라졌다"는 자체 평가가 반복되는 영역이라 제3자 재현 전까지는 보수적으로 받아들여야 한다.

## 내 생각 · 적용점

### 핵심 전이 1 — Computer Use 경쟁 서사에 새 데이터 포인트 추가

[[2026-08-22-computer-use-skills-files-api-ga]]가 "보고 조작하고(Computer/Browser Use), 방법을 알고(Skills), 파일을 주고받는(Files)" 세 축이 독립 API로 굳어졌다고 짚었던 흐름의 연장선에서, Skydive는 "보고 조작하는" 축을 스크린샷 기반에서 실시간 스트리밍 기반으로 한 단계 올리려는 시도다. [[2026-10-27-gpt-6-1-terra-visual-reasoning-computer-use]]와 [[2026-11-05-tencent-hy4-official-release-visual-computer-use]]도 같은 축에서 "화면을 보고 직접 조작한다"는 주장을 반복해 왔다 — 매 출시마다 속도·정확도 개선을 자체 평가로만 주장한다는 패턴도 똑같이 반복된다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적)** — CRS/PMS 백오피스 화면은 여전히 다수가 레거시 웹 UI로, API가 없는 구간이 많다. 음성·텍스트 지시만으로 화면을 보고 직접 조작하는 에이전트가 실용화되면, API 연동 없이도 "예약 확정 처리를 음성으로 지시"하는 식의 자동화가 가능해질 수 있다. 다만 결제·재고 변경처럼 되돌리기 어려운 작업에 화면 조작형 에이전트를 붙이려면, 이번 글이 보여주듯 아직 벤더 자체 평가 수준의 신뢰도라는 점을 감안해 사람 승인 단계를 남겨야 한다.

## 연관 자료

- [[2026-08-22-computer-use-skills-files-api-ga]] — Computer/Browser Use·Skills·Files가 독립 API로 굳어진 배경, Skydive가 올라탄 같은 축
- [[2026-10-27-gpt-6-1-terra-visual-reasoning-computer-use]] — 같은 "화면을 보고 조작" 경쟁의 다른 벤더 사례
- [[2026-11-05-tencent-hy4-official-release-visual-computer-use]] — Computer Use 주장이 반복되는 패턴의 또 다른 사례

## 한 달 뒤 회고

*(2027-01-15 즈음 — OpenAI 공식 발표나 제3자 벤치마크로 "Skydive" 명칭과 OSWorld 2.1 수치가 확인되는지 재검색하고, 이 노트의 추정을 바로잡는다.)*

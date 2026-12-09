---
title: "OpenAI, Codex에서 앱 데모를 녹화하고 PR에 첨부하는 Capture 플러그인 공개 — 리뷰어가 브랜치를 체크아웃하지 않고도 @Capture 한 줄로 화면·동작 변화를 스크린샷·영상으로 받아본다"
source_title: "Capture: record app demos from Codex"
source_url: "https://developers.openai.com/codex/appshots"
source_name: "OpenAI (공식 문서, WebFetch로 직접 확인 못함) · 2차 보도로 교차확인"
referrer_url: "https://news.hada.io/topic?id=38633"
published_at: "미확인"
summarized_at: "2026-12-09"
category: "ai"
tags: ["openai-codex", "capture-plugin", "pr-review", "demo-recording", "code-review-ux", "record-and-replay"]
---

# OpenAI, Codex에서 앱 데모를 녹화하고 PR에 첨부하는 Capture 플러그인 공개

> 출처: OpenAI 공식 문서 추정([developers.openai.com/codex/appshots](https://developers.openai.com/codex/appshots), 직접 열람 못함) · GeekNews 경유 [news.hada.io/topic?id=38633](https://news.hada.io/topic?id=38633) · 정리일 2026-12-09
>
> **출처 한계 — 1차 소스 미열람, 2차 보도로 교차확인.** 이번 세션은 WebFetch가 모든 도메인에서 전면 차단되어(ENOTFOUND) `news.hada.io`도 OpenAI 공식 문서(`developers.openai.com`)도 직접 열람하지 못했다. WebSearch로 교차확인한 결과 RuntimeWire·AlphaSignal 등 2차 보도에서 "Capture" 플러그인의 존재와 기능(데모 영상/스크린샷 자동 생성, GitHub PR 첨부, `@Capture` 멘션 트리거, 버전 0.2.1)을 확인했으나, OpenAI의 1차 발표 페이지 본문은 직접 읽지 못했다. **Record & Replay([[2026-06-08-openai-codex-record-and-replay]])와는 다른 별개 기능**이라는 점도 2차 보도에서만 확인했다.

## 한 줄 요약

**Capture는 Codex가 실행 중인 앱을 직접 조작해 스크린샷이나 짧은 데모 영상을 만드는 플러그인이다. Codex와 대화 중에 `@Capture`로 보여줄 장면을 지정하면 Codex가 앱 조작·화면 구도·녹화 타이밍을 잡고 영상을 편집한다. 레이아웃이 바뀐 경우 변경 전후 스크린샷에 달라진 부분을 표시하고, 새 기능은 자막이 있는 영상으로 남길 수 있다. 리뷰어는 브랜치를 체크아웃하지 않고도 화면과 동작이 어떻게 바뀌었는지 바로 확인할 수 있다.**

## 핵심 포인트

- **`@Capture` 멘션으로 트리거** — Codex와 대화 중에 ***`@Capture`로 보여줄 장면을 지정***하면, Codex가 앱 조작·화면 구도·녹화 타이밍을 스스로 잡고 영상을 편집한다.
- **체크아웃 없는 리뷰** — 리뷰어가 ***브랜치를 체크아웃하지 않고도*** 화면과 동작이 어떻게 바뀌었는지 볼 수 있다는 것이 핵심 가치 제안.
- **변경 유형별 출력 포맷** — 레이아웃이 바뀐 경우 ***변경 전후 스크린샷에 달라진 부분을 표시***하고, 새로운 기능은 ***사용자가 따라가는 과정을 자막이 있는 영상***으로 남긴다.
- **(2차 보도 교차확인)** AlphaSignal에 따르면 Capture는 Demo Video, Screenshot, Auto Capture 등의 스킬을 제공하며 버전 0.2.1 수준으로, GitHub PR에 직접 영상·스크린샷을 첨부할 수 있다. Runtimewire는 공개 발표에 정확한 출시일이 명시되지 않았다고 전한다. AlphaSignal은 "아직 초기 단계"라며, OpenAI도 리뷰어에게 공유하기 전 캡처 영상에서 민감정보를 가려내라고 권고한다고 전한다.

## 인상 깊은 문장

> "리뷰어가 브랜치를 체크아웃하지 않고도 화면과 동작이 어떻게 바뀌었는지 볼 수 있다." (Slack GN⁺ 발췌)

## 댓글

**원문 미열람, 2차 보도 기준 n=2 교차확인.** GeekNews 원문의 댓글 수·큐레이션 여부는 확인하지 못했다. RuntimeWire·AlphaSignal 두 매체가 유사한 내용을 다뤘으나 둘 다 OpenAI 공식 발표의 재서술이라, 독립적 검증이라기보다 같은 1차 소스를 다르게 인용한 것에 가깝다. OpenAI 자체 발표문의 정확한 출시일·대상 플랫폼은 미확인.

## 내 생각 · 적용점

### 핵심 전이 1 — Record & Replay의 "리뷰 방향" 변주

[[2026-06-08-openai-codex-record-and-replay]]는 "사람이 Codex에게 작업을 시연해서 반복 작업을 스킬로 만드는" 입력 방향 도구였다. Capture는 반대로 ***Codex가 만든 결과를 사람에게 보여주는*** 출력 방향 도구다 — 같은 "녹화" 메타포가 입력과 출력 양쪽에서 각각 제품화된 셈. OpenAI가 "시연"이라는 인터랙션 패턴을 Codex 생태계의 핵심 UX 축으로 반복 채택하고 있다는 신호로 읽을 수 있다.

### 핵심 전이 2 — "코드 검증 병목"에 대한 비주얼 리뷰 해법

오늘 같은 배치에서 정리한 [[2026-12-09-projections-pr-structural-diff-tool]]이 "구조적 변화를 그림으로 보여줘 이해 비용을 줄이는" 접근이라면, Capture는 "UI·동작 변화를 영상으로 보여줘 체크아웃 비용을 없애는" 접근이다. 둘 다 [[2026-06-08-agentic-code-review]]가 지적한 "검증이 새 병목"이라는 문제에 서로 다른 레이어(구조 vs UI)에서 대응하는 동시대 도구군으로 묶을 수 있다.

## 호스피탈리티 / CRS 적용 포인트

**적용 가능성 있음(제한적).** CRS/PMS처럼 UI 변경이 빈번하고 비개발 스테이크홀더(운영팀·호텔 현장 담당자)가 리뷰에 참여하는 환경에서, PR마다 "체크인 화면이 이렇게 바뀐다"는 짧은 영상을 자동 첨부하면 비개발자의 리뷰 참여 장벽을 크게 낮출 수 있다. 다만 보안 민감정보(투숙객 정보가 담긴 테스트 데이터)가 녹화에 노출되지 않도록 캡처 전 데이터 마스킹이 전제돼야 한다.

## 연관 자료

- [[2026-06-08-openai-codex-record-and-replay]] — *같은 "녹화" 메타포의 반대 방향(입력용 vs 출력용) 변주*
- [[2026-12-09-projections-pr-structural-diff-tool]] — *같은 배치, 같은 날 — 코드 검증 병목에 대한 구조 레이어 대응과 짝을 이루는 UI 레이어 대응*
- [[2026-06-08-agentic-code-review]] — *"검증이 새 병목"이라는 공통 진단*

## 한 달 뒤 회고

*(2027-01-09 즈음 — OpenAI 공식 문서를 직접 열람해 Capture의 정확한 출시일·플랫폼 범위를 재확인했는지, CRS PR 리뷰에 데모 영상 자동 첨부를 실제 검토했는지 점검.)*

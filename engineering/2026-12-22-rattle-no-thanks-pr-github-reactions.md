---
title: "Anthropic의 Rattle 1,327만 줄 삭제 PR, GitHub 역대 최다 반응 기록 (GeekNews 경유, PR 세부·날짜는 다수 매체로 교차확인, 정확한 반응 수는 매체마다 불일치)"
source_title: "Anthropic의 Rattle 1,327만 줄을 통째로 삭제하자는 PR, GitHub 역대 최다 반응 기록"
source_url: "확인 불가 (Anthropic/Rattle 저장소 정확한 URL 미특정)"
source_name: "GitHub (Anthropic Rattle 저장소), 2차 보도로 교차확인"
referrer_url: "https://news.hada.io/topic?id=39403"
published_at: "2026-12-18"
summarized_at: "2026-12-22"
category: "engineering"
tags: ["anthropic", "rattle", "github", "formal-verification", "open-source-drama"]
---

# Anthropic의 Rattle 1,327만 줄 삭제 PR, GitHub 역대 최다 반응 기록

> 출처: GitHub (Anthropic Rattle 저장소), 2차 보도로 교차확인 · news.hada.io/topic?id=39403 경유 · 정리일 2026-12-22
>
> **출처 한계.** 저장소의 정확한 GitHub URL은 특정하지 못해 PR 페이지를 직접 열지는 못했다. 아래 사실관계는 다수의 독립 2차 보도가 공통으로 인용하는 내용이며, 정확한 반응 수치만 매체마다 7,000~13,000여 개로 불일치한다.

## 한 줄 요약

**"농담"이라던 PR이 역대급 반응을 모은 건, 진짜 문제는 유머가 아니라 타입이론·PL 연구자 검토 없이 나온 "증명 아티팩트"의 신뢰성이라는 작성자 본인의 항변이다.**

## 핵심 포인트

- Anthropic이 2026-12-17 ***Rattle***(x86 바이너리까지 정형 검증하는 Rust 스타일 언어)을 Apache 2.0으로 GitHub에 연구 프리뷰 공개(교차확인됨 — 이전 노트의 "프로젝트명 자체 교차확인 실패"가 이번에 해소됨).
- GitHub 사용자 ***bond15***가 2026-12-18 PR #27 "No Thanks"를 열어, 저장소 전체 59,151개 파일·13,271,239줄을 한 커밋으로 삭제하는 변경을 제안(교차확인됨, 세부 숫자는 Slack 발췌와 2차 보도가 일치).
- Anthropic의 자동 리뷰 봇 ***Claude Approvals***가 2026-12-18 이 변경을 막았다 — 사유는 "2,000개 미만 파일·1,000개 미만 폴더까지만 읽을 수 있음"(교차확인됨). PR은 끝내 머지되지 않음.
- 반응 수는 매체마다 7,000~13,000여 개로 제각각(Slack 발췌는 "1만 3천 개"로 기록) — ***정확한 수치보다 "역대급"이라는 방향성만 신뢰할 수 있다.***
- 작성자 bond15는 이후 "농담으로 올렸지만, 진짜 문제는 ***타입이론·프로그래밍 언어 연구자들의 검토 없이 나온 저품질·검증 어려운 증명 아티팩트***"라고 입장을 밝힘(교차확인됨).
- 같은 날(2026-12-18) Anthropic 공동창업자 Sam McCandlish가 ***LLM 사전학습 연구 제한 방침***을 발표한 것과 시점이 겹쳤고, 두 사건이 같은 반(反)Anthropic 정서의 결과물로 함께 보도됨(교차확인됨).

## 인상 깊은 문장

> "농담으로 올린 PR이지만, 진짜 하고 싶은 말은 타입이론과 PL 연구자들의 입력 없이 나온 증명 아티팩트에 대한 우려다" — 작성자 bond15의 입장 (2차 보도 의역, 1차 발언 원문 직접 확보는 못함)

## 댓글

GeekNews 댓글 수는 news.hada.io 접속 차단으로 미확인. Slack 발췌 기준 "반응 1만 3천 개, 댓글 1,400개"(2026-12-21 시점 추정 수치, 이후 변동 가능).

## 내 생각 · 적용점

이 노트는 [[2026-12-19-anthropic-rattle-formal-verification-language]]의 "프로젝트명 자체 교차확인 실패"를 해소하는 직접 후속이다 — Rattle은 실존하며 12월 17일 공개가 맞다. 또한 Claude Approvals가 "대형 diff는 아예 못 읽어서" 리뷰를 막았다는 디테일은, AI 리뷰 봇에게 "파일 수·폴더 수 상한"이라는 숨은 한계가 있음을 보여준다 — [[2026-11-18-claude-code-team-verification-approach]]와 바로 연결되는 지점.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적) — 대량 파일을 한 번에 지우거나 바꾸는 PR을 AI 리뷰어가 "용량 초과로 못 읽고 통과시켜버리는" 실패 모드는, CRS/PMS 배포 파이프라인에서도 대규모 마이그레이션 PR에 AI 리뷰를 전적으로 맡기면 안 된다는 경계로 참고할 만하다.

## 연관 자료

- [[2026-12-19-anthropic-rattle-formal-verification-language]] — 직접 후속(프로젝트 실존 확인).
- [[2026-12-22-ai-luck-anthropic-pretraining-restriction]] — 같은 주의 반(反)Anthropic 정서 계열(이번 배치의 다른 노트).

## 한 달 뒤 회고

- 2027-01-22 즈음: Rattle이 실제 외부 기여를 받기 시작했는지(README가 "기여 비수용"이라 했으므로), No Thanks PR이 끝내 어떻게 처리됐는지 점검.

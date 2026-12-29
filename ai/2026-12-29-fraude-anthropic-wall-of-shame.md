---
title: "Fraude, Anthropic을 둘러싼 52건의 논란을 1차 자료·커뮤니티 보고로 나눠 기록하는 공개 아카이브(GitHub 직접 확인)"
source_title: "edison-land/fraude"
source_url: "https://github.com/edison-land/fraude"
source_name: "GitHub (edison-land/fraude), GeekNews(id=39897) 경유"
referrer_url: "https://news.hada.io/topic?id=39897"
published_at: "확인 불가"
summarized_at: "2026-12-29"
category: "ai"
tags: ["anthropic", "wall-of-shame", "evidence-archive", "accountability", "github-direct-confirmed"]
---

# Fraude, Anthropic을 둘러싼 52건의 논란을 1차 자료·커뮤니티 보고로 나눠 기록하는 공개 아카이브

> 출처: [edison-land/fraude](https://github.com/edison-land/fraude) (GitHub, 직접 확인) · GeekNews 경유(news.hada.io/topic?id=39897) · 정리일 2026-12-29

## 한 줄 요약

**Fraude("Anthropic Wall of Shame")는 2023년 10월부터 2026년 12월까지 Anthropic을 둘러싼 정책·법률·신뢰성·품질·안전 분야 ***논란 52건***을, 1차 출처와 커뮤니티 보고로 각각 구분해 기록하는 이중언어(영·중) 공개 증거 아카이브다.**

## 핵심 포인트

- GitHub 직접 확인 기준 5개 차원 라벨: Policy 26건, Legal 9건, Reliability 7건, Quality 3건, Safety 7건(합 52건, EX-001~EX-052) — Slack 발췌가 말한 "정책·법률·신뢰성·품질·안전 5개 분야"와 정확히 일치한다.
- 출처 유형은 Primary Source(공식 발표·법원 문서·당사자 GitHub 이슈 등)와 Community Report로 나뉘며, ***각각 26건씩 정확히 반반***이다. Slack 발췌의 "1차 자료 26건과 커뮤니티 보고 26건"과 일치한다.
- 데이터 단일 기준은 `data/threads.json`과 `public/evidence/`이고, 기여는 GitHub Issue 템플릿(Primary Evidence / Community Report)이나 PR로 받으며 `main` 머지 시 자동 검증·GitHub Pages 배포된다.
- 라이선스는 ***MITNC-1.0*** — Anthropic과 그 관련 크롤러·모델에는 MIT 조건이 적용되지 않는다는 비영리·비호환 라이선스.
- GitHub 직접 확인 기준 스타 41, 포크 3, 열린 이슈 4, 열린 PR 1 — 아직 소규모 프로젝트다.

## 인상 깊은 문장

> "Fraude — Anthropic Wall of Shame. Bilingual (EN / 中文) public evidence archive." (GitHub 저장소 설명, 직접 확인)

## 댓글

GitHub README를 직접 열람해 분류 체계·건수·라이선스·스타 수를 1차 소스로 확인했다. 다만 `news.hada.io`는 egress 차단으로 hada 댓글·HN/Lobsters 반응은 확인 불가. 저장소 개설일은 README에 명시되지 않아 "언제 이 아카이브 프로젝트가 시작됐는지"는 확인하지 못했다 — 기록 대상 기간(2023-10~2026-12)과 프로젝트 자체의 개설 시점을 혼동하지 않는다.

## 내 생각 · 적용점

이 프로젝트는 [[2026-12-24-anthropic-developer-backlash-rsi-thesis]]가 짚은 "Anthropic이 개발자를 영원히 필요로 하진 않는다"는 구조적 불신이 ***제도화된 형태***로 보인다 — 산발적인 불만 글이 아니라, 증거를 등급(1차/커뮤니티)으로 분류하고 PR 리뷰·자동 검증까지 갖춘 아카이브로 조직됐다는 점이 특징이다. "MITNC-1.0" 라이선스(대상 기업만 MIT 조건에서 배제)는 오픈소스 라이선스를 항의 수단으로 쓰는 새로운 패턴으로, 같은 Slack 메시지 묶음에 올라온 [[2026-12-29-declaude-community-movement]](Claude 구독 해지·이전 운동)와 사실상 같은 반 Anthropic 정서를 공유하되, 이쪽은 "행동 촉구"보다 "기록·추적"에 집중한다는 차이가 있다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 특정 AI 벤더에 대한 반감 아카이브 자체는 B2B 호스피탈리티/CRS 도메인에 직접 적용점이 없다. 다만 벤더를 선택할 때 "공식 발표만 보지 말고, 이런 제3자 증거 아카이브로 과거 신뢰성 이슈를 교차확인한다"는 벤더 실사(due diligence) 습관은 일반 원칙으로 참고할 수 있다.

## 연관 자료

- [[2026-12-24-anthropic-developer-backlash-rsi-thesis]] — 같은 "Anthropic 구조적 불신" 흐름, 이 아카이브가 그 불신을 증거로 제도화한 형태.
- [[2026-12-29-declaude-community-movement]] — 같은 반 Anthropic 정서를 공유하되 "행동 촉구"에 집중하는 거울상 사례.

## 한 달 뒤 회고

2027-01-29 즈음: 아카이브가 52건에서 얼마나 늘었는지, 스타·기여자 수 변화로 화제성이 유지됐는지 확인한다.

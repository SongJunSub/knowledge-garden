---
title: "구글, Gemini Carbon·Neon에 암호 해독 제한 적용(DeepMind 공식 추정, 1차 원문 접속 전면 차단·다수 2차 보도 교차확인) — Anthropic·OpenAI에 이은 세 번째 동참"
source_title: "확인 불가 (DeepMind 공식 블로그 원문 직접 접속 실패)"
source_url: "https://deepmind.google/models/model-cards/gemini-4-carbon/"
source_name: "Google DeepMind 공식 발표 추정, 1차 원문 접속 전면 차단·9to5google 등 다수 2차 보도 교차확인"
referrer_url: "https://news.hada.io/topic?id=39811"
published_at: "2026-12-27 (추정, 소스 간 날짜 약간 엇갈림)"
summarized_at: "2026-12-28"
category: "ai"
tags: ["google-deepmind", "gemini", "cryptography", "nsa", "pqc", "anthropic", "openai", "출처한계"]
---

# 구글, Gemini Carbon·Neon에 암호 해독 제한 적용

> 출처: 확인 불가 (Google DeepMind 공식 발표 추정, 1차 원문 접속 전면 차단·2차 보도 교차확인) · GeekNews 경유(news.hada.io/topic?id=39811) · 정리일 2026-12-28

## 한 줄 요약

**Google DeepMind가 최신 Gemini 모델 Carbon·Neon에 암호 해독뿐 아니라 암호 안전성에 영향을 줄 수 있는 일부 수학·계산 복잡도 연구까지 막는 안전장치를 적용했다 — NSA 요청으로 Google·OpenAI·Anthropic이 이미 AI 기반 암호 연구를 일시 중단했다는 2026-12-06 로이터 보도의 연장선이다.**

## 핵심 포인트

- Google DeepMind가 "cryptanalysis safeguards"(암호 해독 안전장치)를 최신 Gemini 모델 ***Carbon***과 ***Neon***에 적용하기 시작했다고 다수 매체(9to5google, mlq.ai, securityonline.info 등)가 동시 보도했다. "Carbon"·"Neon"은 DeepMind 공식 모델 카드 URL(`deepmind.google/models/model-cards/gemini-4-carbon/`)이 존재해 실존 코드명으로 교차확인됐다 — Neon은 Carbon에서 파생된 사이버보안 특화 모델로 소개된다.
- 제한 대상은 셋이다: (1) 널리 쓰이는 암호 체계의 직접 해독, (2) 암호 체계가 의존하는 수학적 난해성 가정(hardness assumption)을 약화시키는 연구, (3) 복잡도 클래스 간 격차를 좁히는 연구 — Slack 발췌의 "일부 수학·계산 복잡도 연구 포함"과 일치한다.
- 허용되는 영역은 양자내성암호(PQC)로의 코드 이식, 방어용 암호 라이브러리 구현, 교과서 수준의 암호학 학습이다.
- 배경 맥락: 2026-12-06 로이터 보도에 따르면 NSA 요청으로 Google·OpenAI·Anthropic이 AI 기반 암호 연구를 이미 일시 중단했고, NSA는 결과 사전 검토·보안 인가 요구 등 추가 규제를 검토 중이다. Anthropic·OpenAI는 12월 공동성명으로 ***먼저*** 유사 제한을 발표했다 — 이번 구글 발표는 ***세 번째 동참***인 셈이다.
- Google이 Generative AI Prohibited Use Policy를 업데이트해 이 제한을 명문화할 예정이라는 보도가 있으나, 아직 반영 전이라는 보도도 있어 엇갈린다.

## 인상 깊은 문장

(1차 공식 발표문 원문 직접 인용 불가 — 2차 보도 스니펫 종합으로 대체)

> "cryptanalysis safeguards"가 적용되는 범위는 "직접 해독"뿐 아니라 "암호 안전성에 영향을 줄 수 있는 수학·계산 복잡도 연구"까지 포함한다 (WebSearch 종합, 2차 보도 요약)

## 댓글

`news.hada.io`는 11일 이상 연속 차단 상태를 유지했고, `deepmind.google`을 포함한 1차·2차 출처 전체가 WebFetch로 접속 차단(ENOTFOUND)됐다 — 이 노트는 전적으로 WebSearch 스니펫에 의존했다. "미국 정부·보안 전문가와 논의해 결정했다"는 Slack 발췌 문구를 뒷받침하는 구글 공식 문구는 직접 확인하지 못했고(간접 보도로만 유추), 발표 정확한 날짜(12/27 vs 12/28), "Gemini 4"라는 버전 표기 여부도 소스 간 약간 엇갈린다. 거부율(false positive rate)이나 이의제기 절차가 공개됐는지도 확인하지 못했다. GeekNews 댓글은 원문 차단으로 미확인.

## 내 생각 · 적용점

이 글은 이 가든에 이미 쌓인 "AI와 암호학" 연작의 세 번째 벤더 참여 사례다. [[2026-12-09-anthropic-bans-cryptography-attack-development]]와 [[2026-12-09-cryptography-community-plea-against-llm-restriction]]이 Anthropic·OpenAI의 제한과 암호학계의 반발을 다뤘고, [[2026-12-12-cryptographers-demand-model-access-anthropic-openai]]는 그 반박까지 기록했는데, 이번 구글의 동참으로 ***3대 프론티어 벤더가 전부*** 같은 방향으로 움직였다는 게 확정된다. [[2026-12-10-internet-needs-new-locks-dont-let-nsa-choose]]가 "기관 승인보다 공개 검증된 강건함이 오래 간다"고 주장했던 맥락에서 보면, 이번 사례는 NSA 같은 단일 기관의 요청이 세 경쟁사의 정책을 동시에 바꿨다는 점에서 그 우려가 현실화된 사례로 읽힌다.

흥미로운 건 제한 범위가 "직접 해독"을 넘어 "수학·계산 복잡도 연구"까지 번졌다는 점이다 — 암호학계가 우려했던 "암호 분석을 막으면 안전성 증명도 막힌다"([[2026-12-09-cryptography-community-plea-against-llm-restriction]])는 경고가 그대로 적중한 셈이다. 세 벤더가 거의 동일한 범위로 제한선을 그었다는 건 개별 회사의 판단이라기보다 NSA 요청이라는 ***단일 압력원***이 업계 전체 정책을 동시에 수렴시켰다는 뜻이다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 이 글은 국가안보·암호학 정책 영역이라 B2B 호스피탈리티/CRS 도메인과는 접점이 없다. 굳이 전이 가능한 원칙만 남기면 "단일 정부기관의 비공개 요청이 복수 벤더의 API 사용 정책을 동시에 바꿀 수 있다"는 점인데, 이는 CRS가 특정 LLM 벤더에 과도하게 의존할 때의 ***벤더 종속 리스크***를 재확인하는 정도로만 참고한다.

## 연관 자료

- [[2026-12-09-anthropic-bans-cryptography-attack-development]] — 3대 벤더 중 Anthropic의 먼저 발표된 제한 정책.
- [[2026-12-09-cryptography-community-plea-against-llm-restriction]] — "암호 분석 제한이 안전성 증명도 막는다"는 우려, 이번 구글 사례에서 그대로 적중.
- [[2026-12-12-cryptographers-demand-model-access-anthropic-openai]] — 암호학계의 직접 반박, 세 번째 벤더 동참 이전의 저항.
- [[2026-12-10-internet-needs-new-locks-dont-let-nsa-choose]] — "기관 승인보다 공개 검증이 오래 간다"는 우려가 이번 사례로 현실화.

## 한 달 뒤 회고

2027-01-28 즈음: `deepmind.google` 접속이 풀렸다면 공식 발표문 원문으로 제한 범위·날짜를 1차 소스로 재확인하고, NSA의 추가 규제(사전 검토·보안 인가)가 실제로 도입됐는지 점검한다.

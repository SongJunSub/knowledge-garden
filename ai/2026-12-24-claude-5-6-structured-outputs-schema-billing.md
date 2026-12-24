---
title: "Claude 5.6, 구조화 출력 스키마 준수 미보장 + 실패 시 과금 (Anthropic 공식 문서 직접 확인) — 벤더 문서는 '드문 경우'라 하는데 커뮤니티는 리스크로 읽는다"
source_title: "Claude 5.6, JSON 스키마 준수 보장 없애고 스키마를 지키지 못한 응답에도 과금"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs"
source_name: "GeekNews"
referrer_url: "https://news.hada.io/topic?id=39572"
published_at: "2026-12-24"
summarized_at: "2026-12-24"
category: "ai"
tags: ["claude", "structured-outputs", "anthropic", "billing", "api"]
---

# Claude 5.6, 구조화 출력 스키마 준수 미보장 + 실패 시 과금

> 출처: [Claude 5.6, JSON 스키마 준수 보장 없애고 스키마를 지키지 못한 응답에도 과금](https://news.hada.io/topic?id=39572) (GeekNews 경유) · 정리일 2026-12-24

## 한 줄 요약
**Anthropic 공식 문서는 스키마 검증 실패 시 과금을 "드문 경우"라고 쓰지만, 그 문장 자체가 과금이 실제로 일어날 수 있다는 걸 공식 인정한 것이다.**

## 핵심 포인트
- Anthropic은 Claude 5.6부터 구조화 출력(Structured Outputs)에서 ***지정한 JSON 스키마 준수를 보장하지 않으며***, 스키마를 지키지 못한 응답에도 요금을 부과
- API를 직접 호출하면 스키마 준수 실패 시에도 ***HTTP 200***을 반환하며, 공식 SDK도 자동 재시도하지 않음 — 앱에서 `stop_reason`이 `schema_enforcement_failed`인지 직접 확인해야 함
- JSON 출력이나 도구 호출 전에 생성했지만 API로 반환하지 않은 텍스트에도 요금이 부과될 수 있고, 이 토큰도 출력 한도에 포함됨
- (교차확인) Anthropic 공식 문서(`platform.claude.com/docs/.../structured-outputs`)의 Considerations 절에 "You might be billed in the **rare case** when Claude isn't able to match your schema"라는 문장이 실제로 존재 — Slack 발췌가 과장이 아니라 공식 문서 그대로임을 확인
- 같은 문서에서 `stop_reason`을 확인하라는 "Troubleshooting structured outputs #schema-enforcement-failed" 링크도 실재

## 인상 깊은 문장
> "You might be billed in the rare case when Claude isn't able to match your schema." (Anthropic 공식 structured outputs 문서, Considerations 절)

## 댓글
hada 댓글 수 확인 불가(news.hada.io 세션 차단). 단, 이번 건은 **원문(Anthropic 공식 문서)을 직접 WebFetch로 확인**해 GeekNews 발췌의 핵심 주장(과금·HTTP 200·stop_reason 체크 필요성)이 전부 일치함을 교차검증했다. 다만 벤더 문서는 "rare case"로 축소 표현하는 반면 커뮤니티(GeekNews 제목)는 "과금"이라는 단어를 전면에 내세운다는 **프레이밍 차이**가 있다 — 빈도에 대한 체감이 벤더와 사용자 사이에서 갈릴 수 있다.

## 내 생각 · 적용점
- [[2026-12-22-claude-opus-sonnet-5-6-release]]에서 다룬 Claude 5.6 출시 직후 나온 세부 정책 변화로, "출시 발표"와 "약관/과금 세부사항"은 따로 추적해야 한다는 교훈을 다시 확인시킨다.
- 구조화 출력을 신뢰성 100%로 가정하고 다운스트림 로직을 짜면 안 된다는 점 — `stop_reason` 체크를 파이프라인에 필수 단계로 넣어야 한다.

## 호스피탈리티 / CRS 적용 포인트
적용 가능성 높음. CRS/PMS 연동에서 Claude의 구조화 출력(예: 예약 요청 이메일 파싱 → JSON, 리뷰 텍스트 분류)을 쓴다면, (1) 응답의 `stop_reason`을 매 호출마다 검사하는 코드를 필수로 넣고 (2) 실패 시 과금될 수 있다는 전제로 비용 모니터링에 "스키마 실패율" 지표를 추가해야 한다. 특히 멀티테넌트 환경에서는 실패율이 튀는 패턴 자체가 입력 데이터 품질 이상 신호일 수 있어 운영 대시보드에 넣을 가치가 있다.

## 연관 자료
- [[2026-12-22-claude-opus-sonnet-5-6-release]] — 같은 모델 세대의 출시 소식, 이 글은 그 뒤에 드러난 과금 세부사항.
- [[2026-09-20-jev-structured-output-interesting-again]] — 구조화 출력 자체에 대한 이전 논의와 연결.

## 한 달 뒤 회고 (2027-01-24)
2027-01-24 즈음, 실제로 CRS 쪽 Claude API 연동 코드에 `stop_reason` 체크가 들어가 있는지, 스키마 실패로 인한 과금 사례가 있었는지 점검한다.

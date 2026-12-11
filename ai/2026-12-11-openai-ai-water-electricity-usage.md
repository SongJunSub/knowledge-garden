---
title: "AI는 물과 전기를 얼마나 사용할까? (OpenAI, GeekNews 경유, WebSearch 교차확인) — 평균이 중앙값의 9배라는 사실이 숫자 하나보다 중요하다"
source_title: "How much water and electricity does AI use?"
source_url: "https://openai.com/index/how-much-water-and-electricity-does-ai-use/"
source_name: "OpenAI"
referrer_url: "https://news.hada.io/topic?id=38712"
published_at: "2026-12-09"
summarized_at: "2026-12-11"
category: "ai"
tags: ["ai-economics", "data-center", "energy", "sustainability", "openai"]
---
# AI는 물과 전기를 얼마나 사용할까?

> 출처: [How much water and electricity does AI use?](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) (OpenAI) · 정리일 2026-12-11
>
> **출처 한계**: `openai.com`은 이번 세션에서 WebFetch가 ENOTFOUND로 막혀 원문을 직접 열람하지 못했다. WebSearch로 AI Weekly, DataCenterDynamics, Yahoo 등 2차 보도를 교차확인해 숫자를 재구성했으며, 원문의 정확한 방법론(샘플링 비율, 데이터센터 선정 기준)은 2차 보도 수준에서만 확인됐다.

## 한 줄 요약

**OpenAI가 2026년 7월 ChatGPT·Codex의 실제 요청과 데이터센터 기록을 분석해, 요청당 전력 사용량은 중앙값 0.33Wh·평균 2.9Wh, 데이터센터 직접 물 소비는 중앙값 0.002mL·평균 0.97mL라고 공개했다 — 평균이 중앙값의 9배에 달한다는 격차 자체가 핵심 메시지다.**

## 핵심 포인트

- **중앙값과 평균의 격차가 메시지다** — 전력은 중앙값 0.33Wh인데 평균은 2.9Wh(약 9배), 데이터센터 물 소비는 중앙값 0.002mL인데 평균 0.97mL(약 485배)다. 코드베이스를 대대적으로 수정하는 것 같은 소수의 긴 작업이 평균을 끌어올린다는 설명은, "전형적인 질문 하나"의 비용과 "전체 트래픽의 평균 비용"을 혼동하면 안 된다는 뜻이다.
- **두 종류의 물 소비를 분리해 측정** — 데이터센터가 직접 쓰는 물(냉각 등)과, 그 전기를 만드는 발전 과정에서 쓰이는 간접 물을 나눠 보여준다. 미국 시설 기준 발전용 물 소비는 중앙값 0.91mL·평균 11mL로, 데이터센터 직접 소비보다 오히려 더 크다 — "AI가 물을 쓴다"는 비판의 상당 부분은 실은 전력망의 발전 방식 문제라는 뜻이다.
- **효율은 개선 중** — WebSearch로 확인한 바로는 2026년 3월~7월 사이 평균 전력 사용량이 27%, 평균 데이터센터 물 사용량이 49% 줄었다고 한다(같은 기간 평균 토큰 사용량은 늘었음에도). 모델·인프라 효율화가 수요 증가를 상쇄하고 있다는 신호다.
- **의도적으로 뺀 항목들** — 이 수치는 모델 학습, API 트래픽, 데이터센터 건설, 칩 제조 비용을 포함하지 않는다. 플래그십 모델 하나의 사전학습 비용만 따로 "서비스되는 질의당 2.43Wh"로 환산해 별도 제시한다고 알려져 있다 — 즉 실제 "총 환경 비용"은 이 공식 수치보다 크다.

## 인상 깊은 문장

> "The median query used about 0.33 watt-hours... The average is much higher, about 2.9 Wh, because a small share of long, demanding jobs use far more power than typical queries." — WebSearch 2차 보도 교차확인 요약.

## 댓글

GeekNews 원문 댓글 수·반응은 이번 세션에서 확인하지 못했다(news.hada.io 접속 차단). OpenAI 자체 발표이므로 "회사가 자사 환경 비용을 축소 보고할 유인이 있다"는 이해관계를 전제하고 읽어야 한다. 2025년 6월 샘 알트먼이 공개했던 "쿼리당 0.34Wh" 수치와 비슷해 보이지만, 방법론이 달라 직접 비교는 불가능하다는 점도 2차 보도에서 공통으로 지적된다.

## 내 생각 · 적용점

### 핵심 전이 — "지능을 전기처럼 취급한다"는 프레임의 숫자 버전

[[2026-10-23-ai-native-handbook-2026-intelligence-as-electricity]]는 AI를 전기 같은 범용 인프라로 보는 프레임을 다뤘는데, 이 글은 그 프레임에 구체적인 숫자를 붙인다 — 지능이 전기처럼 "싸고 흔해진다"는 서사와, 그 지능을 만드는 데 실제로 전기·물이 들어간다는 물리적 제약은 양립하지만 긴장 관계에 있다. [[2026-07-24-bessemer-ai-data-center-stack]]의 데이터센터 투자 스택 논의와 묶어 보면, "토큰당 비용"을 말할 때 추론 비용뿐 아니라 환경 비용까지 포함해야 완전한 그림이 된다는 교훈을 얻을 수 있다.

### Claude/에이전트 활용 관점

이 사용자가 Claude Code 등 코딩 에이전트를 반복 호출하는 워크플로우를 쓸 때, "짧은 질문"과 "코드베이스 전체를 훑는 긴 작업"의 비용 격차가 9배 이상 벌어진다는 사실은 실무적으로 유효하다 — 긴 컨텍스트·대규모 리팩터링 작업을 작은 단위로 쪼개 쓰는 것이 비용·속도 양쪽에서 유리할 수 있다는 근거로 참고할 만하다.

## 호스피탈리티 / CRS 적용 포인트

**멀다.** 온다의 CRS/PMS 운영에서 AI 추론 비용의 환경 영향을 직접 측정하거나 공개할 유인은 크지 않다. 다만 "평균값만 보고 전형적 비용을 판단하지 말라"는 통계적 원칙은, CRS의 API 호출 비용이나 응답 시간 지표를 리포팅할 때도 중앙값과 평균을 함께 제시해야 한다는 점으로 참고할 수 있다.

## 연관 자료

- [[2026-10-23-ai-native-handbook-2026-intelligence-as-electricity]] — 계열, "지능을 전기처럼 취급한다"는 프레임의 숫자 근거
- [[2026-07-24-bessemer-ai-data-center-stack]] — 느슨한 연결, 데이터센터 투자/비용 구조
- [[2026-05-17-amazon-token-burning-goodharts-law]] — 반증/대조, 토큰 소비량 자체를 목표로 삼을 때의 왜곡 위험

## 한 달 뒤 회고

- 2027-01-11 즈음: OpenAI 원문에 직접 접속 가능해지면 샘플링 방법론과, 경쟁사(Anthropic, Google)가 유사 수치를 공개했는지 비교.

---
title: "Boris Cherny, \"우리는 소프트웨어 특이점에 진입하고 있다\" — 기획보다 만드는 게 빨라지는 지점"
source_title: "확인 불가 (Boris Cherny 원 게시물 특정 실패, 2차 보도 다수로 재구성)"
source_url: "https://officechai.com/ai/we-are-entering-the-software-singularity-claude-code-creator-boris-cherny/"
source_name: "OfficeChai 외 다수 2차 보도 (WebFetch 차단, WebSearch 요약 의존)"
referrer_url: "https://news.hada.io/topic?id=39591"
published_at: "2026-12-22 (2차 보도 날짜 기준)"
summarized_at: "2026-12-24"
category: "ai"
tags: ["boris-cherny", "claude-code", "anthropic", "software-singularity", "ai-coding"]
---

# Boris Cherny, "우리는 소프트웨어 특이점에 진입하고 있다"

> 출처: [GeekNews 토픽](https://news.hada.io/topic?id=39591) · 2차 보도(OfficeChai, oodaloop, Fortune 등) · 정리일 2026-12-24
>
> **출처 한계**: `news.hada.io`와 OfficeChai 등 1차·2차 보도 사이트 모두 이 세션에서 WebFetch 차단(ENOTFOUND). WebSearch 요약으로 핵심 주장과 수치를 재구성했으나, Boris Cherny 본인의 원 게시물(블로그/트윗)을 직접 확인하지 못했다. "Claude가 작성한 코드 비중이 거의 100%"라는 수치는 여러 2차 보도에 반복 등장하지만 Anthropic 공식 데이터로 교차확인하지 못했다.

## 한 줄 요약

**Claude Code 창시자 Boris Cherny는 소프트웨어를 기획하는 것보다 만드는 게 더 빨라지는 지점, 즉 "소프트웨어 특이점"에 진입하고 있다고 진단하며 — 이는 AI가 사람보다 똑똑해야 한다는 뜻이 아니라, 아이디어를 실제 작동하는 소프트웨어로 바꾸는 속도가 사람이 다음에 뭘 만들지 결정하는 속도를 추월했다는 뜻이다.**

## 핵심 포인트

- **특이점의 정의가 다르다** — 소프트웨어 특이점은 AI가 사람보다 똑똑해지는 시점이 아니라, ***아이디어를 작동하는 소프트웨어로 바꾸는 속도가 사람의 의사결정 속도를 추월하는 시점***이다.
- **추상화 전환마다 마찰이 10분의 1씩 감소** — 어셈블리어 → 고급 언어 → AI 프롬프트로 넘어갈 때마다, 원하는 것을 소프트웨어로 구현하는 데 드는 마찰이 ***약 10분의 1씩*** 줄어들었다는 틀을 제시한다.
- **Anthropic 내부 수치(교차확인 실패)** — Claude가 작성한 코드 비중이 2025년 2월 한 자릿수 초반에서 현재 ***거의 100%***에 이른다고 주장하며, 2차 보도는 15개월 뒤 80% 이상이라는 중간 수치도 전한다.
- **본인은 1년 넘게 코드를 직접 작성하지 않음** — Boris Cherny 본인도 1년 넘게 ***코드를 한 줄도 직접 작성하지 않았다***고 밝혔다(2026년 6월 Fortune 보도의 "8개월" 발언과 시점이 다름에 유의).

## 인상 깊은 문장

> "소프트웨어 특이점에 필요한 건 사람보다 똑똑한 기계가 아니라, 사람이 다음에 뭘 만들지 결정하는 것보다 빨리 아이디어를 소프트웨어로 바꾸는 AI다." (2차 보도 요약 재구성, 원문 직접 인용 아님)

## 댓글

**확인 불가.** hada 댓글 수를 대조하지 못했다. **읽을 때 감안**: Claude Code 창시자 본인의 주장이라, 자사 제품을 특이점의 증거로 내세우는 프레이밍 자체가 홍보성일 수 있다. 또한 "거의 100%"라는 수치와 과거 인터뷰들의 수치(80%대, 8개월 등)가 시점마다 조금씩 다르게 보도돼, 발언이 반복·재사용되며 숫자가 매번 조금씩 올라가는 패턴도 의심해볼 만하다.

## 내 생각 · 적용점

가든에는 이미 Boris Cherny/Claude Code 계열 노트가 쌓여 있다 — [[2026-08-03-boris-cherny-unhobbling-claude-code]](제품 방향론), [[2026-09-21-boris-cherny-often-wrong]]("나는 자주 틀린다", 계획의 자기인식 한계). 이번 글은 그 연장에서 "제품 피봇" 이야기가 아니라 **"소프트웨어 산업 자체의 변곡점"**을 주장한다는 점이 다르다. 흥미로운 대조는 [[2026-12-23-claude-5-6-usage-review-anthropic-permission]]과의 관계다 — 한쪽(이 글)은 "만드는 속도가 특이점급으로 빨라졌다"고 말하는데, 다른 쪽은 "그 속도가 Anthropic이 허락하는 범위 안에서만 발휘된다"고 짚는다. 특이점의 실체가 "기술적 가속"과 "벤더가 허용하는 가속"으로 나뉘어 있다는 걸 두 노트를 겹쳐 보면 알 수 있다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). "기획보다 만드는 게 빨라졌다"는 주장이 사실이라면, CRS 신기능 개발에서 병목은 더 이상 구현이 아니라 ***무엇을 만들지 결정하는 기획·우선순위 과정***으로 옮겨간다는 뜻이다 — 실제로 Claude Code·Claude를 CRS 내부 도구 개발에 쓸 때, 구현 속도보다 요구사항 정의·QA 체인이 병목이 되고 있는지 점검해볼 원칙으로 참고할 만하다.

## 연관 자료

- [[2026-09-21-boris-cherny-often-wrong]] — 같은 인물의 다른 발언, "계획의 자기인식 한계"
- [[2026-08-03-boris-cherny-unhobbling-claude-code]] — Claude Code 제품 방향론
- [[2026-12-23-claude-5-6-usage-review-anthropic-permission]] — 대조: 가속은 "벤더가 허락하는 범위" 안에서만

## 한 달 뒤 회고 (2027-01-24)

- Boris Cherny의 원 게시물을 특정할 수 있는지, "거의 100%" 수치가 Anthropic 공식 자료로 확인되는지 점검.

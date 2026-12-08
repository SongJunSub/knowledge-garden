---
title: "그럼 이제 모든 소프트웨어가 무료라는 건가? (GeekNews 경유, ArtCraft/LightCraft·DesignCraft 추정) — Adobe의 해자는 복제하기 어려운 기능이 아니라 업계 표준 파일 형식과 전문가의 작업 습관이었다"
source_title: "미확인 (원문 매체·저자 특정 실패, ArtCraft 계열 LightCraft·DesignCraft 사용기로 추정)"
source_url: "https://news.hada.io/topic?id=38546"
source_name: "GeekNews, 원문 미확인"
referrer_url: "https://news.hada.io/topic?id=38546&utm_source=slack&utm_medium=bot&utm_campaign=T02M82VMZ"
published_at: "확인 불가"
summarized_at: "2026-12-08"
category: "engineering"
tags: ["artcraft", "photocraft", "lightcraft", "designcraft", "adobe", "vibe-coding", "moat", "subscription-economy"]
---

# 그럼 이제 모든 소프트웨어가 무료라는 건가? (GeekNews 경유, ArtCraft/LightCraft·DesignCraft 추정)

> 출처: GeekNews [id=38546](https://news.hada.io/topic?id=38546) 경유, 원문 매체·저자 미특정 · Slack `#개발-뉴스-dev-news` 채널 경유 · 정리일 2026-12-08
>
> **출처 한계**: `news.hada.io`는 이 세션에서 egress 차단(ENOTFOUND)으로 WebFetch가 불가능했다. Slack 발췌가 언급한 "LightCraft"·"DesignCraft"라는 앱 이름으로 WebSearch 교차확인한 결과, 개발자 Brandon Thomas가 Anthropic Opus 5.5로 "바이브 코딩"해 Rust로 재구현한 오픈소스 Adobe Creative Cloud 대체 스위트 **ArtCraft**의 하위 앱들로 확인된다(설치 무료, 구독 없음, 수익은 AI 생성 기능 사용료에서). LightCraft는 Lightroom Classic이 아니라 Lightroom CC급을 노린 "개발 중" 단계이고, DesignCraft는 InDesign 스타일(다중 페이지, 연결 텍스트 프레임, 문단 스타일, PDF 출력)을 갖췄지만 역시 "개발 중"으로 보도된다. 다만 이 Slack 글이 정확히 어느 매체의 "직접 사용기"인지는 특정하지 못했다.

## 한 줄 요약

**AI로 만든 Adobe 대체 도구 ArtCraft를 써보니 사진 보정 도구 LightCraft는 기대 이상으로 작동했지만 편집 도구 DesignCraft는 아직 InDesign을 대체하기엔 부족했다는 사용기 — Adobe의 진짜 해자는 복제하기 어려운 기능이 아니라 업계 표준 파일 형식과 전문가의 수십 년 작업 습관, 그리고 구독 전환이 만든 전환 비용이었다.**

## 핵심 포인트

- AI로 만든 Adobe 대체 도구를 직접 사용해 보니, **LightCraft**는 간단한 사진 보정에 기대 이상으로 잘 작동했지만 **DesignCraft**는 아직 InDesign을 대체하기에 부족했음
- Adobe의 강점은 방대한 기능뿐 아니라 ***업계 표준이 된 파일 형식***, 전문가의 작업 흐름과 오랜 사용 습관에 깊이 자리 잡은 생태계에 있었음
- **Creative Cloud 전환**에 따른 영구 라이선스 폐지, 가입을 유도하는 다크 패턴과 해지 수수료는 고객과 Adobe의 관계를 근본적으로 바꿨음
- 소프트웨어의 진짜 해자는 복제하기 어려운 기능보다 수십 년 쌓인 전문가 습관·표준 파일 형식 잠금이라는 결론(Slack 발췌가 여기서 끊김)
- (WebSearch 교차확인) ArtCraft는 PhotoCraft·FilmCraft·LightCraft·DesignCraft 등 7개 앱을 **무료·오픈소스**로 공개했고, macOS/Windows/Linux 설치 파일을 제공하며 수익은 선택적 AI 생성 서비스 사용료에서 나온다. PhotoCraft는 "초기 알파", FilmCraft·LightCraft는 "개발 중"으로 평가된다

## 인상 깊은 문장

> "developer says software is over after using AI to recreate Adobe's entire Creative Cloud suite for free" — ArtCraft를 다룬 2차 보도 제목 (WebSearch 확인)

> (Slack 발췌, 원문 인용 추정) "소프트웨어의 진짜 해자는 복제하기 어려운 기능보다 수십…" — 문장이 여기서 끊겨 전체 문장은 확인하지 못했다.

## 댓글

hada 댓글 수·HN/Lobsters 큐레이션 여부 확인 불가(원문 접속 차단). ArtCraft 자체는 복수 2차 매체(CreativeBloq, TweakTown, DigitalTrends 등)에서 독립적으로 다뤄졌고 공통된 평가는 "초기 알파 단계"다 — 이 글이 과장 없이 전한 결론으로 보인다.

## 내 생각 · 적용점

### 핵심 전이 1 — [[2026-10-13-vibe-coded-photoshop-clones]]가 10월에 이미 짚은 "겉모습 vs 완성도 간극"의 정확한 후속편이다

10월 노트는 "바이브 코딩으로 과거 소프트웨어를 재현할 때, 검증 오라클이 없는 영역(전문 편집 품질)은 느리게 수렴한다"고 결론 내렸는데, 이 글은 두 달 뒤 **그 예측이 그대로 맞아떨어진 사례**를 보여준다 — LightCraft(검증 기준이 비교적 단순한 사진 보정)는 잘 작동하고, DesignCraft(인쇄·출판 전문가의 암묵적 기준)는 여전히 부족하다.

### 핵심 전이 2 — [[2026-10-09-photocraft-rust-photoshop-clone]]에서 이미 추적한 바로 그 제품군이다

이 가든은 10월 초(PhotoCraft 발표), 10월 중(겉모습 vs 완성도 비교), 12월(LightCraft/DesignCraft 사용기)까지 ArtCraft 계열을 세 번 연속 추적하고 있다 — 한 제품의 성숙 곡선을 시계열로 쌓는 드문 사례다.

### 핵심 전이 3 — 해자의 정체는 기능이 아니라 전환 비용이라는 원칙은 [[2026-10-15-your-moat-is-dead-rebuild-anything]]과 정반대 방향에서 같은 결론에 닿는다

"해자가 죽었다"는 글은 AI 시대에 기능 해자가 빠르게 복제된다고 경고했는데, 이 글은 **그 경고가 맞다는 걸 실증**하면서도 Adobe가 여전히 버티는 이유(파일 형식 표준, 작업 습관, 다크 패턴 전환 비용)를 짚는다 — "기능 해자는 죽었지만, 전환 비용·표준 잠금 해자는 아직 살아있다"는 더 정밀한 결론으로 두 글이 합쳐진다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성 있음(제한적). 온다의 CRS도 "기능"보다 "전환 비용"이 진짜 해자일 가능성이 크다 — 호텔이 CRS를 바꾸지 않는 이유가 기능 격차가 아니라 ***데이터 마이그레이션·연동 재구축·직원 재훈련 비용***이라면, 이 글의 교훈은 "경쟁사가 기능을 AI로 빠르게 복제해도, 표준 데이터 포맷과 전환 비용을 낮추지 않는 한 고객이 쉽게 옮기지 않는다(반대로 온다 자신도 쉽게 뺏기지 않는다)"는 양날의 원칙으로 적용된다.

## 연관 자료

- [[2026-10-13-vibe-coded-photoshop-clones]] — 같은 ArtCraft 계열, "겉모습 vs 완성도 간극"이 두 달 뒤 그대로 재확인된 사례
- [[2026-10-09-photocraft-rust-photoshop-clone]] — 이 제품군의 최초 발표, 세 번째 연속 추적
- [[2026-10-15-your-moat-is-dead-rebuild-anything]] — "기능 해자는 죽었다"는 경고가 실증되는 동시에, "전환 비용 해자"라는 더 정밀한 결론으로 보완됨

## 한 달 뒤 회고

2027-01-08 즈음 — ArtCraft 계열(특히 DesignCraft)이 전문 기능(색상 프로파일·소프트 프루핑 등)에서 실제로 개선됐는지, 이 글의 원문 매체·저자를 특정할 수 있게 되면 "소프트웨어 해자" 결론 문장 전체를 재확인한다.

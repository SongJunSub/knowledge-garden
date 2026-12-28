---
title: "소프트웨어 공장이 내놓는 코드는 적어야 한다(Sean Goedecke, GitHub Staff SWE, 원문 접속 전면 차단·WebSearch 스니펫 교차확인)"
source_title: "Software factories should have a low output volume"
source_url: "https://seangoedecke.com/software-factories-should-have-a-low-output-volume"
source_name: "Sean Goedecke 개인 블로그(seangoedecke.com), 원문 접속 전면 차단·WebSearch 스니펫 교차확인"
referrer_url: "https://news.hada.io/topic?id=39833"
published_at: "확인 불가"
summarized_at: "2026-12-28"
category: "engineering"
tags: ["software-factory", "coding-agent", "code-review", "output-volume", "출처한계"]
---

# 소프트웨어 공장이 내놓는 코드는 적어야 한다

> 출처: [Software factories should have a low output volume](https://seangoedecke.com/software-factories-should-have-a-low-output-volume) (Sean Goedecke, GitHub Staff SWE, 원문 접속 전면 차단·WebSearch 스니펫 교차확인) · GeekNews 경유(news.hada.io/topic?id=39833) · 정리일 2026-12-28

## 한 줄 요약

**AI 에이전트가 요구사항 분석부터 배포까지 맡는 소프트웨어 공장은 내부적으로 수많은 해법을 시험해도 괜찮지만, 최종적으로 내놓는 코드(diff)는 적어야 한다 — 출력량(PR·코드량)을 목표로 삼는 건 "치명적 실수"다.**

## 핵심 포인트

- AI 에이전트가 요구사항 분석부터 배포까지 맡는 소프트웨어 공장에서는 수많은 해법을 내부적으로 시험하되, ***최종 코드에는 꼭 필요한 변경만 남겨야*** 한다.
- PR이 100배, 1,000배로 늘면 어떻게 리뷰할지 논의하기 전에, 애초에 ***매일 그만큼 코드를 바꿀 만한 일이 있는지***부터 따져봐야 한다.
- 좋은 제품을 만드는 데 필요한 ***기능을 고르는 안목과 사용자가 중요하게 여기는 것을 읽는 감각***은 코드를 더 많이 쓴다고 생기지 않는다.
- 대규모 재작성이나 신규 프로젝트 초기에는 코드가 많이 필요할 수 있지만, 저자는 대형 기술 기업 업무 대부분이 ***신규 개발보다 기존 성공 프로젝트의 신중한 관리(stewardship)***라고 짚는다.
- 저자 Sean Goedecke는 GitHub에서 Copilot 관련 프로젝트를 담당하는 Staff Software Engineer(이전 Zendesk 근무)로, AI 코딩 에이전트 실무에 직접 관여하는 입장에서 쓴 개인 블로그 의견 글이다.

## 인상 깊은 문장

> "출력량(코드량/PR량)을 목표로 삼는 것은 치명적 실수다" (WebSearch 스니펫 경유 의역, 원문 직접 인용 아님)

## 댓글

`seangoedecke.com`, `news.hada.io`, `news.ycombinator.com` 세 도메인 모두 이 세션에서 DNS 해석 실패(ENOTFOUND)로 WebFetch가 막혀, 본문 전체·정확한 게시일·HN 포인트/댓글 수를 직접 확인하지 못했다. 위 내용은 WebSearch 스니펫과 Slack 발췌를 종합한 것이다. "좋은 제품에 필요한 기능을 고르는 안목"에 대한 저자의 정확한 원문 표현, HN 토론 유무도 미확인으로 남긴다.

## 내 생각 · 적용점

이 글은 이 가든의 "소프트웨어 공장" 3부작을 완성하는 세 번째 조각이다. [[2026-07-24-software-factories-light-and-dark]]가 "다크 팩토리(기계만 검증, 인간이 안 읽은 코드 배포)는 이해 부채를 쌓아 조용히 늦게 무너진다"고 경고했고, [[2026-09-02-uber-software-factory-pareto-model-selection]]은 "PR의 70%가 에이전트 몫인데 지출은 그대로"라는 실측 사례였다. 이번 글은 그 둘을 하나로 묶는 처방을 내놓는다 — ***생성량을 줄이는 것 자체가 다크 팩토리를 막는 방법***이라는 것이다. Osmani의 "백프레셔"(자율성은 값싸게 검증 가능한 범위까지만) 개념과 Goedecke의 "낮은 출력량" 원칙은 같은 결론으로 수렴한다 — 에이전트가 많이 생산할 수 있다는 것과 많이 생산해야 한다는 것은 다른 이야기다.

[[2026-12-03-ai-factory-lessons-from-skyline]]의 "추가 지시 없는 조건이 평균을 가장 크게 웃돌았다"는 관찰과도 묘하게 맞물린다 — 에이전트에게 과도하게 구체적인 지시를 쌓기보다, 애초에 "무엇을 안 할지"를 명확히 하는 편이 더 나은 결과를 낼 수 있다는 암시다.

## 호스피탈리티 / CRS 적용 포인트

적용 가능성이 있다(제한적). 온다가 CRS 내부 기능 개발에 코딩 에이전트를 도입할 때, "에이전트가 생성한 PR 수"를 생산성 지표로 삼는 건 이 글이 경고하는 "치명적 실수"를 그대로 반복하는 것이다. 대신 "최종적으로 머지되는 diff가 꼭 필요한 변경만 담고 있는가"를 리뷰 기준으로 삼아야 한다는 원칙으로 참고할 수 있다 — 특히 예약·요금 로직처럼 리뷰 비용이 큰 영역일수록 이 원칙이 중요하다.

## 연관 자료

- [[2026-07-24-software-factories-light-and-dark]] — "다크 팩토리는 이해 부채를 쌓는다"는 경고, 이 글의 "낮은 출력량" 처방과 같은 문제의식.
- [[2026-09-02-uber-software-factory-pareto-model-selection]] — "PR 70%가 에이전트 몫인데 지출은 그대로"라는 실측, 이 글이 경계하는 "출력량 중심 사고"의 반증 사례.
- [[2026-12-03-ai-factory-lessons-from-skyline]] — "추가 지시 없는 조건이 평균을 웃돈다"는 관찰, 과잉 생산·과잉 지시를 줄이라는 같은 결의 교훈.

## 한 달 뒤 회고

2027-01-28 즈음: `seangoedecke.com` 접속이 풀렸다면 원문 전문과 HN 토론 반응을 1차 소스로 재확인한다.

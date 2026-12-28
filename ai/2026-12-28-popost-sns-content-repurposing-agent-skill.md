---
title: "Popost, SNS 게시물 링크를 편집 가능한 영상·카드뉴스 프로젝트로 바꾸는 AI 에이전트 스킬(GitHub 직접 확인)"
source_title: "Popost"
source_url: "https://github.com/PopostAI/popost"
source_name: "GitHub (PopostAI/popost)"
referrer_url: "https://news.hada.io/topic?id=39828"
published_at: "확인 불가"
summarized_at: "2026-12-28"
category: "ai"
tags: ["popost", "claude-agent-skills", "content-repurposing", "video-generation", "portrait-rights", "출처한계"]
---

# Popost, SNS 게시물 링크를 편집 가능한 영상·카드뉴스 프로젝트로 바꾸는 AI 에이전트 스킬

> 출처: [Popost](https://github.com/PopostAI/popost) (GitHub, PopostAI) · GeekNews 경유(news.hada.io/topic?id=39828) · 정리일 2026-12-28

## 한 줄 요약

**Popost는 틱톡·인스타·유튜브 등 10개 이상 플랫폼의 영상·이미지 게시물 링크를 받아 화면 구성과 편집 리듬을 분석해 새 인물·제품으로 재구성하는 오픈소스+SaaS+Claude Code/Codex용 "Skill"이다 — 원본 콘텐츠의 권리 책임은 README가 명시적으로 사용자에게 떠넘긴다.**

## 핵심 포인트

- GitHub `PopostAI/popost`로 실존하는 오픈소스 프로젝트이며, 독립 SaaS(popost.ai)와 ***Claude Code/Codex 등 20개 이상의 AI 에이전트용 "Skill"*** 두 형태로 동시에 제공된다. 설치는 `npm install -g popost && popost install`이며 Claude Agent Skills 생태계에 속함을 README가 명시한다(설치 시 시스템 내 에이전트 자동 탐지, 미인식 시 `~/.agents/skills`에 설치).
- 틱톡·인스타·유튜브·X·쓰레드·링크드인·레딧 등 10개 이상 플랫폼의 영상·이미지 게시물 링크를 받아 ***화면 구성·전개 방식·편집 리듬***을 분석하고 새 인물·제품·소재로 재구성한다. "Post to Code" 개념으로 텍스트·레이어·타임라인을 코드처럼 계속 수정 가능한 캔버스 편집기(Studio)를 제공하며, 200개 이상 템플릿을 갖추고 Higgsfield/Canva/CapCut의 오픈소스 대안을 표방한다.
- 라이선스는 "Popost License"(Apache 2.0 + 추가 조항)다 — 자체 호스팅·내부 상업적 사용은 허용되지만, 외부에 SaaS로 재제공하거나 상업적으로 재배포하려면 CLIPCAT AI LTD의 서면 허가가 필요하다.
- **저작권/초상권 우려**: README는 ***"참고 자료(원본 콘텐츠)에 대한 권리는 사용자 책임"***이라고 명시해, 원본 영상·이미지를 분석·재구성하는 도구이면서 권리 문제는 전적으로 사용자에게 떠넘기는 구조다. "초상권"이라는 용어 자체는 문서에 등장하지 않지만, 쇼케이스 예시 중 원본 영상 속 인물(여성 진행자)을 다른 인물(남성)로 바꿔치기하는 사례가 있어 초상권/동의 이슈가 실질적으로 발생할 수 있다.
- GitHub stars/공개 시점은 검색 결과마다 엇갈려(한 곳은 약 10 stars라 언급) 확인하지 못했다.

## 인상 깊은 문장

> "you are responsible for the rights to your reference material" (GitHub README 원문, 직접 확인)

## 댓글

`news.hada.io`는 이번에도 접속 차단됐지만, GitHub README는 WebFetch로 직접 열람해 핵심 사실관계(기능·라이선스·권리 고지 문구)를 1차 확인했다 — 이 노트는 오늘 작업한 것 중 드물게 1차 소스 확인이 된 사례다. 다만 hada.io 댓글 수·실제 다운로드/사용자 규모는 확인하지 못했다.

## 내 생각 · 적용점

이 도구가 흥미로운 건 "권리 문제를 기술적으로 회피하지 않고 계약 문구로 떠넘긴다"는 설계 선택이다. [[2026-12-20-ask-hn-ai-era-respect-licenses]]가 다룬 "저작권 전쟁은 끝났다는 체념"이 여기서 제품 차원으로 구현된 느낌이다 — 도구 자체는 원본을 "참고"만 한다고 주장하지만, 쇼케이스가 인물을 바꿔치기하는 사례를 보여준다는 점에서 실제로는 재창작에 가깝다. [[2026-12-20-bytedance-alibaba-ai-video-model-cross-licensing]]이 다룬 "작업 자산의 잠금 효과"와 달리, 이 도구는 애초에 ***타인의 작업 자산을 재료로 삼는다***는 점에서 더 근본적인 권리 질문을 던진다.

[[2026-11-26-nyt-photographers-photoshop-ai-ban]]가 "생성형 AI를 피하려면 구버전으로 돌아가야 한다"는 요구를 통해 "제작 도구 자체에 원본 보호 장치가 없다"는 문제를 짚었던 것과 같은 축이다 — Popost 역시 원본 보호 장치 없이 "사용자 책임"으로 넘기는 동일한 패턴을 보인다.

## 호스피탈리티 / CRS 적용 포인트

멀다. 이 도구는 SNS 마케팅 콘텐츠 재구성 도구이며, CRS 핵심 업무(예약·요금·고객관리)와는 직접 접점이 없다. 다만 온다나 호텔 고객사가 마케팅 콘텐츠 제작에 이런 도구를 쓰려 한다면, "원본 권리는 사용자 책임"이라는 README 조항을 그대로 받아들이지 말고 실제 저작권·초상권 검토 절차를 내부적으로 마련해야 한다는 원칙 정도만 참고할 수 있다.

## 연관 자료

- [[2026-12-20-ask-hn-ai-era-respect-licenses]] — "저작권 전쟁은 끝났다는 체념"이라는 같은 정서가 이 도구의 권리 고지 설계에 그대로 반영된 사례.
- [[2026-11-26-nyt-photographers-photoshop-ai-ban]] — 제작 도구에 원본 보호 장치가 없다는 같은 구조적 문제.
- [[2026-12-20-bytedance-alibaba-ai-video-model-cross-licensing]] — 같은 AI 영상 생성 도구 생태계, 이쪽은 "작업 자산"이 잠금 효과를 내는 거울상 사례.

## 한 달 뒤 회고

2027-01-28 즈음: Popost의 실제 채택 규모(stars, 다운로드)와 초상권 관련 분쟁 사례가 보고됐는지 확인한다.

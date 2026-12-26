---
title: "Cinetic (Leonxlnx) — 코딩 에이전트에게 각본·애니메이션·편집·검수를 한 스킬로 맡기는 모션 디자인 도구"
source_title: "Cinetic v3 README"
source_url: "https://github.com/Leonxlnx/cinetic"
source_name: "GitHub"
referrer_url: "https://news.hada.io/topic?id=39708"
published_at: "2026-12-16"
summarized_at: "2026-12-26"
category: "ai"
tags: ["claude-code", "agent-skill", "motion-design", "remotion", "video-generation"]
---

# Cinetic

> 출처: [Cinetic v3 README](https://github.com/Leonxlnx/cinetic) (Leonxlnx · GitHub 직접 확인) · 정리일 2026-12-26

## 한 줄 요약

**브리프 한 줄을 주면 각본·타이포그래피 애니메이션·음악 편집·결과물 검수까지, 완성된 영상과 "수정 가능한 코드"를 함께 내놓는 Claude Code/Codex용 모션 디자인 스킬.**

## 핵심 포인트

- 설치 단위가 ***하나의 스킬 폴더***(`npx skills add Leonxlnx/cinetic --skill cinetic-studio`)이며, Claude Code 플러그인·Codex CLI 플러그인으로도 추가 가능 — 독립 실행형 에이전트가 아니라 기존 하네스에 꽂는 확장.
- 파이프라인이 스크립트 리허설 → 텍스트(레터링) 애니메이션 → ***8가지 합성 효과***로 장면 연결 → 음악 싱크 → 페이스 점검 → 내보내기 검사까지 명시적 단계로 나뉨. 기본 1920×1080/60fps, 브리프로 크기·길이 조정 가능.
- 참고 영상을 주면 로컬 파일에서 ***움직임·타이밍을 분석해 재현***(완전 자유 생성이 아니라 레퍼런스 정합성 검증 루프가 들어있음).
- 기본 렌더 엔진은 Remotion(React), 대안으로 HyperFrames(HTML+GSAP) — 즉 산출물은 블랙박스 MP4가 아니라 ***리액트 컴포넌트/코드***라서 색상·타이밍을 텍스트 편집으로 수정 가능.
- 로컬 렌더링에 Python 3.10+, FFmpeg(libx264)+ffprobe, numpy/scipy 등 필요 — 클라우드 서비스가 아니라 로컬/CI 파이프라인에 넣는 오픈소스 도구.
- MIT 라이선스(저작권 Leonxlnx, 2026). 다만 Studio 사운드 카탈로그의 녹음은 각자 라이선스가 달라, 실제 영상에 쓸 때 개별 확인·크레딧이 필요.

## 인상 깊은 문장

> "The result is a finished video, plus the code you can use to tweak it." — Cinetic v3 README

## 댓글

hada 댓글 수·HN/Lobsters 큐레이션 여부는 news.hada.io 접속 차단(ENOTFOUND, 반복 확인됨)으로 미확인. GitHub star/fork 수는 2차 보도마다 크게 엇갈려(트렌딩 급상승 스냅샷 시점 차이로 추정) 어느 쪽도 신뢰하지 않고 노트에 숫자를 싣지 않았다. README 자체에도 star/fork 수 기재가 없어 1차 소스로 검증 불가능한 항목으로 남긴다.

## 내 생각 · 적용점

"완성물 + 수정 가능한 중간표현"이 다시 반복되는 패턴이다. 바로 어제 정리한 [[2026-12-25-openai-sound-codex-chatgpt-music-request-refusal]]은 정반대로 "완성 오디오는 주되 MIDI 같은 편집 가능한 중간표현은 막는다"였는데, Cinetic은 자체 오픈소스 스킬이라 그 반대편 선택(소스 코드까지 전부 공개)을 한다. 벤더 제품은 중간표현을 통제하고, 오픈소스 스킬은 중간표현 자체를 산출물로 삼는다. 같은 축의 거울상이다.

스킬은 도메인 특화 출력 검증 루프를 하네스에 끼워 넣는 단위라는 점에서 [[2026-09-14-diagram-design-skill-for-agents]](다이어그램 스킬: 위계·읽는 순서 강제)와 계열이 같다. 두 스킬 다 "에이전트가 만들면 흔히 틀리는 디테일(다이어그램 위계 / 모션 타이포그래피 기준선·합성)을 전용 체크리스트로 강제"하는 구조다.

[[2026-12-14-everything-missing-from-agent-harnesses-plugins]]의 "모든 것을 플러그인으로" 주장을 실물로 확인시켜주는 사례다. 하네스 자체엔 모션 디자인 지식이 없고, 그 공백을 스킬 생태계가 빠르게 채우고 있다는 증거다.

## 호스피탈리티 / CRS 적용 포인트

직접적인 CRS 엔진 적용점은 없다(영상 렌더링은 예약/재고/요율 로직과 무관). 다만 "클로드를 쓸 때 도움될 도구" 관점에서는 실용적이다. 온다가 B2B 세일즈/마케팅용으로 CRS 신기능 데모 영상, 파트너 호텔 온보딩 설명 영상을 만들 때, 디자이너·영상 제작 외주 없이 Claude Code 세션 안에서 브리프만 주고 초안을 뽑은 뒤 코드 레벨로 다듬는 워크플로우가 가능하다. 다만 음악 라이선스는 Studio 카탈로그 녹음별로 따로 확인해야 하므로, 상업적 배포 전 라이선스 검토는 필수다.

## 연관 자료

- [[2026-09-14-diagram-design-skill-for-agents]] — 같은 "도메인 특화 출력 검증 스킬" 계열, 다이어그램 대신 모션 그래픽.
- [[2026-12-14-everything-missing-from-agent-harnesses-plugins]] — "하네스 공백을 플러그인이 채운다" 주장의 실물 사례.
- [[2026-12-25-openai-sound-codex-chatgpt-music-request-refusal]] — 완성물만 주고 중간표현은 막는 벤더 제품과의 대조(거울상).

## 한 달 뒤 회고

2027-01-26 즈음 점검, Cinetic이 v3.0.0 이후 메이저 업데이트가 있었는지, 실제로 사내에서 B2B 데모 영상 제작에 시도해봤는지, 시도했다면 사운드 라이선스 이슈가 실제로 걸렸는지 확인.

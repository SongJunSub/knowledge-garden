---
title: "Cinetic — 코딩 에이전트에게 런칭 영상을 코드로 맡기는 스킬, 결과물보다 수정 가능한 소스가 핵심"
source_title: "Cinetic"
source_url: "https://github.com/Leonxlnx/cinetic"
source_name: "GitHub(Leonxlnx/cinetic) README 직접 확인"
referrer_url: "https://news.hada.io/topic?id=39708"
published_at: "확인 불가 (v3/Studio 릴리스 시점 미특정)"
summarized_at: "2026-12-26"
category: "ai"
tags: ["cinetic", "coding-agent", "agent-skills", "remotion", "motion-design", "claude-code", "codex"]
---

# Cinetic — 코딩 에이전트에게 런칭 영상을 코드로 맡기는 스킬

> 출처: [Cinetic](https://github.com/Leonxlnx/cinetic) (GitHub 직접 확인) · GeekNews 경유([id=39708](https://news.hada.io/topic?id=39708)) · 정리일 2026-12-26

## 한 줄 요약

**Claude Code/Codex에 영상 설명을 주면 대본·애니메이션·편집·검수까지 진행하는 오픈소스 모션 디자인 스킬 Cinetic은, 완성된 MP4보다 ***Remotion(React) 기반의 수정 가능한 소스 코드***를 함께 내놓는다는 점이 핵심이다.**

## 핵심 포인트

- 설치 경로가 세 가지 — 터미널(`npx skills add Leonxlnx/cinetic --skill cinetic-studio`), Claude Code 플러그인(`/plugin marketplace add` → `/plugin install`), Codex CLI 플러그인. 로컬 렌더링에는 Python 3.10+와 FFmpeg(libx264, ffprobe)가 필요.
- 기본 엔진은 **Remotion(React 기반)** — Slack 발췌가 언급한 "HyperFrames" 대안 엔진은 README에서 확인되지 않음(출처 불일치, 아래 참고).
- 최신 버전은 **Cinetic v3**이고 핵심 구성요소는 `cinetic-studio` 스킬(Studio 모드) — 대본 리허설(타이밍 확인), 장면 전환용 합성 효과 8종, 음향 비교·믹싱, 템포 분석, 내보내기 점검까지 담당. 기존 `cinetic` 프로젝트와는 ***하위 호환***.
- 라이선스는 MIT(© 2026 Leonxlnx)지만, Studio 사운드 카탈로그의 녹음 파일은 ***각자 라이선스를 따로 확인해야 한다***는 단서가 README에 명시됨 — 라이선스를 통째로 믿으면 안 되는 지점.
- GitHub 저장소 자체 README 기준 **스타 약 13.3k개** — 2차 보도(alphasignal.ai 등)가 인용한 "63 stars"와는 ***200배 넘게*** 차이 나며, 이는 1차 소스(GitHub)를 직접 확인하지 않으면 2차 보도 숫자만으로 인기도를 오판할 수 있다는 걸 보여주는 사례.

## 인상 깊은 문장

> "It takes a short text brief and produces a rendered video plus an editable code project." (WebSearch 교차확인 요약, 원문 표현 축약)

## 댓글

- hada 댓글 수는 news.hada.io 접속 차단(ENOTFOUND)으로 **확인 불가**.
- HN/Lobsters 큐레이션 존재 여부는 이번 조사에서 확인하지 못함.
- **정직성 노트**: GitHub 스타 수(13.3k, 1차 확인)와 2차 보도의 수치(63, alphasignal.ai 인용) 사이의 격차가 너무 커서 둘 중 하나가 오기이거나 집계 시점이 전혀 다른 스냅숏일 가능성이 높다 — 1차 소스(README) 수치를 채택하되 괴리 자체를 기록해둔다. HyperFrames 엔진 언급도 Slack 발췌에만 있고 README 직접 확인으로는 못 찾아 교차확인 실패로 남긴다.

## 내 생각 · 적용점

- **"완성품보다 소스를 돌려준다"는 설계 축**: [[2026-09-26-claude-opus-5-5-explainer-videos]](ShipVideo/LaunchVideo)와 정확히 같은 철학이다 — 코딩 에이전트에게 영상을 만들게 할 때 가장 중요한 건 "영상 자체"가 아니라 "영상을 다시 만들어낼 수 있는, 사람이 리뷰·수정 가능한 코드"라는 점. 영상 생성 모델이 아니라 ***코드 생성 + 렌더링 파이프라인***을 쓰는 이유가 바로 여기 있다.
- [[2026-09-14-diagram-design-skill-for-agents]]와 같은 계열: 다이어그램 스킬이 "둥근 박스·화살표 남발"을 막는 강제 규칙을 뒀듯, Cinetic도 자막 타이포그래피 유지·합성 효과 종류 제한 등으로 ***에이전트가 아무렇게나 만들지 못하게 가이드레일을 거는 패턴***이 반복된다 — 에이전트 스킬 설계의 공통 교훈: 자유도를 넓히기보다 품 있는 선택지로 좁히는 쪽이 결과물 품질을 보장한다.
- **플러그인 마켓플레이스 생태계가 영상까지 확장**: Claude Code/Codex 플러그인 설치 경로가 다이어그램, 영상, 3D 모델링(Sculta 등)까지 넓어지는 흐름 — "코딩 에이전트 하네스 + 도메인 특화 스킬 마켓플레이스"가 범용 도구로 자리잡고 있다는 신호로 읽힌다.

## 호스피탈리티 / CRS 적용 포인트

직접 적용은 멀다 — CRS/PMS 자체에 영상 제작 니즈는 없다. 다만 온다가 B2B 고객(호텔 체인)에게 신기능을 소개하는 ***제품 런칭 영상·기능 시연 영상***을 코드 기반으로 빠르게 뽑아내는 내부 마케팅/세일즈 도구로는 가볍게 시도해볼 만하다 — 디자이너 리소스 없이 Claude Code 세션 안에서 반복 가능한 영상 파이프라인을 구축하는 아이디어 정도로 남긴다.

## 연관 자료

- [[2026-09-26-claude-opus-5-5-explainer-videos]] — "영상이 아니라 영상을 만드는 코드"라는 동일 철학의 선행 사례(ShipVideo/LaunchVideo).
- [[2026-09-14-diagram-design-skill-for-agents]] — 같은 계열의 에이전트 전용 가이드레일 스킬(다이어그램), 설계 패턴 대조.

## 한 달 뒤 회고

- 2026-01-26 즈음: GitHub 스타 수 격차(13.3k vs 63)의 원인이 집계 시점 차이였는지, Cinetic v3/Studio 실사용 리뷰가 늘었는지 확인.
